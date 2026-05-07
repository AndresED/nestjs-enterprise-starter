# Estrategia de Idempotencia

> Garantizar que los eventos se procesen una sola vez.

## 1. Concepto de Idempotencia

La idempotencia significa que procesar el mismo evento múltiples veces produce el mismo resultado que procesarlo una sola vez.

```
SIN IDEMPOTENCIA:
┌─────────────────────────────────────────────────┐
│  Evento recibido 3 veces                         │
│  → Crear usuario 3 veces (duplicados) ❌        │
└─────────────────────────────────────────────────┘

CON IDEMPOTENCIA:
┌─────────────────────────────────────────────────┐
│  Evento recibido 3 veces                        │
│  → Crear usuario 1 vez → siguientes se ignoran ✅│
└─────────────────────────────────────────────────┘
```

---

## 2. Estrategias de Idempotencia

### Estrategia A: Processed Events Table

```typescript
// adapters/secondary/persistence/typeorm/entities/processed-event.orm-entity.ts

import { Entity, Column, PrimaryGeneratedColumn, Index, CreateDateColumn } from 'typeorm';

@Entity('processed_events')
@Index('idx_event_unique', ['eventId'], { unique: true })
export class ProcessedEventOrmEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ unique: true })
  eventId: string; // ID único del evento

  @Column()
  eventType: string;

  @Column()
  aggregateId: string;

  @Column({ type: 'jsonb', nullable: true })
  result: Record<string, any>;

  @CreateDateColumn()
  processedAt: Date;
}
```

```typescript
// adapters/secondary/persistence/typeorm/repositories/processed-event.repository.ts

import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { ProcessedEventOrmEntity } from '../entities/processed-event.orm-entity';

@Injectable()
export class ProcessedEventRepository {
  constructor(
    @InjectRepository(ProcessedEventOrmEntity)
    private readonly ormRepository: Repository<ProcessedEventOrmEntity>,
  ) {}

  /**
   * Verificar si un evento ya fue procesado
   */
  async isProcessed(eventId: string): Promise<boolean> {
    const count = await this.ormRepository.count({
      where: { eventId },
    });
    return count > 0;
  }

  /**
   * Marcar evento como procesado
   */
  async markAsProcessed(
    eventId: string,
    eventType: string,
    aggregateId: string,
    result?: Record<string, any>,
  ): Promise<void> {
    const entity = this.ormRepository.create({
      eventId,
      eventType,
      aggregateId,
      result,
    });
    await this.ormRepository.save(entity);
  }

  /**
   * Obtener resultado de evento procesado
   */
  async getResult(eventId: string): Promise<Record<string, any> | null> {
    const entity = await this.ormRepository.findOne({
      where: { eventId },
    });
    return entity?.result || null;
  }
}
```

---

## 3. Consumer con Idempotencia

```typescript
// adapters/secondary/messaging/kafka/idempotent-consumer.service.ts

import { Injectable, Logger } from '@nestjs/common';
import { KafkaConsumerService } from './kafka-consumer.service';
import { ProcessedEventRepository } from '@adapters/secondary/persistence/typeorm/repositories/processed-event.repository';
import { EventEnvelope } from '@core/events/event-envelope';

@Injectable()
export class IdempotentConsumerService {
  private readonly logger = new Logger(IdempotentConsumerService.name);

  constructor(
    private readonly kafkaConsumer: KafkaConsumerService,
    private readonly processedEventRepository: ProcessedEventRepository,
  ) {
    // Registrar handler idempotente
    this.kafkaConsumer.registerHandler('UserCreated', this);
  }

  async handle(envelope: EventEnvelope): Promise<void> {
    const { eventId, eventType, payload } = envelope;

    this.logger.log(`Processing event: ${eventId} (type: ${eventType})`);

    // 1. Verificar si ya fue procesado
    const alreadyProcessed = await this.processedEventRepository.isProcessed(eventId);
    
    if (alreadyProcessed) {
      this.logger.warn(`Event ${eventId} already processed, skipping`);
      return;
    }

    try {
      // 2. Procesar el evento (lógica de negocio)
      const result = await this.processUserCreated(payload);

      // 3. Marcar como procesado
      await this.processedEventRepository.markAsProcessed(
        eventId,
        eventType,
        payload.userId,
        result,
      );

      this.logger.log(`Event ${eventId} processed successfully`);
    } catch (error) {
      this.logger.error(`Error processing event ${eventId}: ${error.message}`);
      throw error; // Reintentar según retry policy
    }
  }

  private async processUserCreated(payload: any): Promise<any> {
    // Lógica de negocio - crear usuario, enviar email, etc.
    return { userId: payload.userId, status: 'created' };
  }
}
```

---

## 4. Idempotency Key en Consumers

```typescript
// Para BullMQ Jobs - idempotencia por clave

import { Processor, Process } from '@nestjs/bullmq';
import { Job } from 'bullmq';

interface CreateUserJob {
  idempotencyKey: string; // Clave única del job
  userData: {
    email: string;
    name: string;
  };
}

@Processor('create-user-queue')
export class CreateUserProcessor {
  constructor(private readonly userService: UserService) {}

  @Process({
    concurrency: 5,
  })
  async process(job: Job<CreateUserJob>) {
    const { idempotencyKey, userData } = job.data;

    // 1. Verificar idempotencia
    const alreadyProcessed = await this.userService.isJobProcessed(idempotencyKey);
    if (alreadyProcessed) {
      return { skipped: true, reason: 'Already processed' };
    }

    // 2. Procesar
    const user = await this.userService.create(userData);

    // 3. Marcar como procesado
    await this.userService.markJobAsProcessed(idempotencyKey, user.id);

    return user;
  }
}
```

---

## 5. Estrategias por Tipo de Operacion

| Operación | Estrategia de Idempotencia |
|-----------|---------------------------|
| **Create (sin ID)** | Processed Events Table por eventId |
| **Update (idempotente)** | processed events + upsert logic |
| **Delete** | Processed events table - verificar no existe |
| **Acciones únicas** | Idempotency key en payload |

### Ejemplo: Create con IDempotencia

```typescript
// consumer con verificación de existencia

async handleUserCreated(envelope: EventEnvelope): Promise<void> {
  const { eventId, payload } = envelope;

  // Verificar si ya existe el usuario (por ID externo)
  const exists = await this.userRepository.findByExternalId(payload.userId);
  if (exists) {
    // Ya existe - verificar si el evento ya fue procesado
    const processed = await this.processedEventRepository.isProcessed(eventId);
    if (processed) return; // Evento ya procesado, skip
    
    // Usuario existe pero evento no procesado - puede ser reintento
    // Actualizar datos si es necesario
    await this.userRepository.update(payload);
    await this.processedEventRepository.markAsProcessed(eventId, ...);
    return;
  }

  // Crear usuario
  await this.userRepository.create(payload);
  await this.processedEventRepository.markAsProcessed(eventId, ...);
}
```

---

## 6. TTL para Processed Events

```typescript
// Limpiar eventos procesados después de un tiempo

// Migration para agregar TTL
export class AddProcessedEventsTTL1700000000000 {
  async up(queryRunner: QueryRunner): Promise<void> {
    // PostgreSQL: Los eventos se limpian automáticamente después de 30 días
    // Usar partition o trigger para cleanup
  }
}

// Cleanup service
@Injectable()
export class ProcessedEventsCleanupService {
  async cleanup(daysOld: number = 30): Promise<number> {
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - daysOld);

    const result = await this.processedEventRepository.delete({
      processedAt: LessThan(cutoffDate),
    });

    return result.affected || 0;
  }
}
```

---

## Siguiente Paso

Ver **[Retry and DLQ Strategy](./retry-dlq-strategy.md)** para manejo de errores.

---

*Documento basado en las estrategias de idempotencia del boilerplate*