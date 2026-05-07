# Estructura de Carpetas del Boilerplate

> Guía completa de la organización de archivos y carpetas del proyecto.

## 0. Concepto: Monolito Modular

Este boilerplate implementa un **Monolito Modular** donde cada módulo es autocontenido y sigue la Arquitectura Hexagonal.

```
src/
├── modules/           ← MÓDULOS DEL MONOLITO (cada uno es independiente)
│   ├── users/
│   │   ├── domain/          # Entidades, Value Objects
│   │   ├── application/     # Commands, Queries
│   │   └── infrastructure/ # Repositories, Controllers
│   ├── orders/
│   │   ├── domain/
│   │   ├── application/
│   │   └── infrastructure/
│   └── products/
│       ├── domain/
│       ├── application/
│       └── infrastructure/
│
├── shared/             ← Código compartido entre módulos
│   ├── decorators/
│   ├── filters/
│   └── utils/
│
└── config/            # Configuración global
```

## 1. Estructura Principal

```
src/
├── main.ts                          # Entry point de la aplicación
├── app.module.ts                    # Root module de NestJS
├── config/                         # Configuración global
│   ├── environment/
│   │   ├── environment.ts          # Carga de variables de entorno
│   │   └── validation.schema.ts   # Schema de validación
│   ├── database/
│   │   ├── database.module.ts     # Configuración TypeORM
│   │   └── typeorm.config.ts      # Opciones de conexión
│   └── constants/
│       ├── app.constants.ts
│       └── error-codes.constant.ts
│
├── shared/                        # 🔵 SHARED - Código común a todos los módulos
│   ├── decorators/
│   │   ├── current-user.decorator.ts
│   │   ├── roles.decorator.ts
│   │   └── [feature].decorator.ts
│   │
│   ├── filters/
│   │   ├── http-exception.filter.ts
│   │   ├── all-exceptions.filter.ts
│   │   └── [feature].filter.ts
│   │
│   ├── interceptors/
│   │   ├── logging.interceptor.ts
│   │   ├── transform.interceptor.ts
│   │   └── [feature].interceptor.ts
│   │
│   ├── pipes/
│   │   ├── validation.pipe.ts
│   │   └── [feature].pipe.ts
│   │
│   ├── constants/
│   │   ├── index.ts
│   │   ├── app.constants.ts
│   │   └── error-codes.constant.ts
│   │
│   ├── utils/
│   │   ├── string.utils.ts
│   │   ├── date.utils.ts
│   │   ├── crypto.utils.ts
│   │   └── [feature].utils.ts
│   │
│   └── types/
│       ├── index.ts
│       ├── common.types.ts
│       └── [feature].types.ts
│
└── modules/                        # 📦 MODULES - Cada módulo es independiente
│   ├── app/
│   │   └── app.module.ts          # Root module
│   │
│   ├── [module]/
│   │   ├── [module].module.ts    # Module NestJS
│   │   ├── domain/               # 🟢 DOMAIN - Entidades del dominio
│   │   │   ├── entities/
│   │   │   │   ├── base/
│   │   │   │   │   ├── base.entity.ts
│   │   │   │   │   └── base-id.entity.ts
│   │   │   │   ├── user.entity.ts
│   │   │   │   └── [module].entity.ts
│   │   │   │
│   │   │   ├── value-objects/
│   │   │   │   ├── email.vo.ts
│   │   │   │   └── [concept].vo.ts
│   │   │   │
│   │   │   ├── services/
│   │   │   │   └── [module].domain-service.ts
│   │   │   │
│   │   │   └── aggregates/
│   │   │       └── [module].aggregate.ts
│   │   │
│   │   ├── ports/                # 🔌 PUERTOS - Interfaces del dominio
│   │   │   ├── input/
│   │   │   │   └── [action].[entity].port.ts
│   │   │   └── output/
│   │   │       ├── persistence/
│   │   │       │   ├── repository.port.ts
│   │   │       │   └── [entity].repository.port.ts
│   │   │       ├── queue/
│   │   │       │   └── queue.port.ts
│   │   │       └── notification/
│   │   │           └── notification.port.ts
│   │   │
│   │   └── events/               # Domain Events
│   │       └── [domain]-created.event.ts
│   │
│   │   ├── application/          # 🟡 APPLICATION - CQRS
│   │   │   ├── commands/
│   │   │   │   ├── base/
│   │   │   │   │   ├── command.ts
│   │   │   │   │   └── command-handler.interface.ts
│   │   │   │   ├── create-[entity].command.ts
│   │   │   │   ├── create-[entity].handler.ts
│   │   │   │   ├── update-[entity].command.ts
│   │   │   │   └── update-[entity].handler.ts
│   │   │   │
│   │   │   └── queries/
│   │   │       ├── base/
│   │   │       │   ├── query.ts
│   │   │       │   └── query-handler.interface.ts
│   │   │       ├── get-[entity]-by-id.query.ts
│   │   │       ├── get-[entity]-by-id.handler.ts
│   │   │       └── get-[entities]-paginated.query.ts
│   │   │
│   │   ├── infrastructure/       # 🟢 INFRASTRUCTURE - Implementaciones
│   │   │   ├── adapters/
│   │   │   │   ├── primary/
│   │   │   │   │   ├── http/
│   │   │   │   │   ├── controllers/
│   │   │   │   │   │   ├── base.controller.ts
│   │   │   │   │   │   └── [module].controller.ts
│   │   │   │   │   │
│   │   │   │   │   ├── dto/
│   │   │   │   │   │   ├── request/
│   │   │   │   │   │   │   ├── create-[entity].dto.ts
│   │   │   │   │   │   │   └── update-[entity].dto.ts
│   │   │   │   │   │   └── response/
│   │   │   │   │   │       └── [entity]-response.dto.ts
│   │   │   │   │   │
│   │   │   │   │   ├── guards/
│   │   │   │   │   │   ├── auth.guard.ts
│   │   │   │   │   │   └── roles.guard.ts
│   │   │   │   │   └── pipes/
│   │   │   │   │       └── validation.pipe.ts
│   │   │   │   │
│   │   │   │   └── secondary/
│   │   │   │       ├── persistence/
│   │   │   │       │   ├── typeorm/
│   │   │   │       │   │   ├── entities/
│   │   │   │       │   │   │   ├── base.orm-entity.ts
│   │   │   │       │   │   │   └── [module].orm-entity.ts
│   │   │   │       │   │   │
│   │   │   │       │   │   ├── repositories/
│   │   │   │       │   │   │   ├── base.repository.ts
│   │   │   │       │   │   │   └── [module].repository.ts
│   │   │   │       │   │   │
│   │   │   │       │   │   └── mappers/
│   │   │   │       │   │       └── [module].mapper.ts
│   │   │   │       │   │
│   │   │   │       │   └── migrations/
│   │   │   │       │
│   │   │   │       ├── queue/
│   │   │   │       │   └── bullmq/
│   │   │   │       │       ├── queues/
│   │   │   │       │       └── processors/
│   │   │   │       │
│   │   │   │       └── cache/
│   │   │   │           └── redis/
│   │   │   │
│   │   │   └── services/
│   │   │       └── [module].service.ts
│   │   │
│   │   └── [module].module.ts     # Registro del módulo
│   │
│   ├── auth/
│   │   ├── auth.module.ts
│   │   ├── strategies/
│   │   │   ├── jwt.strategy.ts
│   │   │   └── local.strategy.ts
│   │   └── guards/
│   │
│   └── health/
│       └── health.module.ts
```
src/
├── modules/           ← MÓDULOS DEL MONOLITO (cada carpeta = un módulo independiente)
│   ├── users/
│   ├── orders/
│   └── products/
│
├── core/               ← CORE COMPARTIDO (domain, ports)
├── adapters/           ← IMPLEMENTACIONES (HTTP, DB, Redis)
└── application/        ← CQRS (Commands/Queries)
```

Cada módulo en `modules/` sigue la Arquitectura Hexagonal internamente.

## 1. Estructura Principal

```
src/
├── main.ts                          # Entry point de la aplicación
├── app.module.ts                    # Root module de NestJS
├── config/                         # Configuración global
│   ├── environment/
│   │   ├── environment.ts          # Carga de variables de entorno
│   │   └── validation.schema.ts   # Schema de validación (Joi/zod)
│   ├── database/
│   │   ├── database.module.ts     # Configuración TypeORM
│   │   └── typeorm.config.ts      # Opciones de conexión
│   └── constants/
│       ├── app.constants.ts
│       └── error-codes.constant.ts
│
├── core/                            # 🟢 DOMAIN - Lógica de negocio pura
│   ├── domain/
│   │   ├── entities/
│   │   │   ├── base/
│   │   │   │   ├── base.entity.ts          # Entidad base con campos comunes
│   │   │   │   └── base-id.entity.ts      # Entidad base con ID
│   │   │   ├── user.entity.ts
│   │   │   ├── order.entity.ts
│   │   │   └── [module].entity.ts
│   │   │
│   │   ├── value-objects/
│   │   │   ├── email.vo.ts               # Value Object para email
│   │   │   ├── money.vo.ts               # Value Object para dinero
│   │   │   └── [concept].vo.ts
│   │   │
│   │   ├── services/
│   │   │   ├── user.domain-service.ts    # Servicio de dominio
│   │   │   └── [module].domain-service.ts
│   │   │
│   │   └── aggregates/
│   │       ├── order.aggregate.ts      # Agregado raíz
│   │       └── [module].aggregate.ts
│   │
│   ├── ports/                       # Interfaces - Contratos del dominio
│   │   ├── input/                     # Puertos de entrada (Use Cases)
│   │   │   └── [action].[entity].port.ts
│   │   │
│   │   └── output/                    # Puertos de salida (Infraestructura)
│   │       ├── persistence/
│   │       │   ├── repository.port.ts  # Interfaz base de repositorio
│   │       │   └── [entity].repository.port.ts
│   │       ├── queue/
│   │       │   └── queue.port.ts       # Interfaz de colas
│   │       ├── cache/
│   │       │   └── cache.port.ts      # Interfaz de cache
│   │       └── notification/
│   │           └── notification.port.ts
│   │
│   └── events/                      # Domain Events
│       ├── base-domain-event.ts
│       ├── user-created.event.ts
│       └── [domain]-created.event.ts
│
├── adapters/                        # 🔵 ADAPTERS - Implementaciones concretas
│   ├── primary/                     # Driving (Adaptadores de entrada)
│   │   ├── http/
│   │   │   ├── controllers/
│   │   │   │   ├── base.controller.ts
│   │   │   │   ├── user.controller.ts
│   │   │   │   └── [module].controller.ts
│   │   │   │
│   │   │   ├── dto/
│   │   │   │   ├── request/
│   │   │   │   │   ├── create-[entity].dto.ts
│   │   │   │   │   ├── update-[entity].dto.ts
│   │   │   │   │   └── [action]-[entity].dto.ts
│   │   │   │   │
│   │   │   │   └── response/
│   │   │   │       ├── [entity]-response.dto.ts
│   │   │   │       ├── paginated-response.dto.ts
│   │   │   │       └── error-response.dto.ts
│   │   │   │
│   │   │   ├── guards/
│   │   │   │   ├── auth.guard.ts
│   │   │   │   ├── jwt-auth.guard.ts
│   │   │   │   ├── roles.guard.ts
│   │   │   │   └── [module].guard.ts
│   │   │   │
│   │   │   ├── interceptors/
│   │   │   │   ├── logging.interceptor.ts
│   │   │   │   ├── transform.interceptor.ts
│   │   │   │   └── [feature].interceptor.ts
│   │   │   │
│   │   │   └── pipes/
│   │   │       ├── validation.pipe.ts
│   │   │       └── parse-id.pipe.ts
│   │   │
│   │   └── grpc/                    # Adaptador gRPC (opcional)
│   │       └── [service].grpc.ts
│   │
│   └── secondary/                   # Driven (Adaptadores de salida)
│       ├── persistence/
│       │   ├── typeorm/
│       │   │   ├── entities/
│       │   │   │   ├── base.orm-entity.ts
│       │   │   │   ├── user.orm-entity.ts
│       │   │   │   └── [module].orm-entity.ts
│       │   │   │
│       │   │   ├── repositories/
│       │   │   │   ├── base.repository.ts
│       │   │   │   ├── user.repository.ts
│       │   │   │   └── [module].repository.ts
│       │   │   │
│       │   │   └── mappers/
│       │   │       ├── base.mapper.ts
│       │   │       ├── user.mapper.ts
│       │   │       └── [module].mapper.ts
│       │   │
│       │   └── migrations/          # Migraciones TypeORM
│       │       ├── 1700000000000-CreateUsersTable.ts
│       │       └── [timestamp]-[description].ts
│       │
│       ├── queue/
│       │   └── bullmq/
│       │       ├── queues/
│       │       │   ├── email.queue.ts
│       │       │   ├── pdf.queue.ts
│       │       │   └── [feature].queue.ts
│       │       │
│       │       ├── processors/
│       │       │   ├── email.processor.ts
│       │       │   └── [feature].processor.ts
│       │       │
│       │       └── bullmq.module.ts
│       │
│       ├── cache/
│       │   └── redis/
│       │       ├── redis.module.ts
│       │       ├── redis-cache.service.ts
│       │       └── redis-manager.service.ts
│       │
│       ├── external/               # Adaptadores para APIs externas
│       │   ├── payment-gateway/
│       │   │   └── payment.adapter.ts
│       │   ├── email-provider/
│       │   │   └── email.adapter.ts
│       │   └── [external-service]/
│       │       └── [service].adapter.ts
│       │
│       └── logging/
│           ├── elk/
│           │   └── elk.logger.ts
│           └── pino/
│               └── pino.logger.ts
│
├── application/                    # 🟡 APPLICATION - Casos de uso CQRS
│   ├── commands/                   # Commands (escritura)
│   │   ├── base/
│   │   │   ├── command.ts          # Clase base Command
│   │   │   └── command-handler.interface.ts
│   │   │
│   │   └── [module]/
│   │       ├── create-[entity].command.ts
│   │       ├── create-[entity].handler.ts
│   │       ├── update-[entity].command.ts
│   │       ├── update-[entity].handler.ts
│   │       ├── delete-[entity].command.ts
│   │       └── delete-[entity].handler.ts
│   │
│   ├── queries/                    # Queries (lectura)
│   │   ├── base/
│   │   │   ├── query.ts
│   │   │   └── query-handler.interface.ts
│   │   │
│   │   └── [module]/
│   │       ├── get-[entity]-by-id.query.ts
│   │       ├── get-[entity]-by-id.handler.ts
│   │       ├── get-[entities]-paginated.query.ts
│   │       └── get-[entities]-paginated.handler.ts
│   │
│   └── dtos/
│       └── common/
│           ├── pagination.dto.ts
│           └── [common].dto.ts
│
├── modules/                        # 📦 MODULES - Organización NestJS
│   ├── app/
│   │   └── app.module.ts          # Root module
│   │
│   ├── [module]/
│   │   ├── [module].module.ts    # Module principal del feature
│   │   ├── [module].controller.ts  # Puede estar aquí o en adapters/primary
│   │   ├── [module].providers.ts   # Proveedores del módulo
│   │   └── [module].service.ts     # Servicios adicionales si aplica
│   │
│   ├── auth/
│   │   ├── auth.module.ts
│   │   ├── strategies/
│   │   │   ├── jwt.strategy.ts
│   │   │   ├── local.strategy.ts
│   │   │   └── [strategy].strategy.ts
│   │   ├── guards/
│   │   │   ├── jwt-auth.guard.ts
│   │   │   ├── roles.guard.ts
│   │   │   └── [guard].guard.ts
│   │   └── decorators/
│   │       ├── current-user.decorator.ts
│   │       └── roles.decorator.ts
│   │
│   ├── health/
│   │   └── health.module.ts
│   │
│   └── [shared-module]/
│       └── [module].module.ts
│
└── shared/                        # 🟣 SHARED - Código común
    ├── decorators/
    │   ├── current-user.decorator.ts
    │   ├── roles.decorator.ts
    │   └── [feature].decorator.ts
    │
    ├── filters/
    │   ├── http-exception.filter.ts
    │   ├── all-exceptions.filter.ts
    │   └── [feature].filter.ts
    │
    ├── interceptors/
    │   ├── logging.interceptor.ts
    │   ├── transform.interceptor.ts
    │   └── [feature].interceptor.ts
    │
    ├── pipes/
    │   ├── validation.pipe.ts
    │   └── [feature].pipe.ts
    │
    ├── constants/
    │   ├── index.ts
    │   ├── app.constants.ts
    │   └── error-codes.constant.ts
    │
    ├── utils/
    │   ├── string.utils.ts
    │   ├── date.utils.ts
    │   ├── crypto.utils.ts
    │   └── [feature].utils.ts
    │
    └── types/
        ├── index.ts
        ├── common.types.ts
        └── [feature].types.ts
```

---

## 2. Carpeta por Módulo Feature

Cada módulo feature sigue la misma estructura:

```
modules/users/
├── users.module.ts              # Definición del módulo
├── users.controller.ts         # Controlador (puede estar en adapters)
├── users.providers.ts          # Proveedores específicos
├── users.service.ts            # Servicios complementarios
├── users.subscriber.ts         # TypeORM Subscriber (si aplica)
└── dtos/
    ├── create-user.dto.ts
    └── user-response.dto.ts
```

---

## 3. Convenciones de Archivos

| Tipo de Archivo | Sufijo/Patrón | Ejemplo |
|-----------------|---------------|---------|
| Entidad de Dominio | `.entity.ts` | `user.entity.ts` |
| Entidad ORM | `.orm-entity.ts` | `user.orm-entity.ts` |
| Value Object | `.vo.ts` o `.ts` | `email.vo.ts`, `money.ts` |
| Puerto/Interfaz | `.port.ts` | `user.repository.port.ts` |
| Repositorio | `.repository.ts` | `user.repository.ts` |
| Command | `.command.ts` | `create-user.command.ts` |
| Command Handler | `.handler.ts` | `create-user.handler.ts` |
| Query | `.query.ts` | `get-user-by-id.query.ts` |
| Query Handler | `.handler.ts` | `get-user-by-id.handler.ts` |
| DTO Input | `.dto.ts` | `create-user.dto.ts` |
| DTO Output | `.dto.ts` o `.response.ts` | `user-response.dto.ts` |
| Mapper | `.mapper.ts` | `user.mapper.ts` |
| Controlador | `.controller.ts` | `user.controller.ts` |
| Servicio | `.service.ts` | `user.service.ts` |
| Módulo | `.module.ts` | `user.module.ts` |

---

## 4. Patrón de Imports

### Imports del Core (Dominio)

```typescript
// Usar alias @core configurado en tsconfig
import { UserEntity } from '@core/domain/entities/user.entity';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';
import { CreateUserCommand } from '@application/commands/user/create-user.command';
```

### Imports de Adaptadores

```typescript
// Usar alias @adapters configurado en tsconfig
import { UserOrmEntity } from '@adapters/secondary/persistence/typeorm/entities/user.orm-entity';
import { UserRepository } from '@adapters/secondary/persistence/typeorm/repositories/user.repository';
import { BullMQService } from '@adapters/secondary/queue/bullmq/bullmq-queue.service';
```

### Imports de Módulos

```typescript
// Usar alias @modules configurado en tsconfig
import { UsersModule } from '@modules/users/users.module';
import { AuthModule } from '@modules/auth/auth.module';
```

---

## 5. tsconfig.json Paths

```json
{
  "compilerOptions": {
    "baseUrl": "./src",
    "paths": {
      "@core/*": ["core/*"],
      "@adapters/*": ["adapters/*"],
      "@application/*": ["application/*"],
      "@modules/*": ["modules/*"],
      "@shared/*": ["shared/*"],
      "@config/*": ["config/*"]
    }
  }
}
```

---

## 6. Estructura de Tests

```
src/
├── [module]/
│   ├── __tests__/
│   │   ├── unit/
│   │   │   ├── [module].service.spec.ts
│   │   │   ├── [entity].entity.spec.ts
│   │   │   └── [handler].handler.spec.ts
│   │   │
│   │   ├── integration/
│   │   │   ├── [module].controller.spec.ts
│   │   │   └── [module].repository.spec.ts
│   │   │
│   │   └── mocks/
│   │       ├── repositories.mock.ts
│   │       └── services.mock.ts
│   │
│   └── [module].module.ts
│
├── app.e2e-spec.ts             # Tests E2E
└── jest.config.js
```

---

## 7. Diferencia entre Módulos y Capas

| Concepto | Descripción |
|----------|-------------|
| **Módulo (NestJS)** | Unidad organizativa que agrupa componentes relacionados (controllers, providers, imports) |
| **Capa (Arquitectura)** | Nivel de abstracción que define responsabilidad (Core vs Application vs Adapters) |
| **Relación** | Un módulo puede contener componentes de múltiples capas |

```
┌─────────────────────────────────────────────────────────┐
│                      MODULE                             │
│  ┌───────────────────────────────────────────────────┐  │
│  │  NestJS Module (UsersModule)                     │  │
│  │                                                   │  │
│  │   ├── controllers/      → adapters/primary/http  │  │
│  │   ├── handlers/         → application/           │  │
│  │   ├── services/         → domain/                │  │
│  │   ├── repositories/     → adapters/secondary     │  │
│  │   └── imports/          → otros módulos          │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## Siguiente Paso

Ver **[Naming Conventions](./naming-conventions.md)** para los estándares de nomenclatura.

---

*Documento basado en la estructura del boilerplate*