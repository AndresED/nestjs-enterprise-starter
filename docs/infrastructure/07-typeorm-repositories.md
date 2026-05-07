# TypeORM - Repositories

> Implementación de repositorios en el boilerplate.

## 1. Puerto Base (Interfaz Genérica)

```typescript
// core/ports/output/persistence/repository.port.ts

export interface BaseRepositoryPort<T> {
  findById(id: string): Promise<T | null>;
  findAll(): Promise<T[]>;
  create(payload: Partial<T>): Promise<T>;
  update(id: string, payload: Partial<T>): Promise<T>;
  delete(id: string): Promise<void>;
}
```

```typescript
// core/ports/output/persistence/repository.port.ts (extendido)

import { FindOptionsWhere, FindOptionsOrder, FindOptionsSelect, DeepPartial, SaveOptions } from 'typeorm';

export interface BaseRepositoryPort<T> {
  // Find
  findById(id: string): Promise<T | null>;
  findOne(where: FindOptionsWhere<T>): Promise<T | null>;
  findAll(options?: {
    where?: FindOptionsWhere<T>;
    order?: FindOptionsOrder<T>;
    select?: FindOptionsSelect<T>;
    relations?: string[];
  }): Promise<T[]>;
  
  // Create
  create(data: DeepPartial<T>): T;
  save(entity: T, options?: SaveOptions): Promise<T>;
  createAndSave(data: DeepPartial<T>): Promise<T>;
  
  // Update
  update(id: string, data: Partial<T>): Promise<T>;
  updateOne(where: FindOptionsWhere<T>, data: Partial<T>): Promise<T>;
  
  // Delete
  delete(id: string): Promise<void>;
  deleteOne(where: FindOptionsWhere<T>): Promise<void>;
  softDelete(id: string): Promise<void>;
  
  // Count
  count(where?: FindOptionsWhere<T>): Promise<number>;
  
  // Exists
  exists(where: FindOptionsWhere<T>): Promise<boolean>;
}
```

---

## 2. Puerto Específico (Entity)

```typescript
// core/ports/output/persistence/user.repository.port.ts

import { BaseRepositoryPort } from './repository.port';

export interface User {
  id: string;
  email: string;
  name: string;
  role: UserRole;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}

export enum UserRole {
  Admin = 'admin',
  User = 'user',
  Guest = 'guest',
}

export interface CreateUserPayload {
  email: string;
  name: string;
  password: string;
  role?: UserRole;
}

export interface UpdateUserPayload {
  email?: string;
  name?: string;
  password?: string;
  role?: UserRole;
  isActive?: boolean;
}

export interface UserFilters {
  role?: UserRole;
  isActive?: boolean;
  search?: string;
  createdAfter?: Date;
  createdBefore?: Date;
}

export interface PaginationParams {
  page: number;
  pageSize: number;
}

export interface PaginatedResult<T> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
  totalPages: number;
}

export interface UserRepositoryPort extends BaseRepositoryPort<User> {
  findByEmail(email: string): Promise<User | null>;
  findByEmailWithPassword(email: string): Promise<User | null>;
  findAllPaginated(
    params: PaginationParams,
    filters?: UserFilters,
    order?: { field: string; direction: 'ASC' | 'DESC' },
  ): Promise<PaginatedResult<User>>;
  findByRole(role: UserRole): Promise<User[]>;
  existsByEmail(email: string): Promise<boolean>;
}
```

---

## 3. Repository Implementation

```typescript
// adapters/secondary/persistence/typeorm/repositories/user.repository.ts

import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository, Like, FindOptionsWhere, FindOptionsOrder, ILike } from 'typeorm';
import { UserRepositoryPort, User, CreateUserPayload, UpdateUserPayload, UserFilters, PaginationParams, PaginatedResult } from '@core/ports/output/persistence/user.repository.port';
import { UserOrmEntity } from '../entities/user.orm-entity';
import { UserMapper } from '../mappers/user.mapper';

@Injectable()
export class UserRepository implements UserRepositoryPort {
  constructor(
    @InjectRepository(UserOrmEntity)
    private readonly ormRepository: Repository<UserOrmEntity>,
  ) {}

  async findById(id: string): Promise<User | null> {
    const orm = await this.ormRepository.findOne({
      where: { id },
    });
    return orm ? UserMapper.toDomain(orm) : null;
  }

  async findOne(where: FindOptionsWhere<UserOrmEntity>): Promise<User | null> {
    const orm = await this.ormRepository.findOne({ where });
    return orm ? UserMapper.toDomain(orm) : null;
  }

  async findAll(options?: {
    where?: FindOptionsWhere<UserOrmEntity>;
    order?: FindOptionsOrder<UserOrmEntity>;
    relations?: string[];
  }): Promise<User[]> {
    const orms = await this.ormRepository.find({
      where: options?.where,
      order: options?.order,
      relations: options?.relations,
    });
    return orms.map(UserMapper.toDomain);
  }

  async create(data: CreateUserPayload): Promise<User> {
    const orm = this.ormRepository.create(data);
    const saved = await this.ormRepository.save(orm);
    return UserMapper.toDomain(saved);
  }

  async save(entity: UserOrmEntity): Promise<User> {
    const saved = await this.ormRepository.save(entity);
    return UserMapper.toDomain(saved);
  }

  async createAndSave(data: CreateUserPayload): Promise<User> {
    const orm = this.ormRepository.create(data);
    const saved = await this.ormRepository.save(orm);
    return UserMapper.toDomain(saved);
  }

  async update(id: string, data: UpdateUserPayload): Promise<User> {
    await this.ormRepository.update(id, data);
    return this.findById(id);
  }

  async updateOne(where: FindOptionsWhere<UserOrmEntity>, data: UpdateUserPayload): Promise<User | null> {
    await this.ormRepository.update(where, data);
    const orm = await this.ormRepository.findOne({ where });
    return orm ? UserMapper.toDomain(orm) : null;
  }

  async delete(id: string): Promise<void> {
    await this.ormRepository.delete(id);
  }

  async deleteOne(where: FindOptionsWhere<UserOrmEntity>): Promise<void> {
    await this.ormRepository.delete(where);
  }

  async softDelete(id: string): Promise<void> {
    await this.ormRepository.softDelete(id);
  }

  async count(where?: FindOptionsWhere<UserOrmEntity>): Promise<number> {
    return this.ormRepository.count({ where });
  }

  async exists(where: FindOptionsWhere<UserOrmEntity>): Promise<boolean> {
    const count = await this.ormRepository.count({ where });
    return count > 0;
  }

  // Métodos específicos

  async findByEmail(email: string): Promise<User | null> {
    const orm = await this.ormRepository.findOne({
      where: { email },
    });
    return orm ? UserMapper.toDomain(orm) : null;
  }

  async findByEmailWithPassword(email: string): Promise<User | null> {
    const orm = await this.ormRepository
      .createQueryBuilder('user')
      .addSelect('user.password')
      .where('user.email = :email', { email })
      .getOne();
    return orm ? UserMapper.toDomain(orm) : null;
  }

  async findAllPaginated(
    params: PaginationParams,
    filters?: UserFilters,
    order?: { field: string; direction: 'ASC' | 'DESC' },
  ): Promise<PaginatedResult<User>> {
    const { page, pageSize } = params;
    const where: FindOptionsWhere<UserOrmEntity> = {};

    // Aplicar filtros
    if (filters?.role) {
      where.role = filters.role;
    }
    if (filters?.isActive !== undefined) {
      where.isActive = filters.isActive;
    }
    if (filters?.search) {
      where.name = ILike(`%${filters.search}%`);
    }
    if (filters?.createdAfter) {
      where.createdAt = { $gte: filters.createdAfter } as any;
    }
    if (filters?.createdBefore) {
      where.createdAt = { ...where.createdAt, $lte: filters.createdBefore } as any;
    }

    // Ordenamiento
    const orderObj: FindOptionsOrder<UserOrmEntity> = order
      ? { [order.field]: order.direction }
      : { createdAt: 'DESC' };

    const [orms, total] = await this.ormRepository.findAndCount({
      where,
      order: orderObj,
      skip: (page - 1) * pageSize,
      take: pageSize,
    });

    return {
      items: orms.map(UserMapper.toDomain),
      total,
      page,
      pageSize,
      totalPages: Math.ceil(total / pageSize),
    };
  }

  async findByRole(role: UserRole): Promise<User[]> {
    const orms = await this.ormRepository.find({
      where: { role },
    });
    return orms.map(UserMapper.toDomain);
  }

  async existsByEmail(email: string): Promise<boolean> {
    const count = await this.ormRepository.count({
      where: { email },
    });
    return count > 0;
  }
}
```

---

## 4. Repository con QueryBuilder

```typescript
// Repository avanzado con QueryBuilder para queries complejas

@Injectable()
export class ProductRepository implements ProductRepositoryPort {
  constructor(
    @InjectRepository(ProductOrmEntity)
    private readonly ormRepository: Repository<ProductOrmEntity>,
  ) {}

  async findProductsWithCategory(params: {
    page: number;
    pageSize: number;
    categoryId?: string;
    minPrice?: number;
    maxPrice?: number;
    search?: string;
    isActive?: boolean;
  }): Promise<{ items: Product[]; total: number }> {
    const { page, pageSize, categoryId, minPrice, maxPrice, search, isActive } = params;

    const qb = this.ormRepository.createQueryBuilder('product')
      .leftJoinAndSelect('product.category', 'category');

    // Filtros
    if (categoryId) {
      qb.andWhere('product.categoryId = :categoryId', { categoryId });
    }
    if (minPrice !== undefined) {
      qb.andWhere('product.price >= :minPrice', { minPrice });
    }
    if (maxPrice !== undefined) {
      qb.andWhere('product.price <= :maxPrice', { maxPrice });
    }
    if (search) {
      qb.andWhere('(product.name ILIKE :search OR product.description ILIKE :search)', {
        search: `%${search}%`,
      });
    }
    if (isActive !== undefined) {
      qb.andWhere('product.isActive = :isActive', { isActive });
    }

    // Paginación
    const skip = (page - 1) * pageSize;
    qb.skip(skip).take(pageSize);

    // Orden
    qb.orderBy('product.createdAt', 'DESC');

    const [orms, total] = await qb.getManyAndCount();

    return {
      items: orms.map(ProductMapper.toDomain),
      total,
    };
  }

  async findTopSellingProducts(limit: number = 10): Promise<Product[]> {
    const orms = await this.ormRepository
      .createQueryBuilder('product')
      .innerJoin('product.orderItems', 'orderItem')
      .groupBy('product.id')
      .orderBy('SUM(orderItem.quantity)', 'DESC')
      .limit(limit)
      .getMany();

    return orms.map(ProductMapper.toDomain);
  }

  async findProductsWithLowStock(threshold: number = 10): Promise<Product[]> {
    const orms = await this.ormRepository
      .createQueryBuilder('product')
      .where('product.stock <= :threshold', { threshold })
      .andWhere('product.isActive = :isActive', { isActive: true })
      .orderBy('product.stock', 'ASC')
      .getMany();

    return orms.map(ProductMapper.toDomain);
  }
}
```

---

## 5. Providers del Módulo

```typescript
// modules/user/user.providers.ts

import { Provider } from '@nestjs/common';
import { DataSource } from 'typeorm';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';
import { UserRepository } from '@adapters/secondary/persistence/typeorm/repositories/user.repository';
import { UserOrmEntity } from '@adapters/secondary/persistence/typeorm/entities/user.orm-entity';

export const USER_REPOSITORY: Provider = {
  provide: UserRepositoryPort,
  useFactory: (dataSource: DataSource) => {
    const repository = dataSource.getRepository(UserOrmEntity);
    return new UserRepository(repository);
  },
  inject: [DataSource],
};

// Alias para inyección por clase
export const USER_REPOSITORY_CLASS = UserRepository;

export const USER_PROVIDERS = [
  USER_REPOSITORY,
];
```

---

## 6. Uso en Handler

```typescript
// application/queries/user/get-users-paginated.handler.ts

import { QueryHandler, IQueryHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { GetUsersPaginatedQuery } from './get-users-paginated.query';
import { UserRepositoryPort, UserFilters } from '@core/ports/output/persistence/user.repository.port';

@QueryHandler(GetUsersPaginatedQuery)
export class GetUsersPaginatedQueryHandler implements IQueryHandler<GetUsersPaginatedQuery> {
  constructor(
    @Inject(UserRepositoryPort)
    private readonly userRepository: UserRepositoryPort,
  ) {}

  async execute(query: GetUsersPaginatedQuery) {
    const filters: UserFilters = {
      role: query.role,
      isActive: query.isActive,
      search: query.search,
    };

    return this.userRepository.findAllPaginated(
      { page: query.page, pageSize: query.pageSize },
      filters,
      { field: 'createdAt', direction: 'DESC' },
    );
  }
}
```

---

## Siguiente Paso

Ver **[TypeORM Migrations](./typeorm-migrations.md)** para gestión de migraciones.

---

*Documento basado en la implementación de repositorios del boilerplate*