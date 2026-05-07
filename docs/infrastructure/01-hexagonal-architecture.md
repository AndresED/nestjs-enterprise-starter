# Arquitectura Hexagonal (Ports & Adapters)

> Guía completa de la arquitectura hexagonal aplicada al boilerplate NestJS.

## 1. Concepto Fundamental

La **arquitectura hexagonal** (también conocida como Ports & Adapters) es un patrón arquitectónico que establece una clara separación entre el núcleo de la aplicación (dominio) y los mecanismos de entrada/salida (adaptadores).

```
                         ┌─────────────────────┐
                         │   ADAPTERS (Outer)  │
                         │                     │
┌──────────────┐        │  ┌───────────────┐  │        ┌───────────────┐
│   DRIVING    │        │  │    DRIVEN     │  │        │    DRIVEN     │
│ (Primary)    │───────►│  │  (Secondary)  │  │◄───────│  (Secondary)  │
│   INPUT      │        │  │    OUTPUT     │  │        │    OUTPUT     │
└──────────────┘        │  └───────────────┘  │        └───────────────┘
                        │                     │
   [Controllers]        │  [Repositories]     │  [External APIs]
   [DTOs/Input]         │  [Persistence]       │  [Email/SMS/etc]
   [CLI]                │  [Redis]            │  [Kafka/Queue]
                        └─────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │         PORTS              │
                    │    (Interfaces/Contracts)  │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │      DOMAIN (Core)         │
                    │                            │
                    │ Entities                   │
                    │ Value Objects              │
                    │ Domain Services            │
                    │ Domain Events              │
                    └────────────────────────────┘
```

---

## 2. Regla de Oro: Dirección de Dependencias

```
┌─────────────────────────────────────────────────────────────────┐
│                        SÍ allowed:                              │
│                                                                 │
│   adapters/primary (HTTP)  ──►  application (CQRS)  ──►  core  │
│   application (CQRS)      ──►  core (domain)                   │
│   adapters/secondary      ──►  core (ports only)               │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                        NUNCA allowed:                           │
│                                                                 │
│   core  ──►  adapters/ (cualquier dirección)                   │
│   core  ──►  application                                        │
│   adapters/secondary  ──►  adapters/primary                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Estructura de Capas en el Boilerplate

```
src/
├── core/                            # 🔴 DOMAIN - NUNCA depende de nada externo
│   ├── domain/
│   │   ├── entities/
│   │   │   └── base/
│   │   │       ├── base.entity.ts
│   │   │       └── base-id.entity.ts
│   │   ├── value-objects/
│   │   │   └── email.vo.ts
│   │   ├── services/
│   │   │   └── user.domain-service.ts
│   │   └── aggregates/
│   │       └── order.aggregate.ts
│   │
│   ├── ports/
│   │   ├── input/
│   │   │   └── user-query.port.ts
│   │   └── output/
│   │       ├── persistence/
│   │       │   ├── repository.port.ts
│   │       │   └── user.repository.port.ts
│   │       └── queue/
│   │           └── queue.port.ts
│   │
│   └── events/
│       └── user-created.event.ts
│
├── adapters/                        # 🟢 ADAPTERS - Conocen el core
│   ├── primary/                    # Driving (Entrada)
│   │   └── http/
│   │       ├── controllers/
│   │       │   ├── base.controller.ts
│   │       │   └── user.controller.ts
│   │       ├── dto/
│   │       │   ├── request/
│   │       │   │   ├── create-user.dto.ts
│   │       │   │   └── update-user.dto.ts
│   │       │   └── response/
│   │       │       ├── user-response.dto.ts
│   │       │       └── error-response.dto.ts
│   │       ├── guards/
│   │       │   └── auth.guard.ts
│   │       └── pipes/
│   │           └── validation.pipe.ts
│   │
│   └── secondary/                  # Driven (Salida)
│       ├── persistence/
│       │   ├── typeorm/
│       │   │   ├── entities/
│       │   │   │   └── user.orm-entity.ts
│       │   │   ├── repositories/
│       │   │   │   └── user.repository.ts
│       │   │   └── mappers/
│       │   │       └── user.mapper.ts
│       │   └── migrations/
│       ├── queue/
│       │   └── bullmq/
│       │       ├── queues/
│       │       │   └── email.queue.ts
│       │       └── processors/
│       │           └── email.processor.ts
│       ├── cache/
│       │   └── redis/
│       │       └── redis.cache.service.ts
│       └── external/
│           └── payment-gateway/
│               └── payment.adapter.ts
│
├── application/                    # 🟡 APPLICATION - Orquestación
│   ├── commands/
│   │   ├── base/
│   │   │   ├── command.ts
│   │   │   └── command-handler.interface.ts
│   │   └── user/
│   │       ├── create-user.command.ts
│   │       └── create-user.handler.ts
│   │
│   └── queries/
│       ├── base/
│       │   ├── query.ts
│       │   └── query-handler.interface.ts
│       └── user/
│           ├── get-user-by-id.query.ts
│           └── get-user-by-id.handler.ts
│
└── modules/                        # 📦 MODULES - Wiring NestJS
    ├── app.module.ts
    └── user/
        └── user.module.ts
```

---

## 4. Puertos (Interfaces)

Los puertos son **contratos** que el dominio define para interactuar con el mundo exterior. El dominio NO sabe qué implementación se usará.

### Puerto de Salida (Persistence)

```typescript
// core/ports/output/persistence/user.repository.port.ts

import { BaseRepositoryPort } from './repository.port';

export interface User {
  id: string;
  email: string;
  name: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface CreateUserPayload {
  email: string;
  name: string;
  password: string;
}

export interface UserRepositoryPort extends BaseRepositoryPort<User> {
  findByEmail(email: string): Promise<User | null>;
  findByEmailWithPassword(email: string): Promise<User | null>;
  create(payload: CreateUserPayload): Promise<User>;
  update(id: string, payload: Partial<CreateUserPayload>): Promise<User>;
}
```

### Puerto de Salida (Queue)

```typescript
// core/ports/output/queue/queue.port.ts

export interface QueueJob {
  data: Record<string, unknown>;
  options?: {
    delay?: number;
    attempts?: number;
    backoff?: { type: 'exponential' | 'fixed'; delay: number };
  };
}

export interface IQueueService {
  add<T>(queueName: string, job: QueueJob): Promise<string>;
  addBulk<T>(queueName: string, jobs: QueueJob[]): Promise<string[]>;
  process<T>(queueName: string, processor: (job: T) => Promise<void>): void;
}
```

---

## 5. Adaptadores (Implementaciones)

### Adaptador de Persistencia (TypeORM)

```typescript
// adapters/secondary/persistence/typeorm/repositories/user.repository.ts

import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository, DataSource } from 'typeorm';
import { UserRepositoryPort, User, CreateUserPayload } from '@core/ports/output/persistence/user.repository.port';
import { UserOrmEntity } from '../entities/user.orm-entity';
import { UserMapper } from '../mappers/user.mapper';

@Injectable()
export class UserRepository implements UserRepositoryPort {
  constructor(
    @InjectRepository(UserOrmEntity)
    private readonly ormRepository: Repository<UserOrmEntity>,
    private readonly dataSource: DataSource,
  ) {}

  async findById(id: string): Promise<User | null> {
    const orm = await this.ormRepository.findOne({ where: { id } });
    return orm ? UserMapper.toDomain(orm) : null;
  }

  async findByEmail(email: string): Promise<User | null> {
    const orm = await this.ormRepository.findOne({ where: { email } });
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

  async create(payload: CreateUserPayload): Promise<User> {
    const orm = this.ormRepository.create({
      email: payload.email,
      name: payload.name,
      password: payload.password,
    });
    const saved = await this.ormRepository.save(orm);
    return UserMapper.toDomain(saved);
  }

  async update(id: string, payload: Partial<CreateUserPayload>): Promise<User> {
    await this.ormRepository.update(id, payload);
    return this.findById(id);
  }

  async delete(id: string): Promise<void> {
    await this.ormRepository.delete(id);
  }

  async findAll(): Promise<User[]> {
    const orms = await this.ormRepository.find();
    return orms.map(UserMapper.toDomain);
  }
}
```

### Adaptador de Colas (BullMQ)

```typescript
// adapters/secondary/queue/bullmq/bullmq-queue.service.ts

import { Injectable } from '@nestjs/common';
import { Queue } from 'bullmq';
import { IQueueService, QueueJob } from '@core/ports/output/queue/queue.port';

@Injectable()
export class BullMQService implements IQueueService {
  private queues: Map<string, Queue> = new Map();

  getQueue(queueName: string): Queue {
    if (!this.queues.has(queueName)) {
      this.queues.set(
        queueName,
        new Queue(queueName, {
          connection: {
            host: process.env.REDIS_HOST || 'localhost',
            port: parseInt(process.env.REDIS_PORT || '6379'),
          },
        }),
      );
    }
    return this.queues.get(queueName)!;
  }

  async add<T>(queueName: string, job: QueueJob): Promise<string> {
    const queue = this.getQueue(queueName);
    const result = await queue.add(queueName, job.data, job.options);
    return result.id!;
  }

  async addBulk<T>(queueName: string, jobs: QueueJob[]): Promise<string[]> {
    const queue = this.getQueue(queueName);
    const results = await queue.addBulk(
      jobs.map((j) => ({ name: queueName, data: j.data, opts: j.options })),
    );
    return results.map((r) => r.id!);
  }

  process<T>(queueName: string, processor: (job: T) => Promise<void>): void {
    const queue = this.getQueue(queueName);
    queue.process(async (job) => {
      await processor(job.data as T);
    });
  }
}
```

---

## 6. Inyección de Dependencias en NestJS

### Registro de Puertos

```typescript
// modules/user/user.providers.ts

import { Provider } from '@nestjs/common';
import { DataSource } from 'typeorm';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';
import { UserRepository } from '@adapters/secondary/persistence/typeorm/repositories/user.repository';
import { IQueueService } from '@core/ports/output/queue/queue.port';
import { BullMQService } from '@adapters/secondary/queue/bullmq/bullmq-queue.service';

export const USER_REPOSITORY: Provider = {
  provide: UserRepositoryPort,
  useClass: UserRepository,
};

export const QUEUE_SERVICE: Provider = {
  provide: IQueueService,
  useClass: BullMQService,
};

export const USER_PROVIDERS = [
  USER_REPOSITORY,
  QUEUE_SERVICE,
];
```

### Uso en Handler

```typescript
// application/commands/user/create-user.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { CommandBus } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { CreateUserCommand } from './create-user.command';
import { UserRepositoryPort, CreateUserPayload } from '@core/ports/output/persistence/user.repository.port';
import { IQueueService } from '@core/ports/output/queue/queue.port';

@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  constructor(
    @Inject(UserRepositoryPort)
    private readonly userRepository: UserRepositoryPort,
    @Inject(IQueueService)
    private readonly queueService: IQueueService,
  ) {}

  async execute(command: CreateUserCommand): Promise<User> {
    const payload: CreateUserPayload = {
      email: command.dto.email,
      name: command.dto.name,
      password: command.dto.password,
    };

    const user = await this.userRepository.create(payload);

    // Notificar asynchronously via queue - dominio no conoce BullMQ
    await this.queueService.add('welcome-email', {
      data: { userId: user.id, email: user.email },
    });

    return user;
  }
}
```

---

## 7. Mapeo ORM ↔ Dominio (Mapper)

El mapper traduce entre la entidad de la base de datos (ORM) y la entidad del dominio.

```typescript
// adapters/secondary/persistence/typeorm/mappers/user.mapper.ts

import { User } from '@core/ports/output/persistence/user.repository.port';
import { UserOrmEntity } from '../entities/user.orm-entity';

export class UserMapper {
  static toDomain(orm: UserOrmEntity): User {
    return {
      id: orm.id,
      email: orm.email,
      name: orm.name,
      createdAt: orm.createdAt,
      updatedAt: orm.updatedAt,
    };
  }

  static toOrm(domain: User): Partial<UserOrmEntity> {
    return {
      id: domain.id,
      email: domain.email,
      name: domain.name,
    };
  }
}
```

---

## 8. Beneficios de Esta Arquitectura

| Beneficio | Descripción |
|-----------|-------------|
| **Testabilidad** | El dominio se puede testear sin base de datos |
| **Flexibilidad** | Cambiar TypeORM por otro ORM no afecta el dominio |
| **Claridad** | Cada capa tiene responsabilidad única y clara |
| **Mantenibilidad** | Cambios en infraestructura no tocan lógica de negocio |
| **Reusabilidad** | Los casos de uso pueden ejecutarse desde HTTP, CLI o cola |

---

## 9. Errores Comunes a Evitar

### ❌ Acoplamiento directo del dominio a TypeORM

```typescript
// ❌ WRONG - Dominio conoce TypeORM
import { Entity, Column } from 'typeorm';

export class UserEntity {
  @Column()
  email: string;
}
```

### ✅ Inyección de puerto

```typescript
// ✅ CORRECT - Dominio depende de interfaz, no de implementación
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';

export class CreateUserHandler {
  constructor(
    @Inject(UserRepositoryPort)
    private readonly userRepository: UserRepositoryPort,
  ) {}
}
```

### ❌ Lógica de negocio en controladores

```typescript
// ❌ WRONG - Controller con lógica de negocio
@Post('/users')
async createUser(@Body() dto: CreateUserDto) {
  const hash = await bcrypt.hash(dto.password, 10);
  const user = await this.userRepo.save({ ...dto, password: hash });
  await this.emailService.sendWelcome(user.email);
  return user;
}
```

### ✅ Lógica en handlers

```typescript
// ✅ CORRECT - Controller solo traduce, lógica en handler
@Post('/users')
createUser(@Body() dto: CreateUserDto) {
  return this.commandBus.execute(new CreateUserCommand(dto));
}
```

---

## Siguiente Paso

Ver **[CQRS Pattern](./cqrs-pattern.md)** para entender cómo implementar Commands y Queries.

---

*Documento basado en la arquitectura del boilerplate NestJS + TypeORM*