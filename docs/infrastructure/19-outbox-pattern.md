# Outbox Pattern - Implementación

> Patrón para garantizar la entrega de eventos entre servicios.

## 1. Problema que Resuelve

Cuando un servicio realiza una operación en la base de datos y necesita publicar un evento:

```
❌ Problema:
1. Service guarda datos en DB ✅
2. Service publica evento a Kafka ❌ (FALLA)
3. → Inconsistencia: datos guardados pero evento no publicado
```

**Solución: Outbox Pattern**

```
✅ Con Outbox:
1. Service guarda datos en DB + evento en tabla outbox (transacción atómica)
2. Background worker lee outbox y publica a Kafka
3. → Consistencia garantizada
```

---

## 2. Modelo de Datos

```typescript
// adapters/secondary/persistence/typeorm/entities/outbox-event.orm-entity.ts

import { Entity, Column, PrimaryGeneratedColumn, CreateDateColumn, Index } from 'typeorm';

export enum OutboxEventStatus {
  PENDING = 'pending',
  PROCESSING = 'processing',
  PUBLISHED = 'published',
  FAILED = 'failed',
}

@Entity('outbox_events')
@Index('idx_outbox_status', ['status])
@Index('idx_outbox_created', ['createdAt])
export class OutboxEventOrmEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  aggregateType: string; // 'User', 'Order', etc.

  @Column()
  aggregateId: string;

  @Column()
  eventType: string; // 'UserCreated', 'OrderCompleted', etc.

  @Column({ type: 'jsonb' })
  payload: Record<string, any>;

  @Column({ type: 'timestamp' })
  @CreateDateColumn()
  createdAt: Date;

  @Column({ type: 'timestamp', nullable: true })
  processedAt: Date;

  @Column({
    type: 'enum',
    enum: OutboxEventStatus,
    default: OutboxEventStatus.PENDING,
  })
  status: OutboxEventStatus;

  @Column({ nullable: true })
  errorMessage?: string;

  @Column({ default: 0 })
  retryCount: number;
}
```

---

## 3. Outbox Repository

```typescript
// adapters/secondary/persistence/typeorm/repositories/outbox.repository.ts

import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository, LessThan } from 'typeorm';
import { OutboxEventOrmEntity, OutboxEventStatus } from '../entities/outbox-event.orm-entity';
import { EventEnvelope } from '@core/events/event-envelope';

@Injectable()
export class OutboxRepository {
  constructor(
    @InjectRepository(OutboxEventOrmEntity)
    private readonly ormRepository: Repository<OutboxEventOrmEntity>,
  ) {}

  /**
   * Crear nuevo evento en outbox
   */
  async create(envelope: EventEnvelope): Promise<OutboxEventOrmEntity> {
    const entity = this.ormRepository.create({
      aggregateType: this.getAggregateType(envelope.eventType),
      aggregateId: envelope.payload['id'] || envelope.correlationId,
      eventType: envelope.eventType,
      payload: envelope as any,
      status: OutboxEventStatus.PENDING,
    });

    return this.ormRepository.save(entity);
  }

  /**
   * Obtener eventos pendientes para procesar
   */
  async getPendingEvents(limit: number = 100): Promise<OutboxEventOrmEntity[]> {
    return this.ormRepository.find({
      where: {
        status: OutboxEventStatus.PENDING,
      },
      order: {
        createdAt: 'ASC',
      },
      take: limit,
    });
  }

  /**
   * Obtener eventos fallidos para reintentar
   */
  async getFailedEvents(limit: number = 100): Promise<OutboxEventOrmEntity[]> {
    return this.ormRepository.find({
      where: {
        status: OutboxEventStatus.FAILED,
        retryCount: LessThan(5), // Max 5 reintentos
      },
      order: {
        createdAt: 'ASC',
      },
      take: limit,
    });
  }

  /**
   * Marcar como publicado
   */
  async markAsPublished(id: string): Promise<void> {
    await this.ormRepository.update(id, {
      status: OutboxEventStatus.PUBLISHED,
      processedAt: new Date(),
    });
  }

  /**
   * Marcar como fallido
   */
  async markAsFailed(id: string, errorMessage: string): Promise<void> {
    await this.ormRepository.increment({ id }, 'retryCount', 1);
    await this.ormRepository.update(id, {
      status: OutboxEventStatus.FAILED,
      errorMessage,
    });
  }

  /**
   * Obtener tipo de aggregate desde eventType
   */
  private getAggregateType(eventType: string): string {
    // UserCreated -> User
    return eventType.replace(/Created|Updated|Deleted|Completed|Cancelled/, '');
  }
}
```

---

## 4. Outbox Publisher Service

```typescript
// adapters/secondary/messaging/outbox/outbox-publisher.service.ts

import { Injectable, Logger, OnModuleInit } from '@nestjs/common';
import { OutboxRepository } from '@adapters/secondary/persistence/typeorm/repositories/outbox.repository';
import { KafkaProducerService } from '@adapters/secondary/messaging/kafka/kafka-producer.service';
import { OutboxEventOrmEntity, OutboxEventStatus } from '../entities/outbox-event.orm-entity';

@Injectable()
export class OutboxPublisherService implements OnModuleInit {
  private readonly logger = new Logger(OutboxPublisherService.name);
  private isProcessing = false;

  constructor(
    private readonly outboxRepository: OutboxRepository,
    private readonly kafkaProducer: KafkaProducerService,
  ) {}

  async onModuleInit() {
    // Iniciar procesamiento periódicamente (ej: cada segundo)
    this.startProcessing();
  }

  private startProcessing() {
    setInterval(async () => {
      if (!this.isProcessing) {
        await this.processEvents();
      }
    }, 1000);
  }

  /**
   * Procesar eventos pendientes
   */
  async processEvents(): Promise<void> {
    this.isProcessing = true;

    try {
      // 1. Obtener eventos pendientes
      const pendingEvents = await this.outboxRepository.getPendingEvents(100);

      if (pendingEvents.length === 0) {
        return;
      }

      this.logger.log(`Processing ${pendingEvents.length} outbox events`);

      // 2. Procesar cada evento
      for (const event of pendingEvents) {
        await this.processEvent(event);
      }
    } catch (error) {
      this.logger.error(`Error processing outbox events: ${error.message}`, error.stack);
    } finally {
      this.isProcessing = false;
    }
  }

  private async processEvent(event: OutboxEventOrmEntity): Promise<void> {
    try {
      // 1. Marcar como procesando
      event.status = OutboxEventStatus.PROCESSING;
      await this.outboxRepository.ormRepository.save(event);

      // 2. Publicar a Kafka
      const topic = this.getTopicForEventType(event.eventType);
      await this.kafkaProducer.publish(
        topic,
        event.eventType,
        event.payload,
        { key: event.aggregateId },
      );

      // 3. Marcar como publicado
      await this.outboxRepository.markAsPublished(event.id);
      this.logger.log(`Outbox event published: ${event.id}`);

    } catch (error) {
      // 4. Marcar como fallido
      await this.outboxRepository.markAsFailed(event.id, error.message);
      this.logger.error(`Failed to publish outbox event ${event.id}: ${error.message}`);
    }
  }

  private getTopicForEventType(eventType: string): string {
    const topicMap: Record<string, string> = {
      'UserCreated': 'user.created.v1',
      'UserUpdated': 'user.updated.v1',
      'OrderCompleted': 'order.completed.v1',
      // ... otros mappings
    };

    return topicMap[eventType] || `generic.${eventType.toLowerCase()}`;
  }
}
```

---

## 5. Guardar Evento con Transacción

```typescript
// application/commands/user/create-user.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { DataSource } from 'typeorm';
import { CreateUserCommand } from './create-user.command';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';
import { OutboxRepository } from '@adapters/secondary/persistence/typeorm/repositories/outbox.repository';
import { EventEnvelopeFactory } from '@core/events/event-envelope';

@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  constructor(
    @Inject(DataSource)
    private readonly dataSource: DataSource,
    @Inject(UserRepositoryPort)
    private readonly userRepository: UserRepositoryPort,
    private readonly outboxRepository: OutboxRepository,
  ) {}

  async execute(command: CreateUserCommand): Promise<User> {
    // Usar transacción para garantizar atomicidad
    return this.dataSource.transaction(async (manager) => {
      // 1. Crear usuario
      const user = await this.userRepository.create(command.dto);

      // 2. Crear evento en outbox (misma transacción)
      const envelope = EventEnvelopeFactory.create('UserCreated', {
        userId: user.id,
        email: user.email,
        name: user.name,
      });

      await this.outboxRepository.create(envelope);

      return user;
    });
  }
}
```

---

## 6. Module Registration

```typescript
// adapters/secondary/messaging/outbox/outbox.module.ts

import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { OutboxEventOrmEntity } from '../entities/outbox-event.orm-entity';
import { OutboxRepository } from '../repositories/outbox.repository';
import { OutboxPublisherService } from './outbox-publisher.service';

@Module({
  imports: [TypeOrmModule.forFeature([OutboxEventOrmEntity])],
  providers: [OutboxRepository, OutboxPublisherService],
  exports: [OutboxRepository],
})
export class OutboxModule {}
```

---

## Siguiente Paso

Ver **[Idempotency Strategy](./idempotency-strategy.md)** para garantizar procesamiento único de eventos.

---

*Documento basado en el Outbox Pattern del boilerplate*