# Patrón CQRS (Command Query Responsibility Segregation)

> Implementación completa del patrón CQRS con @nestjs/cqrs en el boilerplate.

## 1. Concepto Fundamental

CQRS separa las operaciones que **modifican estado** (Commands) de las que **leen estado** (Queries). Esta separación trae beneficios en rendimiento, flexibilidad y mantenibilidad.

```
┌─────────────────────────────────────────────────────────────────┐
│                        HTTP Request                             │
└─────────────────────────────┬───────────────────────────────────┘
                              │
          ┌───────────────────┴───────────────────┐
          │                                       │
          ▼                                       ▼
┌─────────────────────┐               ┌─────────────────────────┐
│      COMMANDS       │               │        QUERIES          │
│   (Escritura)       │               │      (Lectura)          │
│                     │               │                         │
│ • CreateUser        │               │ • GetUserById           │
│ • UpdateUser        │               │ • ListUsers             │
│ • DeleteUser        │               │ • SearchUsers           │
│ • ActivateUser      │               │ • GetUserStats          │
└─────────┬───────────┘               └────────────┬────────────┘
          │                                     │
          ▼                                     ▼
┌─────────────────────┐               ┌─────────────────────────┐
│  Command Handlers  │               │   Query Handlers         │
│                     │               │                         │
│ • Lógica de Negocio│               │ • Transformación DTO    │
│ • Transacciones    │               │ • Aggregación           │
│ • Validación       │               │ • Paginación             │
└─────────┬───────────┘               └────────────┬────────────┘
          │                                     │
          └───────────────────┬─────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      PORTS (Interfaces)                         │
│                   IUserRepository, IQueueService                │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ADAPTERS (Implementaciones)                  │
│              TypeORM Repository, BullMQ Queue                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Instalación

```bash
npm install @nestjs/cqrs
```

```typescript
// app.module.ts
import { CqrsModule } from '@nestjs/cqrs';

@Module({
  imports: [CqrsModule],
  // ...
})
export class AppModule {}
```

---

## 3. Commands

### Estructura Base

```typescript
// application/commands/base/command.ts

export abstract class Command<T = any> {
  readonly [CommandSymbol]!: T;
}
```

### Command Ejemplo

```typescript
// application/commands/user/create-user.command.ts

import { Command } from '@nestjs/cqrs';

export class CreateUserCommand extends Command {
  constructor(
    public readonly dto: {
      email: string;
      name: string;
      password: string;
      role?: string;
    },
  ) {
    super();
  }
}
```

### Commands de Ejemplo Completos

```typescript
// application/commands/user/create-user.command.ts

import { Command } from '@nestjs/cqrs';

export class CreateUserCommand extends Command {
  constructor(
    public readonly dto: {
      email: string;
      name: string;
      password: string;
      role?: string;
    },
  ) {
    super();
  }
}

// application/commands/user/update-user.command.ts

import { Command } from '@nestjs/cqrs';

export class UpdateUserCommand extends Command {
  constructor(
    public readonly id: string,
    public readonly dto: {
      email?: string;
      name?: string;
      role?: string;
    },
  ) {
    super();
  }
}

// application/commands/user/delete-user.command.ts

import { Command } from '@nestjs/cqrs';

export class DeleteUserCommand extends Command {
  constructor(
    public readonly id: string,
    public readonly hardDelete: boolean = false,
  ) {
    super();
  }
}

// application/commands/user/activate-user.command.ts

import { Command } from '@nestjs/cqrs';

export class ActivateUserCommand extends Command {
  constructor(
    public readonly id: string,
  ) {
    super();
  }
}
```

---

## 4. Command Handlers

### Interfaz Base

```typescript
// application/commands/base/command-handler.interface.ts

import { Command } from '@nestjs/cqrs';

export interface ICommandHandler<T extends Command> {
  execute(command: T): Promise<any>;
}
```

### Handler Ejemplo

```typescript
// application/commands/user/create-user.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { CreateUserCommand } from './create-user.command';
import { IUserRepository, UserEntity } from '@core/ports/output/persistence/user.repository.port';
import { IQueueService } from '@core/ports/output/queue/queue.port';
import * as bcrypt from 'bcrypt';

@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  constructor(
    @Inject(IUserRepository)
    private readonly userRepository: IUserRepository,
    @Inject(IQueueService)
    private readonly queueService: IQueueService,
  ) {}

  async execute(command: CreateUserCommand): Promise<UserEntity> {
    // 1. Validar que el email no exista
    const existingUser = await this.userRepository.findByEmail(command.dto.email);
    if (existingUser) {
      throw new Error('User with this email already exists');
    }

    // 2. Hashear password
    const hashedPassword = await bcrypt.hash(command.dto.password, 10);

    // 3. Crear usuario
    const user = await this.userRepository.create({
      email: command.dto.email,
      name: command.dto.name,
      password: hashedPassword,
      role: command.dto.role || 'user',
    });

    // 4. Encolar evento asíncrono (no bloqueante)
    await this.queueService.add('send-welcome-email', {
      data: {
        userId: user.id,
        email: user.email,
        name: user.name,
      },
    });

    return user;
  }
}
```

### Handler con Transacción

```typescript
// application/commands/order/create-order.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { DataSource } from 'typeorm';
import { CreateOrderCommand } from './create-order.command';
import { IOrderRepository } from '@core/ports/output/persistence/order.repository.port';
import { IProductRepository } from '@core/ports/output/persistence/product.repository.port';
import { OrderEntity } from '@core/domain/entities/order.entity';
import { OrderItemEntity } from '@core/domain/entities/order-item.entity';

@CommandHandler(CreateOrderCommand)
export class CreateOrderHandler implements ICommandHandler<CreateOrderCommand> {
  constructor(
    @Inject(DataSource)
    private readonly dataSource: DataSource,
    @Inject(IOrderRepository)
    private readonly orderRepository: IOrderRepository,
    @Inject(IProductRepository)
    private readonly productRepository: IProductRepository,
  ) {}

  async execute(command: CreateOrderCommand): Promise<OrderEntity> {
    // Usar transacción para consistencia
    return this.dataSource.transaction(async (manager) => {
      // 1. Validar productos y calcular total
      let total = 0;
      const orderItems: OrderItemEntity[] = [];

      for (const item of command.dto.items) {
        const product = await this.productRepository.findById(item.productId);
        if (!product) {
          throw new Error(`Product ${item.productId} not found`);
        }
        if (product.stock < item.quantity) {
          throw new Error(`Insufficient stock for product ${product.name}`);
        }

        total += product.price * item.quantity;
        orderItems.push({
          productId: product.id,
          quantity: item.quantity,
          unitPrice: product.price,
        });
      }

      // 2. Crear orden
      const order = await this.orderRepository.create(
        {
          customerId: command.dto.customerId,
          items: orderItems,
          total,
          status: 'pending',
        },
        manager, // Pasar entity manager para transacción
      );

      // 3. Actualizar stock
      for (const item of command.dto.items) {
        await this.productRepository.decreaseStock(item.productId, item.quantity, manager);
      }

      return order;
    });
  }
}
```

---

## 5. Queries

### Query Ejemplo

```typescript
// application/queries/user/get-user-by-id.query.ts

import { Query } from '@nestjs/cqrs';

export class GetUserByIdQuery extends Query {
  constructor(
    public readonly id: string,
  ) {
    super();
  }
}

// application/queries/user/get-users-paginated.query.ts

import { Query } from '@nestjs/cqrs';

export class GetUsersPaginatedQuery extends Query {
  constructor(
    public readonly page: number = 1,
    public readonly pageSize: number = 10,
    public readonly filters?: {
      role?: string;
      search?: string;
      isActive?: boolean;
    },
    public readonly sort?: {
      field: string;
      direction: 'ASC' | 'DESC';
    },
  ) {
    super();
  }
}

// application/queries/user/get-user-by-email.query.ts

import { Query } from '@nestjs/cqrs';

export class GetUserByEmailQuery extends Query {
  constructor(
    public readonly email: string,
  ) {
    super();
  }
}
```

---

## 6. Query Handlers

### Handler Ejemplo

```typescript
// application/queries/user/get-user-by-id.handler.ts

import { QueryHandler, IQueryHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { GetUserByIdQuery } from './get-user-by-id.query';
import { IUserRepository, UserEntity } from '@core/ports/output/persistence/user.repository.port';
import { UserResponseDto } from '@adapters/primary/http/dto/response/user-response.dto';

@QueryHandler(GetUserByIdQuery)
export class GetUserByIdQueryHandler implements IQueryHandler<GetUserByIdQuery> {
  constructor(
    @Inject(IUserRepository)
    private readonly userRepository: IUserRepository,
  ) {}

  async execute(query: GetUserByIdQuery): Promise<UserResponseDto | null> {
    const user = await this.userRepository.findById(query.id);
    if (!user) {
      return null;
    }
    return UserResponseDto.fromEntity(user);
  }
}
```

### Handler con Paginación

```typescript
// application/queries/user/get-users-paginated.handler.ts

import { QueryHandler, IQueryHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { GetUsersPaginatedQuery } from './get-users-paginated.query';
import { IUserRepository } from '@core/ports/output/persistence/user.repository.port';
import { UserListResponseDto } from '@adapters/primary/http/dto/response/user-list-response.dto';

@QueryHandler(GetUsersPaginatedQuery)
export class GetUsersPaginatedQueryHandler implements IQueryHandler<GetUsersPaginatedQuery> {
  constructor(
    @Inject(IUserRepository)
    private readonly userRepository: IUserRepository,
  ) {}

  async execute(query: GetUsersPaginatedQuery): Promise<UserListResponseDto> {
    const { items, total } = await this.userRepository.findAllPaginated({
      page: query.page,
      pageSize: query.pageSize,
      filters: query.filters,
      sort: query.sort,
    });

    return {
      items: items.map(UserResponseDto.fromEntity),
      total,
      page: query.page,
      pageSize: query.pageSize,
      totalPages: Math.ceil(total / query.pageSize),
    };
  }
}
```

---

## 7. Controlador (Integration)

```typescript
// adapters/primary/http/controllers/user.controller.ts

import { Controller, Post, Get, Put, Delete, Body, Param, Query, HttpCode, HttpStatus } from '@nestjs/common';
import { CommandBus, QueryBus } from '@nestjs/cqrs';
import { CreateUserCommand } from '@application/commands/user/create-user.command';
import { UpdateUserCommand } from '@application/commands/user/update-user.command';
import { DeleteUserCommand } from '@application/commands/user/delete-user.command';
import { GetUserByIdQuery } from '@application/queries/user/get-user-by-id.query';
import { GetUsersPaginatedQuery } from '@application/queries/user/get-users-paginated.query';
import { CreateUserDto } from '@adapters/primary/http/dto/request/create-user.dto';
import { UpdateUserDto } from '@adapters/primary/http/dto/request/update-user.dto';
import { UserResponseDto } from '@adapters/primary/http/dto/response/user-response.dto';
import { UserListResponseDto } from '@adapters/primary/http/dto/response/user-list-response.dto';

@Controller('users')
export class UsersController {
  constructor(
    private readonly commandBus: CommandBus,
    private readonly queryBus: QueryBus,
  ) {}

  @Post()
  @HttpCode(HttpStatus.CREATED)
  async createUser(@Body() dto: CreateUserDto): Promise<UserResponseDto> {
    const user = await this.commandBus.execute(new CreateUserCommand(dto));
    return UserResponseDto.fromEntity(user);
  }

  @Get(':id')
  async getUserById(@Param('id') id: string): Promise<UserResponseDto | null> {
    return this.queryBus.execute(new GetUserByIdQuery(id));
  }

  @Get()
  async getUsersPaginated(
    @Query('page') page: number = 1,
    @Query('pageSize') pageSize: number = 10,
    @Query('role') role?: string,
    @Query('search') search?: string,
  ): Promise<UserListResponseDto> {
    return this.queryBus.execute(
      new GetUsersPaginatedQuery(page, pageSize, { role, search }),
    );
  }

  @Put(':id')
  async updateUser(
    @Param('id') id: string,
    @Body() dto: UpdateUserDto,
  ): Promise<UserResponseDto> {
    const user = await this.commandBus.execute(new UpdateUserCommand(id, dto));
    return UserResponseDto.fromEntity(user);
  }

  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  async deleteUser(@Param('id') id: string): Promise<void> {
    await this.commandBus.execute(new DeleteUserCommand(id));
  }
}
```

---

## 8. Registro de Módulo

```typescript
// modules/user/user.module.ts

import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { CqrsModule } from '@nestjs/cqrs';
import { UsersController } from '@adapters/primary/http/controllers/user.controller';
import { UserOrmEntity } from '@adapters/secondary/persistence/typeorm/entities/user.orm-entity';
import { UserRepository } from '@adapters/secondary/persistence/typeorm/repositories/user.repository';
import { IUserRepository } from '@core/ports/output/persistence/user.repository.port';

// Commands
import { CreateUserCommandHandler } from '@application/commands/user/create-user.handler';
import { UpdateUserCommandHandler } from '@application/commands/user/update-user.handler';
import { DeleteUserCommandHandler } from '@application/commands/user/delete-user.handler';

// Queries
import { GetUserByIdQueryHandler } from '@application/queries/user/get-user-by-id.handler';
import { GetUsersPaginatedQueryHandler } from '@application/queries/user/get-users-paginated.handler';

const CommandHandlers = [
  CreateUserCommandHandler,
  UpdateUserCommandHandler,
  DeleteUserCommandHandler,
];

const QueryHandlers = [
  GetUserByIdQueryHandler,
  GetUsersPaginatedQueryHandler,
];

@Module({
  imports: [
    CqrsModule,
    TypeOrmModule.forFeature([UserOrmEntity]),
  ],
  controllers: [UsersController],
  providers: [
    UserRepository,
    ...CommandHandlers,
    ...QueryHandlers,
  ],
  exports: [IUserRepository],
})
export class UsersModule {}
```

---

## 9. Beneficios de CQRS

| Beneficio | Descripción |
|-----------|-------------|
| **Separación de Concerns** | Lógica de lectura y escritura evolucionan independently |
| **Optimización** | Queries pueden optimizarse sin afectar Commands |
| **Escalabilidad** | Commands y Queries pueden scale differently |
| **Testabilidad** | Cada handler se testea de forma aislada |
| **Flexibilidad** | Diferentes modelos de lectura para diferentes casos |

---

## 10. Errores Comunes

### ❌ Mezclar lógica de lectura y escritura

```typescript
// ❌ WRONG - Command handler haciendo query
@CommandHandler(CreateUserCommand)
async execute(command: CreateUserCommand): Promise<User> {
  const allUsers = await this.userRepository.findAll(); // Esto es query!
  // ...
}
```

### ✅ Separation clara

```typescript
// ✅ CORRECT - Command solo escribe
@CommandHandler(CreateUserCommand)
async execute(command: CreateUserCommand): Promise<User> {
  return this.userRepository.create(command.dto);
}

// ✅ CORRECT - Query solo lee
@QueryHandler(GetUserStatsQuery)
async execute(query: GetUserStatsQuery): Promise<UserStats> {
  return this.userRepository.getStats();
}
```

### ❌ Commands retornando múltiples tipos

```typescript
// ❌ WRONG - Command retornando DTO de lectura
async execute(command: CreateUserCommand): Promise<UserResponseDto> {
  const user = await this.userRepository.create(command.dto);
  return UserResponseDto.fromEntity(user);
}
```

### ✅ Commands retornando entidad del dominio

```typescript
// ✅ CORRECT - Command retorna entidad del dominio
async execute(command: CreateUserCommand): Promise<UserEntity> {
  return this.userRepository.create(command.dto);
}

// El controlador hace la transformación si necesita DTO
@Post()
async createUser(@Body() dto: CreateUserDto): Promise<UserResponseDto> {
  const user = await this.commandBus.execute(new CreateUserCommand(dto));
  return UserResponseDto.fromEntity(user);
}
```

---

## Siguiente Paso

Ver **[Handlers - Implementación](./cqrs-handlers.md)** para detalles de inyección de dependencias.

---

*Documento basado en la implementación de CQRS del boilerplate*