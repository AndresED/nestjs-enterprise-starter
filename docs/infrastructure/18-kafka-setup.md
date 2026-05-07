# Kafka - Configuración de Eventos

> Implementación de Kafka para comunicación inter-servicios en el boilerplate.

## 1. Instalación y Configuración

```bash
# Dependencies
npm install @nestjs/microservices kafkajs
npm install kafkajs
```

```typescript
// config/kafka/kafka.config.ts

import { KafkaConfig, ConsumerConfig, ProducerConfig } from 'kafkajs';

export const kafkaConfig: KafkaConfig = {
  clientId: 'boilerplate-service',
  brokers: [
    process.env.KAFKA_BROKER || 'localhost:9092',
  ],
  retry: {
    initialRetryTime: 100,
    retries: 8,
  },
};

export const producerConfig: ProducerConfig = {
  allowAutoTopicCreation: true,
  transactionTimeout: 30000,
};

export const consumerConfig: ConsumerConfig = {
  groupId: process.env.KAFKA_GROUP_ID || 'boilerplate-consumer',
  sessionTimeout: 30000,
  heartbeatInterval: 3000,
};
```

---

## 2. Event Envelope (Estructura de Mensaje)

```typescript
// core/events/event-envelope.ts

export interface EventEnvelope<T = any> {
  // Metadata
  eventId: string;
  eventType: string;
  source: string;
  timestamp: string;
  correlationId?: string;
  causationId?: string;
  
  // Payload
  payload: T;
  
  // Metadata adicional
  metadata?: Record<string, any>;
}

export interface EventMetadata {
  traceId?: string;
  userId?: string;
  tenantId?: string;
  version: string;
}

// Factory para crear eventos
export class EventEnvelopeFactory {
  static create<T>(
    eventType: string,
    payload: T,
    options?: {
      correlationId?: string;
      source?: string;
      metadata?: Record<string, any>;
    },
  ): EventEnvelope<T> {
    return {
      eventId: crypto.randomUUID(),
      eventType,
      source: options?.source || process.env.SERVICE_NAME || 'unknown',
      timestamp: new Date().toISOString(),
      correlationId: options?.correlationId || crypto.randomUUID(),
      payload,
      metadata: options?.metadata,
    };
  }
}
```

---

## 3. Productor de Eventos

```typescript
// adapters/secondary/messaging/kafka/kafka-producer.service.ts

import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { Kafka, Producer, ProducerRecord } from 'kafkajs';
import { EventEnvelope, EventEnvelopeFactory } from '@core/events/event-envelope';
import { Logger } from '@nestjs/common';

@Injectable()
export class KafkaProducerService implements OnModuleInit, OnModuleDestroy {
  private readonly logger = new Logger(KafkaProducerService.name);
  private kafka: Kafka;
  private producer: Producer;

  constructor() {
    this.kafka = new Kafka({
      clientId: process.env.SERVICE_NAME || 'producer-service',
      brokers: [process.env.KAFKA_BROKER || 'localhost:9092'],
    });
    
    this.producer = this.kafka.producer();
  }

  async onModuleInit() {
    await this.producer.connect();
    this.logger.log('Kafka producer connected');
  }

  async onModuleDestroy() {
    await this.producer.disconnect();
    this.logger.log('Kafka producer disconnected');
  }

  /**
   * Publicar evento a un topic
   */
  async publish<T>(
    topic: string,
    eventType: string,
    payload: T,
    options?: {
      correlationId?: string;
      key?: string; // Para partitioning
    },
  ): Promise<void> {
    const envelope = EventEnvelopeFactory.create(eventType, payload, {
      source: process.env.SERVICE_NAME,
      correlationId: options?.correlationId,
    });

    const record: ProducerRecord = {
      topic,
      messages: [
        {
          key: options?.key || envelope.eventId,
          value: JSON.stringify(envelope),
          headers: {
            'event-type': eventType,
            'correlation-id': envelope.correlationId || '',
          },
        },
      ],
    };

    await this.producer.send(record);
    this.logger.log(`Published event ${eventType} to topic ${topic}`);
  }

  /**
   * Publicar múltiples eventos (batch)
   */
  async publishBatch<T>(
    topic: string,
    events: Array<{ eventType: string; payload: T; key?: string }>,
  ): Promise<void> {
    const messages = events.map((event) => ({
      key: event.key || crypto.randomUUID(),
      value: JSON.stringify(
        EventEnvelopeFactory.create(event.eventType, event.payload),
      ),
    }));

    await this.producer.send({
      topic,
      messages,
    });
  }
}
```

---

## 4. Consumidor de Eventos

```typescript
// adapters/secondary/messaging/kafka/kafka-consumer.service.ts

import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { Kafka, Consumer, EachMessagePayload } from 'kafkajs';
import { EventEnvelope } from '@core/events/event-envelope';
import { Logger } from '@nestjs/common';

interface EventHandler {
  handle(event: EventEnvelope): Promise<void>;
}

@Injectable()
export class KafkaConsumerService implements OnModuleInit, OnModuleDestroy {
  private readonly logger = new Logger(KafkaConsumerService.name);
  private kafka: Kafka;
  private consumer: Consumer;
  private handlers: Map<string, EventHandler> = new Map();

  constructor(
    private readonly topic: string,
    private readonly groupId: string,
  ) {
    this.kafka = new Kafka({
      clientId: process.env.SERVICE_NAME || 'consumer-service',
      brokers: [process.env.KAFKA_BROKER || 'localhost:9092'],
    });

    this.consumer = this.kafka.consumer({ groupId });
  }

  async onModuleInit() {
    await this.consumer.connect();
    await this.consumer.subscribe({ topic: this.topic, fromBeginning: false });
    
    await this.consumer.run({
      eachMessage: this.handleMessage.bind(this),
    });
    
    this.logger.log(`Kafka consumer subscribed to topic: ${this.topic}`);
  }

  async onModuleDestroy() {
    await this.consumer.disconnect();
  }

  /**
   * Registrar handler para un tipo de evento
   */
  registerHandler(eventType: string, handler: EventHandler): void {
    this.handlers.set(eventType, handler);
    this.logger.log(`Registered handler for event: ${eventType}`);
  }

  private async handleMessage({ topic, partition, message }: EachMessagePayload) {
    if (!message.value) {
      this.logger.warn('Received empty message');
      return;
    }

    try {
      const envelope: EventEnvelope = JSON.parse(message.value.toString());
      this.logger.log(`Processing event: ${envelope.eventType}`);

      const handler = this.handlers.get(envelope.eventType);
      
      if (handler) {
        await handler.handle(envelope);
      } else {
        this.logger.warn(`No handler found for event type: ${envelope.eventType}`);
      }
    } catch (error) {
      this.logger.error(`Error processing message: ${error.message}`, error.stack);
      // En retry + DLQ
      throw error;
    }
  }
}
```

---

## 5. Topic Naming Convention

```typescript
// core/constants/kafka-topics.ts

/**
 * Convenciones de nombres para topics:
 * [domain]-[event]-[version]
 * 
 * Ejemplos:
 * - user.created.v1
 * - order.completed.v1
 * - account.created.v1
 */

export const KAFKA_TOPICS = {
  // User Events
  USER_CREATED: 'user.created.v1',
  USER_UPDATED: 'user.updated.v1',
  USER_DELETED: 'user.deleted.v1',
  USER_ACTIVATED: 'user.activated.v1',
  USER_DEACTIVATED: 'user.deactivated.v1',

  // Account Events
  ACCOUNT_CREATED: 'account.created.v1',
  ACCOUNT_UPDATED: 'account.updated.v1',
  ACCOUNT_DELETED: 'account.deleted.v1',

  // Order Events
  ORDER_CREATED: 'order.created.v1',
  ORDER_COMPLETED: 'order.completed.v1',
  ORDER_CANCELLED: 'order.cancelled.v1',

  // Transaction Events
  TRANSACTION_CREATED: 'transaction.created.v1',
  TRANSACTION_COMPLETED: 'transaction.completed.v1',
  TRANSACTION_FAILED: 'transaction.failed.v1',

  // Notification Events
  NOTIFICATION_SEND: 'notification.send.v1',
  NOTIFICATION_SENT: 'notification.sent.v1',
} as const;

export type KafkaTopic = typeof KAFKA_TOPICS[keyof typeof KAFKA_TOPICS];
```

---

## 6. Uso en Handlers CQRS

```typescript
// application/commands/user/create-user.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { CreateUserCommand } from './create-user.command';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';
import { KafkaProducerService } from '@adapters/secondary/messaging/kafka/kafka-producer.service';
import { KAFKA_TOPICS } from '@core/constants/kafka-topics';

@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  constructor(
    @Inject(UserRepositoryPort)
    private readonly userRepository: UserRepositoryPort,
    private readonly kafkaProducer: KafkaProducerService,
  ) {}

  async execute(command: CreateUserCommand): Promise<User> {
    // 1. Crear usuario
    const user = await this.userRepository.create(command.dto);

    // 2. Publicar evento (asíncrono, no bloquea respuesta)
    await this.kafkaProducer.publish(
      KAFKA_TOPICS.USER_CREATED,
      'UserCreated',
      {
        userId: user.id,
        email: user.email,
        name: user.name,
        tenantId: user.tenantId,
      },
      { key: user.id },
    );

    return user;
  }
}
```

---

## 7. Event Handlers en Otros Servicios

```typescript
// services/notification-service/src/handlers/user-event.handler.ts

import { Injectable, Logger } from '@nestjs/common';
import { KafkaConsumerService } from '@adapters/secondary/messaging/kafka/kafka-consumer.service';
import { EventEnvelope } from '@core/events/event-envelope';
import { EmailService } from '@modules/email/email.service';

interface UserCreatedPayload {
  userId: string;
  email: string;
  name: string;
}

@Injectable()
export class UserEventHandler {
  private readonly logger = new Logger(UserEventHandler.name);

  constructor(
    private readonly kafkaConsumer: KafkaConsumerService,
    private readonly emailService: EmailService,
  ) {
    // Registrar handlers
    this.kafkaConsumer.registerHandler('UserCreated', this);
  }

  async handle(event: EventEnvelope<UserCreatedPayload>): Promise<void> {
    const { email, name, userId } = event.payload;

    this.logger.log(`Processing UserCreated for user: ${userId}`);

    // Enviar email de bienvenida
    await this.emailService.sendWelcomeEmail({
      to: email,
      name: name,
    });

    this.logger.log(`Welcome email sent to: ${email}`);
  }
}
```

---

## Siguiente Paso

Ver **[Outbox Pattern](./outbox-pattern-implementation.md)** para garantía de entrega de eventos.

---

*Documento basado en la implementación de Kafka del boilerplate*