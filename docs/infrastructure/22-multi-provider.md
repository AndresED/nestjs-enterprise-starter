# Multi-Provider Strategy

> Implementación de múltiples proveedores de mensajería en el boilerplate.

## 1. Concepto

El patrón multi-provider permite cambiar entre diferentes transportadores de mensajes (Kafka, NATS, MQTT, RabbitMQ) sin modificar la lógica de negocio.

```
┌─────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                          │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │               IMessageBrokerPort                        │   │
│   │  (Interfaz común - el dominio solo conoce esta)        │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
└──────────────────────────────┼──────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ KafkaAdapter  │    │  NATSAdapter  │    │  MQTTAdapter  │
│               │    │               │    │               │
│ publish()     │    │ publish()     │    │ publish()     │
│ subscribe()   │    │ subscribe()   │    │ subscribe()   │
└───────────────┘    └───────────────┘    └───────────────┘
```

---

## 2. Interfaz Común (Puerto)

```typescript
// core/ports/output/messaging/message-broker.port.ts

export interface MessageEnvelope<T = any> {
  id: string;
  type: string;
  payload: T;
  timestamp: string;
  correlationId?: string;
  headers?: Record<string, string>;
}

export interface IMessageBroker {
  // Publicar mensaje
  publish(topic: string, message: MessageEnvelope): Promise<void>;
  
  // Suscribirse a topic
  subscribe(topic: string, handler: (message: MessageEnvelope) => Promise<void>): Promise<void>;
  
  // Verificar conexión
  isConnected(): Promise<boolean>;
  
  // Cerrar conexión
  disconnect(): Promise<void>;
}

export interface MessageBrokerConfig {
  type: 'kafka' | 'nats' | 'mqtt' | 'rabbitmq';
  options: Record<string, any>;
}
```

---

## 3. Implementaciones por Proveedor

### Kafka Adapter

```typescript
// adapters/secondary/messaging/kafka-adapter.ts

import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { Kafka, Producer, Consumer } from 'kafkajs';
import { IMessageBroker, MessageEnvelope } from '@core/ports/output/messaging/message-broker.port';

@Injectable()
export class KafkaMessageBroker implements IMessageBroker, OnModuleInit, OnModuleDestroy {
  private kafka: Kafka;
  private producer: Producer;
  private consumer: Consumer;
  private handlers: Map<string, (msg: MessageEnvelope) => Promise<void>> = new Map();

  constructor(private config: { brokers: string[]; clientId: string; groupId: string }) {
    this.kafka = new Kafka({
      clientId: config.clientId,
      brokers: config.brokers,
    });
    this.producer = this.kafka.producer();
    this.consumer = this.kafka.consumer({ groupId: config.groupId });
  }

  async onModuleInit() {
    await this.producer.connect();
    await this.consumer.connect();
  }

  async onModuleDestroy() {
    await this.producer.disconnect();
    await this.consumer.disconnect();
  }

  async publish(topic: string, message: MessageEnvelope): Promise<void> {
    await this.producer.send({
      topic,
      messages: [{ key: message.id, value: JSON.stringify(message) }],
    });
  }

  async subscribe(topic: string, handler: (msg: MessageEnvelope) => Promise<void>): Promise<void> {
    await this.consumer.subscribe({ topic, fromBeginning: false });
    this.handlers.set(topic, handler);
    
    await this.consumer.run({
      eachMessage: async ({ topic, message }) => {
        const envelope = JSON.parse(message.value!.toString());
        const handler = this.handlers.get(topic);
        if (handler) await handler(envelope);
      },
    });
  }

  async isConnected(): Promise<boolean> {
    return this.producer.isConnected();
  }

  async disconnect(): Promise<void> {
    await this.producer.disconnect();
  }
}
```

### NATS Adapter

```typescript
// adapters/secondary/messaging/nats-adapter.ts

import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { NatsClient } from 'nats';
import { IMessageBroker, MessageEnvelope } from '@core/ports/output/messaging/message-broker.port';

@Injectable()
export class NatsMessageBroker implements IMessageBroker, OnModuleInit, OnModuleDestroy {
  private client: NatsClient;
  private handlers: Map<string, (msg: MessageEnvelope) => Promise<void>> = new Map();

  constructor(private config: { servers: string[] }) {
    this.client = new NatsClient({ servers: config.servers });
  }

  async onModuleInit() {
    await this.client.connect();
  }

  async onModuleDestroy() {
    await this.client.close();
  }

  async publish(topic: string, message: MessageEnvelope): Promise<void> {
    await this.client.publish(topic, JSON.stringify(message));
  }

  async subscribe(topic: string, handler: (msg: MessageEnvelope) => Promise<void>): Promise<void> {
    const subscription = await this.client.subscribe(topic);
    this.handlers.set(topic, handler);
    
    (async () => {
      for await (const msg of subscription) {
        const envelope = JSON.parse(msg.data?.toString() || '{}');
        const h = this.handlers.get(topic);
        if (h) await h(envelope);
      }
    })();
  }

  async isConnected(): Promise<boolean> {
    return this.client.isConnected();
  }

  async disconnect(): Promise<void> {
    await this.client.close();
  }
}
```

### MQTT Adapter

```typescript
// adapters/secondary/messaging/mqtt-adapter.ts

import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { connect, MqttClient } from 'mqtt';
import { IMessageBroker, MessageEnvelope } from '@core/ports/output/messaging/message-broker.port';

@Injectable()
export class MqttMessageBroker implements IMessageBroker, OnModuleInit, OnModuleDestroy {
  private client: MqttClient;
  private handlers: Map<string, (msg: MessageEnvelope) => Promise<void>> = new Map();

  constructor(private config: { url: string; username?: string; password?: string }) {
    this.client = connect(config.url, {
      username: config.username,
      password: config.password,
    });
  }

  async onModuleInit() {
    // Connection established
  }

  async onModuleDestroy() {
    this.client.end();
  }

  async publish(topic: string, message: MessageEnvelope): Promise<void> {
    return new Promise((resolve, reject) => {
      this.client.publish(topic, JSON.stringify(message), {}, (err) => {
        if (err) reject(err);
        else resolve();
      });
    });
  }

  async subscribe(topic: string, handler: (msg: MessageEnvelope) => Promise<void>): Promise<void> {
    this.handlers.set(topic, handler);
    this.client.subscribe(topic);
    this.client.on('message', (t, buf) => {
      if (t === topic) {
        const envelope = JSON.parse(buf.toString());
        const h = this.handlers.get(topic);
        if (h) h(envelope);
      }
    });
  }

  async isConnected(): Promise<boolean> {
    return this.client.connected;
  }

  async disconnect(): Promise<void> {
    this.client.end();
  }
}
```

---

## 4. Factory para Crear Adaptadores

```typescript
// adapters/secondary/messaging/message-broker.factory.ts

import { IMessageBroker, MessageBrokerConfig } from '@core/ports/output/messaging/message-broker.port';
import { KafkaMessageBroker } from './kafka-adapter';
import { NatsMessageBroker } from './nats-adapter';
import { MqttMessageBroker } from './mqtt-adapter';

export class MessageBrokerFactory {
  static create(config: MessageBrokerConfig): IMessageBroker {
    switch (config.type) {
      case 'kafka':
        return new KafkaMessageBroker(config.options);
      case 'nats':
        return new NatsMessageBroker(config.options);
      case 'mqtt':
        return new MqttMessageBroker(config.options);
      default:
        throw new Error(`Unsupported message broker: ${config.type}`);
    }
  }
}
```

---

## 5. Uso en Aplicación

```typescript
// modules/messaging/messaging.module.ts

import { Module, Global } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { IMessageBroker } from '@core/ports/output/messaging/message-broker.port';
import { MessageBrokerFactory } from '@adapters/secondary/messaging/message-broker.factory';

@Global()
@Module({
  providers: [
    {
      provide: IMessageBroker,
      useFactory: (configService: ConfigService) => {
        const brokerType = configService.get<string>('MESSAGE_BROKER_TYPE') || 'kafka';
        return MessageBrokerFactory.create({
          type: brokerType as any,
          options: {
            // Configuración según el tipo
            ...configService.get(`messageBroker.${brokerType}`),
          },
        });
      },
      inject: [ConfigService],
    },
  ],
  exports: [IMessageBroker],
})
export class MessagingModule {}
```

---

## 6. Configuración por Entorno

```typescript
// .env

# Para desarrollo local (Redis + BullMQ interno)
MESSAGE_BROKER_TYPE=kafka
KAFKA_BROKERS=localhost:9092

# Para producción (NATS)
# MESSAGE_BROKER_TYPE=nats
# NATS_SERVERS=nats://localhost:4222

# Para IoT (MQTT)
# MESSAGE_BROKER_TYPE=mqtt
# MQTT_URL=mqtt://localhost:1883
```

---

## 7. Cuándo Usar Cada Proveedor

| Proveedor | Caso de Uso | Ventajas |
|-----------|-------------|----------|
| **Kafka** | Alta throughput, event sourcing, replay | Escalabilidad, retención |
| **NATS** | Ultra-low latency, streaming | Velocidad, simplicidad |
| **MQTT** | IoT, dispositivos móviles | Ligero, conexiones inestables |
| **RabbitMQ** | Colas complejas, routing | Flexible,很多 features |

---

## Resumen: Escenario 3 Completado

### Contenido Cubierto:
- ✅ Arquitectura de Microservicios
- ✅ Kafka Setup
- ✅ Outbox Pattern
- ✅ Estrategia de Idempotencia
- ✅ Retry + DLQ Strategy
- ✅ Multi-Provider Strategy

---

## 📊 Resumen Final - Wiki Completa

| Escenario | Documentos | Estado |
|-----------|------------|--------|
| Escenario 1: REST Monolito Modular | 11 | ✅ COMPLETO |
| Escenario 2: Multitenant | 5 | ✅ COMPLETO |
| Escenario 3: Microservicios | 6 | ✅ COMPLETO |
| **TOTAL** | **22** | **✅ COMPLETO** |

---

## Archivos Generados

```
.sisyphus/drafts/
├── 01-hexagonal-architecture.md
├── 02-folder-structure.md
├── 03-naming-conventions.md
├── 04-cqrs-pattern.md
├── 05-create-module-guide.md
├── 06-typeorm-entities.md
├── 07-typeorm-repositories.md
├── 08-tdd-strategy.md
├── 09-exception-filters.md
├── 10-jwt-auth.md
├── 11-bullmq-setup.md
├── 12-multitenant-intro.md
├── 13-tenant-resolver.md
├── 14-tenant-interceptor.md
├── 15-tenant-repository.md
├── 16-multitenant-guide.md
├── 17-microservices-architecture.md
├── 18-kafka-setup.md
├── 19-outbox-pattern.md
├── 20-idempotency.md
├── 21-retry-dlq.md
└── 22-multi-provider.md
```

---

## ✅ DOCUMENTACIÓN COMPLETA

La wiki está lista con **22 documentos** que cubren:
- Arquitectura Hexagonal + CQRS
- Estructura de Carpetas + Naming
- TypeORM + Testing
- Autenticación JWT + Colas BullMQ
- Multitenant (Tenant Resolver, Interceptor, Repository)
- Microservicios (Kafka, Outbox, Idempotencia, Retry, Multi-Provider)

**¿Necesitas que genere algo adicional o hay algún ajuste que deba hacer?**

---

*Documento basado en la estrategia multi-provider del boilerplate*