# Guía: Módulo Multitenant Completo

> Resumen de implementación de un módulo con soporte multitenant.

## 1. Estructura de Carpetas

```
src/
├── tenant/
│   ├── tenant.resolver.ts        # Extrae tenant del request
│   ├── tenant.interceptor.ts     # Inyecta tenant en contexto
│   ├── tenant.service.ts         # Servicios de tenant
│   ├── tenant-id.token.ts        # Tokens de inyección
│   └── decorators/
│       └── skip-tenant.decorator.ts
│
├── modules/
│   ├── master/                   # Módulos globales (sin tenant)
│   │   ├── countries/
│   │   ├── currencies/
│   │   └── categories/
│   │
│   └── tenant/                   # Módulos por tenant
│       ├── accounts/
│       │   ├── __tests__/
│       │   ├── account.controller.ts
│       │   ├── account.module.ts
│       │   ├── account.providers.ts
│       │   └── dtos/
│       │
│       └── users/
│
└── adapters/
    └── secondary/
        └── persistence/
            └── typeorm/
                └── repositories/
                    ├── base-tenant.repository.ts
                    └── account.repository.ts
```

---

## 2. Flujo Completo de una Request

```
HTTP Request
     │
     ▼
┌──────────────────────────────────────┐
│  TenantInterceptor                   │
│  - Extrae tenant de header/subdomain │
│  - Inyecta en request.tenantId       │
│  - Subeja TENANT_ID al contexto       │
└──────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────┐
│  JWT Auth Guard                      │
│  - Valida token                      │
│  - Adjunta user con tenant            │
└──────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────┐
│  Controller (UserController)         │
│  - Recibe request                    │
│  - Crea Command/Query                │
└──────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────┐
│  Handler (GetUserByIdHandler)        │
│  - Inject(UserRepository)            │
│  - Repository usa tenantId automático │
└──────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────┐
│  Repository (UserRepository)          │
│  - SELECT * FROM users               │
│  - WHERE tenant_id = 'tenant_a'      │
└──────────────────────────────────────┘
```

---

## 3. Ejemplo: Crear Cuenta con Tenant

### Controlador

```typescript
// adapters/primary/http/controllers/account.controller.ts

import { Controller, Post, Body, UseGuards } from '@nestjs/common';
import { CommandBus, QueryBus } from '@nestjs/cqrs';
import { JwtAuthGuard } from '@adapters/primary/http/guards/jwt-auth.guard';
import { CreateAccountCommand } from '@application/commands/tenant/account/create-account.command';
import { GetAccountsQuery } from '@application/queries/tenant/account/get-accounts.query';
import { CreateAccountDto } from '@adapters/primary/http/dto/request/create-account.dto';

@Controller('accounts')
@UseGuards(JwtAuthGuard)
export class AccountsController {
  constructor(
    private readonly commandBus: CommandBus,
    private readonly queryBus: QueryBus,
  ) {}

  @Post()
  async createAccount(@Body() dto: CreateAccountDto) {
    // El tenantId ya está en el contexto (del interceptor)
    return this.commandBus.execute(new CreateAccountCommand(dto));
  }

  @Get()
  async getAccounts() {
    return this.queryBus.execute(new GetAccountsQuery());
  }
}
```

### Command

```typescript
// application/commands/tenant/account/create-account.command.ts

import { Command } from '@nestjs/cqrs';

export class CreateAccountCommand extends Command {
  constructor(
    public readonly dto: {
      name: string;
      slug: string;
    },
  ) {
    super();
  }
}
```

### Handler

```typescript
// application/commands/tenant/account/create-account.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { CreateAccountCommand } from './create-account.command';
import { AccountRepositoryPort } from '@core/ports/output/persistence/account.repository.port';

@CommandHandler(CreateAccountCommand)
export class CreateAccountHandler implements ICommandHandler<CreateAccountCommand> {
  constructor(
    @Inject(AccountRepositoryPort)
    private readonly accountRepository: AccountRepositoryPort,
  ) {}

  async execute(command: CreateAccountCommand): Promise<Account> {
    // El tenantId ya está inyectado automáticamente en el repository
    return this.accountRepository.create(command.dto);
  }
}
```

---

## 4. Diferencia: Master vs Tenant

### Módulo Master (Sin Tenant)

```typescript
// modules/countries/countries.module.ts

@Module({
  imports: [TypeOrmModule.forFeature([CountryOrmEntity])],
  providers: [CountryRepository],
  exports: [CountryRepository],
})
export class CountriesModule {}

// Uso -可以直接用
@Injectable()
export class CountryService {
  constructor(
    private readonly countryRepository: CountryRepository,
  ) {}

  async findAll(): Promise<Country[]> {
    // Returns ALL countries (global, no filter)
    return this.countryRepository.findAll();
  }
}
```

### Módulo Tenant (Con Filtro)

```typescript
// modules/accounts/accounts.module.ts

@Module({
  imports: [TypeOrmModule.forFeature([AccountOrmEntity])],
  providers: [
    {
      provide: AccountRepositoryPort,
      useFactory: (dataSource, tenantId) => 
        new AccountRepository(dataSource.getRepository(AccountOrmEntity), tenantId),
      inject: ['DataSource', TENANT_ID],
    },
  ],
})
export class AccountsModule {}

// Uso - automaticamente filtra por tenant
@Injectable()
export class AccountService {
  constructor(
    @Inject(AccountRepositoryPort)
    private readonly accountRepository: AccountRepositoryPort,
  ) {}

  async findAll(): Promise<Account[]> {
    // Returns ONLY accounts where tenant_id = current tenant
    return this.accountRepository.findAll();
  }
}
```

---

## 5. Casos de Uso Especiales

### Crear Entidad para Otro Tenant (Super Admin)

```typescript
// use case: Super admin crea cuenta para otro tenant

async createForDifferentTenant(data: CreateAccountDto, targetTenantId: string) {
  // Usar método especial del repositorio
  return this.accountRepository.createWithDifferentTenant(
    { name: data.name, slug: data.slug },
    targetTenantId,
  );
}
```

### Datos Globales con Excepciones

```typescript
// Para módulos híbridos: datos globales que pueden sobrescribirse por tenant

@Entity('products')
export class ProductOrmEntity extends BaseOrmEntity {
  @Column()
  name: string;

  @Column({ type: 'decimal', precision: 10, scale: 2 })
  basePrice: number;

  @Column({ name: 'tenant_id', nullable: true })
  tenantId: string; // Null = global

  @Column({ name: 'custom_price', type: 'decimal', precision: 10, scale: 2, nullable: true })
  customPrice: number; // Null = usar basePrice
}

// Repository filtra: global O (tenant_id = current)
```

---

## 6. Checklist de Implementación

| Paso | Descripción | Estado |
|------|-------------|--------|
| 1 | Crear TenantModule con resolver, interceptor, guard | ✅ |
| 2 | Registrar TenantInterceptor en main.ts | ✅ |
| 3 | Definir entidades con columna tenant_id | ✅ |
| 4 | Crear BaseTenantRepository | ✅ |
| 5 | Actualizar repositories para extender BaseTenantRepository | ✅ |
| 6 | Actualizar providers para inyectar TENANT_ID | ✅ |
| 7 | Identificar módulos Master vs Tenant | ✅ |
| 8 | Crear guía de uso | ✅ |

---

## Resumen: Escenario 2 Completado

### Contenido Cubierto:
- ✅ Introducción a Multitenant y estrategias
- ✅ Tenant Resolver - Extraer tenant del request
- ✅ Tenant Interceptor - Inyectar tenant en contexto
- ✅ Tenant Repository - Filtrado automático por tenant_id
- ✅ Guía completa de implementación

---

## Próximo: Escenario 3 - Microservicios

¿Procedemos con el **Escenario 3: Microservicios**? Incluirá:
- Arquitectura de microservicios con NestJS
- Kafka para comunicación inter-servicios
- Multi-provider (Kafka + Redis/BullMQ + NATS/MQTT)
- Patrones de idempotencia
- Outbox Pattern
- Retry + DLQ Strategy

¿Avanzamos al Escenario 3?

---

*Documento basado en el diseño multitenant del boilerplate*