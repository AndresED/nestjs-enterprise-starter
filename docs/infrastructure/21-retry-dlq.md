# Retry y Dead Letter Queue Strategy

> Manejo de errores y reintentos en el boilerplate.

## 1. Flujo de Retry

```
                    ┌─────────────────────┐
                    │   EVENT RECEIVED    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   PROCESS EVENT      │
                    └──────────┬──────────┘
                               │
                    ┌───────────┴───────────┐
                    │                       │
                    ▼                       ▼
              ┌─────────┐             ┌─────────┐
              │ SUCCESS │             │  FAILED │
              └────┬────┘             └────┬────┘
                   │                       │
                   │                 ┌─────┴─────┐
                   │                 │Retry < 3? │
                   │                 └─────┬─────┘
                   │                       │
                   │            ┌──────────┴──────────┐
                   │            │                     │
                   ▼            ▼                     ▼
              ┌─────────┐  ┌─────────┐         ┌─────────┐
              │MARK DONE│  │ RETRY   │         │  DLQ    │
              └─────────┘  │ (delay) │         └─────────┘
                          └─────────┘
```

---

## 2. Configuración de Retry

```typescript
// config/retry.config.ts

export interface RetryConfig {
  maxAttempts: number;
  initialDelay: number; // ms
  maxDelay: number; // ms
  multiplier: number;
}

export const DEFAULT_RETRY_CONFIG: RetryConfig = {
  maxAttempts: 3,
  initialDelay: 1000,
  maxDelay: 30000,
  multiplier: 2,
};

// Retry por tipo de operación
export const OPERATION_RETRY_CONFIG: Record<string, RetryConfig> = {
  // Eventos críticos - más reintentos
  payment: {
    maxAttempts: 5,
    initialDelay: 2000,
    maxDelay: 60000,
    multiplier: 2,
  },
  // Eventos no críticos - menos reintentos
  notification: {
    maxAttempts: 3,
    initialDelay: 500,
    maxDelay: 10000,
    multiplier: 1.5,
  },
  // Eventos de solo lectura - un solo intento
  sync: {
    maxAttempts: 1,
    initialDelay: 0,
    maxDelay: 0,
    multiplier: 1,
  },
};
```

---

## 3. Retry Handler con Exponential Backoff

```typescript
// adapters/secondary/messaging/kafka/kafka-retry.handler.ts

import { Injectable, Logger } from '@nestjs/common';
import { EventEnvelope } from '@core/events/event-envelope';
import { KafkaProducerService } from './kafka-producer.service';
import { DEFAULT_RETRY_CONFIG, OPERATION_RETRY_CONFIG } from '@config/retry.config';

interface RetryMetadata {
  attempt: number;
  maxAttempts: number;
  nextRetryAt: Date;
  lastError?: string;
}

@Injectable()
export class KafkaRetryHandler {
  private readonly logger = new Logger(KafkaRetryHandler.name);

  constructor(private readonly kafkaProducer: KafkaProducerService) {}

  /**
   * Calcular delay para próximo retry (exponential backoff)
   */
  calculateDelay(attempt: number, config = DEFAULT_RETRY_CONFIG): number {
    const delay = Math.min(
      config.initialDelay * Math.pow(config.multiplier, attempt - 1),
      config.maxDelay,
    );
    return delay;
  }

  /**
   * Programar retry con delay
   */
  async scheduleRetry(
    originalEvent: EventEnvelope,
    attempt: number,
    config = DEFAULT_RETRY_CONFIG,
  ): Promise<void> {
    const delay = this.calculateDelay(attempt, config);

    // Agregar metadata de retry al evento
    const retryEvent: EventEnvelope = {
      ...originalEvent,
      metadata: {
        ...originalEvent.metadata,
        retry: {
          attempt,
          maxAttempts: config.maxAttempts,
          scheduledAt: new Date(Date.now() + delay).toISOString(),
        } as RetryMetadata,
      },
    };

    // Publicar a topic de retry
    await this.kafkaProducer.publish(
      'events.retry',
      'EventRetry',
      retryEvent,
      { key: originalEvent.correlationId },
    );

    this.logger.log(
      `Scheduled retry ${attempt}/${config.maxAttempts} for event ${originalEvent.eventId} with delay ${delay}ms`,
    );
  }

  /**
   * Determinar si debe reintentar o enviar a DLQ
   */
  shouldRetry(attempt: number, maxAttempts: number): boolean {
    return attempt < maxAttempts;
  }
}
```

---

## 4. Dead Letter Queue (DLQ)

```typescript
// adapters/secondary/persistence/typeorm/entities/dead-letter-event.orm-entity.ts

import { Entity, Column, PrimaryGeneratedColumn, CreateDateColumn, Index } from 'typeorm';

export enum DLQReason {
  MAX_RETRIES_EXCEEDED = 'max_retries_exceeded',
  INVALID_EVENT = 'invalid_event',
  PROCESSING_ERROR = 'processing_error',
  UNKNOWN_ERROR = 'unknown_error',
}

@Entity('dead_letter_events')
@Index('idx_dlq_created', ['createdAt])
@Index('idx_dlq_event_type', ['eventType])
export class DeadLetterEventOrmEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ unique: true })
  originalEventId: string;

  @Column()
  originalEventType: string;

  @Column({ type: 'jsonb' })
  originalEvent: Record<string, any>;

  @Column({
    type: 'enum',
    enum: DLQReason,
  })
  reason: DLQReason;

  @Column({ type: 'jsonb', nullable: true })
  errorDetails: {
    message: string;
    stack?: string;
    attempt?: number;
  };

  @Column({ default: 0 })
  retryCount: number;

  @CreateDateColumn()
  createdAt: Date;

  @Column({ type: 'timestamp', nullable: true })
  lastProcessedAt: Date;
}
```

```typescript
// adapters/secondary/messaging/kafka/dead-letter-queue.service.ts

import { Injectable, Logger } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { DeadLetterEventOrmEntity, DLQReason } from '../entities/dead-letter-event.orm-entity';
import { EventEnvelope } from '@core/events/event-envelope';

@Injectable()
export class DeadLetterQueueService {
  private readonly logger = new Logger(DeadLetterQueueService.name);

  constructor(
    @InjectRepository(DeadLetterEventOrmEntity)
    private readonly dlqRepository: Repository<DeadLetterEventOrmEntity>,
  ) {}

  /**
   * Enviar evento a DLQ
   */
  async sendToDLQ(
    event: EventEnvelope,
    reason: DLQReason,
    errorDetails?: {
      message: string;
      stack?: string;
      attempt?: number;
    },
  ): Promise<void> {
    const entity = this.dlqRepository.create({
      originalEventId: event.eventId,
      originalEventType: event.eventType,
      originalEvent: event as any,
      reason,
      errorDetails,
    });

    await this.dlqRepository.save(entity);

    this.logger.error(
      `Event ${event.eventId} sent to DLQ. Reason: ${reason}`,
    );
  }

  /**
   * Obtener eventos de DLQ
   */
  async getDLQEvents(limit: number = 100): Promise<DeadLetterEventOrmEntity[]> {
    return this.dlqRepository.find({
      order: { createdAt: 'DESC' },
      take: limit,
    });
  }

  /**
   * Reintentar evento desde DLQ (manualmente)
   */
  async retryFromDLQ(dlqEventId: string): Promise<void> {
    const dlqEvent = await this.dlqRepository.findOne({
      where: { id: dlqEventId },
    });

    if (!dlqEvent) {
      throw new Error('DLQ event not found');
    }

    // Eliminar de DLQ y reprocesar
    await this.dlqRepository.delete(dlqEventId);
    
    // Publicar evento original para reprocesamiento
    // Implementar lógica de reprocesamiento
    this.logger.log(`Event ${dlqEvent.originalEventId} moved from DLQ for retry`);
  }
}
```

---

## 5. Consumer con Retry y DLQ

```typescript
// adapters/secondary/messaging/kafka/robust-consumer.service.ts

import { Injectable, Logger } from '@nestjs/common';
import { KafkaConsumerService } from './kafka-consumer.service';
import { ProcessedEventRepository } from '@adapters/secondary/persistence/typeorm/repositories/processed-event.repository';
import { KafkaRetryHandler } from './kafka-retry.handler';
import { DeadLetterQueueService } from './dead-letter-queue.service';
import { EventEnvelope } from '@core/events/event-envelope';
import { DEFAULT_RETRY_CONFIG } from '@config/retry.config';

@Injectable()
export class RobustConsumerService {
  private readonly logger = new Logger(RobustConsumerService.name);

  constructor(
    private readonly kafkaConsumer: KafkaConsumerService,
    private readonly processedEventRepository: ProcessedEventRepository,
    private readonly retryHandler: KafkaRetryHandler,
    private readonly dlqService: DeadLetterQueueService,
  ) {
    this.registerHandlers();
  }

  private registerHandlers() {
    // Registrar todos los handlers
    this.kafkaConsumer.registerHandler('UserCreated', this);
    this.kafkaConsumer.registerHandler('OrderCompleted', this);
  }

  async handle(event: EventEnvelope): Promise<void> {
    const retryAttempt = event.metadata?.retry?.attempt || 1;

    try {
      // 1. Verificar idempotencia
      const alreadyProcessed = await this.processedEventRepository.isProcessed(event.eventId);
      if (alreadyProcessed) {
        this.logger.warn(`Event ${event.eventId} already processed`);
        return;
      }

      // 2. Procesar evento
      await this.processEvent(event);

      // 3. Marcar como procesado
      await this.processedEventRepository.markAsProcessed(
        event.eventId,
        event.eventType,
        event.payload['id'],
      );

      this.logger.log(`Event ${event.eventId} processed successfully`);
    } catch (error) {
      await this.handleError(event, error, retryAttempt);
    }
  }

  private async handleError(
    event: EventEnvelope,
    error: Error,
    attempt: number,
  ): Promise<void> {
    this.logger.error(
      `Error processing event ${event.eventId} (attempt ${attempt}): ${error.message}`,
    );

    const maxAttempts = DEFAULT_RETRY_CONFIG.maxAttempts;

    if (this.retryHandler.shouldRetry(attempt, maxAttempts)) {
      // Programar retry
      await this.retryHandler.scheduleRetry(event, attempt + 1, DEFAULT_RETRY_CONFIG);
    } else {
      // Enviar a DLQ
      await this.dlqService.sendToDLQ(
        event,
        'MAX_RETRIES_EXCEEDED',
        {
          message: error.message,
          stack: error.stack,
          attempt,
        },
      );
    }
  }

  private async processEvent(event: EventEnvelope): Promise<void> {
    // Implementar lógica de procesamiento según tipo de evento
    switch (event.eventType) {
      case 'UserCreated':
        // processUserCreated(event.payload);
        break;
      case 'OrderCompleted':
        // processOrderCompleted(event.payload);
        break;
      default:
        this.logger.warn(`Unknown event type: ${event.eventType}`);
    }
  }
}
```

---

## 6. Retry Topic Configuration

```typescript
// kafka-topics.config.ts

export const KAFKA_TOPICS = {
  // Topics principales
  USER_CREATED: 'user.created.v1',
  ORDER_COMPLETED: 'order.completed.v1',

  // Topics de retry (menor prioridad)
  'user.created.retry': 'user.created.retry',
  'order.completed.retry': 'order.completed.retry',

  // Topics de DLQ
  'user.created.dlq': 'user.created.dlq',
  'order.completed.dlq': 'order.completed.dlq',
};

// Configuración de retención
export const TOPIC_CONFIG = {
  // Topics principales: retener 7 días
  retention: 7 * 24 * 60 * 60 * 1000,
  
  // Topics de retry: retener 1 día
  retryRetention: 24 * 60 * 60 * 1000,
  
  // Topics de DLQ: retener 30 días
  dlqRetention: 30 * 24 * 60 * 60 * 1000,
};
```

---

## Siguiente Paso

Ver **[Multi-Provider Strategy](./multi-provider.md)** para implementar múltiples proveedores de mensajería.

---

*Documento basado en el manejo de retry y DLQ del boilerplate*