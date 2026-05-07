# Repositorios con Filtro de Tenant

> Implementación de repositorios que automáticamente filtran por tenant_id.

## 1. Repository Base con Tenant

```typescript
// adapters/secondary/persistence/typeorm/repositories/base-tenant.repository.ts

import { Inject, Injectable } from '@nestjs/common';
import { Repository, FindOptionsWhere, FindOptionsOrder, DataSource } from 'typeorm';
import { BaseOrmEntity } from '../entities/base.orm-entity';
import { TENANT_ID } from '@tenant/tenant-id.token';

@Injectable()
export abstract class BaseTenantRepository<T extends BaseOrmEntity> {
  protected abstract readonly repository: Repository<T>;
  protected abstract readonly dataSource: DataSource;

  constructor(@Inject(TENANT_ID) protected readonly tenantId: string) {}

  /**
   * Obtener el where clause con filtro de tenant
   */
  protected getTenantWhere(extraWhere?: FindOptionsWhere<T>): FindOptionsWhere<T> {
    if (!this.tenantId) {
      throw new Error('Tenant ID not provided');
    }
    
    return {
      ...extraWhere,
      tenantId: this.tenantId,
    } as FindOptionsWhere<T>;
  }

  async findById(id: string): Promise<T | null> {
    return this.repository.findOne({
      where: this.getTenantWhere({ id } as any),
    });
  }

  async findAll(options?: {
    where?: FindOptionsWhere<T>;
    order?: FindOptionsOrder<T>;
    relations?: string[];
  }): Promise<T[]> {
    const where = this.getTenantWhere(options?.where as any);
    
    return this.repository.find({
      where,
      order: options?.order,
      relations: options?.relations,
    });
  }

  async findOne(where: FindOptionsWhere<T>): Promise<T | null> {
    return this.repository.findOne({
      where: this.getTenantWhere(where as any),
    });
  }

  async create(data: Partial<T>): Promise<T> {
    const entity = this.repository.create({
      ...data,
      tenantId: this.tenantId, // Auto-asignar tenant
    } as any);
    return this.repository.save(entity);
  }

  async update(id: string, data: Partial<T>): Promise<T> {
    await this.repository.update(
      this.getTenantWhere({ id } as any),
      data as any,
    );
    return this.findById(id);
  }

  async delete(id: string): Promise<void> {
    await this.repository.delete(this.getTenantWhere({ id } as any));
  }

  async count(where?: FindOptionsWhere<T>): Promise<number> {
    return this.repository.count({
      where: this.getTenantWhere(where as any),
    });
  }
}
```

---

## 2. Repository Específico (ej: Account)

```typescript
// adapters/secondary/persistence/typeorm/repositories/account.repository.ts

import { Injectable, Inject } from '@nestjs/common';
import { Repository } from 'typeorm';
import { InjectRepository } from '@nestjs/typeorm';
import { BaseTenantRepository } from './base-tenant.repository';
import { AccountOrmEntity } from '../entities/account.orm-entity';
import { AccountMapper } from '../mappers/account.mapper';
import { AccountRepositoryPort, Account, CreateAccountPayload, AccountFilters } from '@core/ports/output/persistence/account.repository.port';
import { TENANT_ID } from '@tenant/tenant-id.token';
import { PaginationParams, PaginatedResult } from '@core/ports/output/persistence/repository.port';

@Injectable()
export class AccountRepository extends BaseTenantRepository<AccountOrmEntity> implements AccountRepositoryPort {
  constructor(
    @InjectRepository(AccountOrmEntity)
    protected readonly repository: Repository<AccountOrmEntity>,
    @Inject(TENANT_ID)
    protected readonly tenantId: string,
  ) {
    super();
  }

  async findBySlug(slug: string): Promise<Account | null> {
    const orm = await this.repository.findOne({
      where: this.getTenantWhere({ slug } as any),
    });
    return orm ? AccountMapper.toDomain(orm) : null;
  }

  async findById(id: string): Promise<Account | null> {
    const orm = await super.findById(id);
    return orm ? AccountMapper.toDomain(orm) : null;
  }

  async findAll(): Promise<Account[]> {
    const orms = await super.findAll();
    return orms.map(AccountMapper.toDomain);
  }

  async findAllPaginated(
    params: PaginationParams,
    filters?: AccountFilters,
  ): Promise<PaginatedResult<Account>> {
    const { page, pageSize } = params;
    const where = this.getTenantWhere({} as any);
    
    // Aplicar filtros adicionales
    if (filters?.search) {
      // Implementar búsqueda
    }

    const [orms, total] = await this.repository.findAndCount({
      where,
      skip: (page - 1) * pageSize,
      take: pageSize,
      order: { createdAt: 'DESC' },
    });

    return {
      items: orms.map(AccountMapper.toDomain),
      total,
      page,
      pageSize,
      totalPages: Math.ceil(total / pageSize),
    };
  }

  async create(payload: CreateAccountPayload): Promise<Account> {
    const orm = await super.create(payload as any);
    return AccountMapper.toDomain(orm);
  }

  async createWithDifferentTenant(data: Partial<AccountOrmEntity>, tenantId: string): Promise<Account> {
    // Para crear entidades con tenant diferente (ej: crear para otro tenant como admin)
    const entity = this.repository.create({
      ...data,
      tenantId,
    } as any);
    const saved = await this.repository.save(entity);
    return AccountMapper.toDomain(saved);
  }
}
```

---

## 3. Provider con Tenant ID

```typescript
// modules/accounts/accounts.providers.ts

import { Provider } from '@nestjs/common';
import { DataSource } from 'typeorm';
import { AccountRepositoryPort } from '@core/ports/output/persistence/account.repository.port';
import { AccountRepository } from '@adapters/secondary/persistence/typeorm/repositories/account.repository';
import { AccountOrmEntity } from '@adapters/secondary/persistence/typeorm/entities/account.orm-entity';
import { TENANT_ID } from '@tenant/tenant-id.token';

export const ACCOUNT_REPOSITORY: Provider = {
  provide: AccountRepositoryPort,
  useFactory: (dataSource: DataSource, tenantId: string) => {
    const repository = dataSource.getRepository(AccountOrmEntity);
    return new AccountRepository(repository, tenantId);
  },
  inject: [DataSource, TENANT_ID],
};

export const ACCOUNT_PROVIDERS = [ACCOUNT_REPOSITORY];
```

---

## 4. Módulos Master (Sin Filtro)

```typescript
// modules/countries/countries.module.ts

/**
 * Módulos Master no tienen inyección de TENANT_ID
 * Acceden a datos globales (países, monedas, etc.)
 */

import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { CountryOrmEntity } from '@adapters/secondary/persistence/typeorm/entities/country.orm-entity';
import { CountryRepository } from '@adapters/secondary/persistence/typeorm/repositories/country.repository';

@Module({
  imports: [TypeOrmModule.forFeature([CountryOrmEntity])],
  providers: [CountryRepository],
  exports: [CountryRepository],
})
export class CountriesModule {}
```

---

## 5. Módulos Tenant (Con Filtro)

```typescript
// modules/accounts/accounts.module.ts

/**
 * Módulos Tenant sí tienen inyección de TENANT_ID
 * Acceden a datos del tenant actual
 */

import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { CqrsModule } from '@nestjs/cqrs';
import { AccountsController } from '@adapters/primary/http/controllers/account.controller';
import { AccountOrmEntity } from '@adapters/secondary/persistence/typeorm/entities/account.orm-entity';
import { AccountRepository } from '@adapters/secondary/persistence/typeorm/repositories/account.repository';
import { AccountRepositoryPort } from '@core/ports/output/persistence/account.repository.port';

// Importar TENANT_ID
import { TENANT_ID } from '@tenant/tenant-id.token';

const CommandHandlers = [];
const QueryHandlers = [];

@Module({
  imports: [
    CqrsModule,
    TypeOrmModule.forFeature([AccountOrmEntity]),
  ],
  controllers: [AccountsController],
  providers: [
    {
      provide: AccountRepositoryPort,
      useFactory: (dataSource, tenantId) => {
        const repo = dataSource.getRepository(AccountOrmEntity);
        return new AccountRepository(repo, tenantId);
      },
      inject: ['DataSource', TENANT_ID],
    },
    ...CommandHandlers,
    ...QueryHandlers,
  ],
  exports: [AccountRepositoryPort],
})
export class AccountsModule {}
```

---

## Siguiente Paso

Ver **[Multitenant Migration](./multitenant-migration.md)** para gestión de migraciones multitenant.

---

*Documento basado en el diseño multitenant del boilerplate*