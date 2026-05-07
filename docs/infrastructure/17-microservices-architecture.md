# Arquitectura de Microservicios

> Implementación de arquitectura de microservicios con NestJS en el boilerplate.

## 1. Concepto de Microservicios

Los microservicios son una arquitectura donde la aplicación se divide en servicios pequeños, independientes y desplegables individualmente.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          API GATEWAY                                    │
│                    (nginx / API Gateway NestJS)                        │
└──────────────────────────────┬──────────────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ Auth Service  │    │  Core Service │    │   Tenant      │
│   (Auth)      │    │   (Business) │    │   Service     │
│               │    │               │    │               │
│ - Login       │    │ - Users      │    │ - Tenants    │
│ - Register    │    │ - Accounts   │    │ - Plans       │
│ - JWT         │    │ - Orders     │    │ - Billing     │
└───────┬───────┘    └───────┬───────┘    └───────┬───────┘
        │                    │                      │
        └────────────────────┼──────────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   KAFKA / NATS  │
                    │ (Event Broker)  │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ Notification  │    │   Analytics   │    │    Search     │
│   Service     │    │   Service     │    │   Service     │
│               │    │               │    │               │
│ - Email       │    │ - Metrics    │    │ - Elasticsearch│
│ - SMS         │    │ - Reports    │    │ - Indexing    │
└───────────────┘    └───────────────┘    └───────────────┘
```

---

## 2. Estructura de Servicios

```
services/
├── api-gateway/              # Punto de entrada único
│   ├── src/
│   │   ├── main.ts
│   │   ├── app.module.ts
│   │   └── controllers/     # Routing, Rate limiting
│   ├── package.json
│   └── Dockerfile
│
├── auth-service/             # Autenticación
├── tenant-service/           # Gestión de tenants
├── core-service/             # Lógica de negocio principal
├── notification-service/     # Emails, SMS, Push
├── analytics-service/        # Métricas y reportes
│
└── shared-lib/               # Librería compartida entre servicios
    ├── types/
    ├── events/
    └── utils/
```

---

## 3. Comunicación entre Servicios

### Tipos de Comunicación

| Tipo | Uso | Herramientas |
|------|-----|---------------|
| **Síncrona (Request-Response)** | Consultas, lectura | REST, gRPC |
| **Asíncrona (Eventos)** | Notificaciones, procesos largos | Kafka, NATS, RabbitMQ |
| **mensajería** | Alta reliability | Kafka, NATS |

### Patrones de Comunicación

```
┌─────────────────────────────────────────────────────────────────┐
│                    COMUNICACIÓN SÍNCRONA                       │
│                                                                 │
│   Client → Gateway → Auth Service → Response                   │
│                                                                 │
│   REST:   GET /api/users/:id                                    │
│   gRPC:   GetUserById({ id: "..." })                           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    COMUNICACIÓN ASÍNCRONA                      │
│                                                                 │
│   Auth Service ──publish──► Kafka ──subscribe──► Notification │
│   (evento)                             (procesa async)          │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. NestJS Microservices

```typescript
// microservice.module.ts (servicio que recibe mensajes TCP/gRPC)

import { Module } from '@nestjs/common';
import { ClientsModule, Transport } from '@nestjs/microservices';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'AUTH_SERVICE',
        transport: Transport.KAFKA,
        options: {
          client: {
            clientId: 'core-service',
            brokers: ['localhost:9092'],
          },
          consumer: {
            groupId: 'core-service-consumer',
          },
        },
      },
    ]),
  ],
  controllers: [UsersController],
  providers: [UsersService],
})
export class MicroserviceModule {}
```

---

## 5. API Gateway Pattern

```typescript
// api-gateway/src/controllers/proxy.controller.ts

import { Controller, All, Req, Res } from '@nestjs/common';
import { Injectable } from '@nestjs/common';
import { ClientProxy } from '@nestjs/microservices';
import { Inject } from '@nestjs/common';
import { Request, Response } from 'express';

@Controller()
export class ProxyController {
  constructor(
    @Inject('AUTH_SERVICE') private readonly authClient: ClientProxy,
    @Inject('CORE_SERVICE') private readonly coreClient: ClientProxy,
  ) {}

  @All('auth/:path(*)')
  async proxyAuth(@Req() req: Request, @Res() res: Response) {
    return this.authClient.send(req.method, req.url).pipe();
  }

  @All('users/:path(*)')
  async proxyUsers(@Req() req: Request) {
    return this.coreClient.send({ cmd: 'users.' + req.method }, req.body);
  }

  @All('accounts/:path(*)')
  async proxyAccounts(@Req() req: Request) {
    return this.coreClient.send({ cmd: 'accounts.' + req.method }, req.body);
  }
}
```

---

## 6. Patrón de Servicios en Boilerplate

```typescript
// services/core-service/src/modules/users/users.microservice.ts

import { Controller } from '@nestjs/common';
import { EventPattern, Payload } from '@nestjs/microservices';

@Controller()
export class UsersMicroserviceController {
  
  @EventPattern('user.created')
  async handleUserCreated(@Payload() data: UserCreatedEvent) {
    console.log('User created event received:', data);
    // Procesar evento
  }

  @EventPattern('user.updated')
  async handleUserUpdated(@Payload() data: UserUpdatedEvent) {
    console.log('User updated event received:', data);
  }

  @EventPattern('user.deleted')
  async handleUserDeleted(@Payload() data: UserDeletedEvent) {
    console.log('User deleted event received:', data);
  }
}
```

---

## Siguiente Paso

Ver **[Kafka Setup](./kafka-setup.md)** para implementación de Kafka.

---

*Documento basado en la arquitectura de microservicios del boilerplate*