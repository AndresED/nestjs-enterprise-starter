# BullMQ - Configuración de Colas

> Implementación de colas asíncronas con BullMQ y Redis en el boilerplate.

## 1. Instalación

```bash
npm install bullmq
npm install @nestjs/bullmq bull
```

---

## 2. Configuración del Módulo

```typescript
// adapters/secondary/queue/bullmq/bullmq.module.ts

import { Module } from '@nestjs/common';
import { BullModule } from '@nestjs/bullmq';
import { ConfigService } from '@nestjs/config';

@Module({
  imports: [
    BullModule.forRootAsync({
      useFactory: (configService: ConfigService) => ({
        connection: {
          host: configService.get<string>('REDIS_HOST') || 'localhost',
          port: parseInt(configService.get<string>('REDIS_PORT') || '6379'),
          password: configService.get<string>('REDIS_PASSWORD'),
          db: parseInt(configService.get<string>('REDIS_DB') || '0'),
        },
      }),
      inject: [ConfigService],
    }),
  ],
  exports: [BullModule],
})
export class BullMQModule {}
```

---

## 3. Definición de Colas

```typescript
// adapters/secondary/queue/bullmq/queues/email.queue.ts

import { Injectable } from '@nestjs/common';
import { OnModuleInit } from '@nestjs/common';
import { Queue, QueueEvents, QueueOptions } from 'bullmq';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class EmailQueueService implements OnModuleInit {
  private queue: Queue;
  private queueEvents: QueueEvents;

  constructor(private configService: ConfigService) {}

  onModuleInit() {
    const queueOptions: QueueOptions = {
      connection: {
        host: this.configService.get<string>('REDIS_HOST') || 'localhost',
        port: parseInt(this.configService.get<string>('REDIS_PORT') || '6379'),
      },
      defaultJobOptions: {
        attempts: 3,
        backoff: {
          type: 'exponential',
          delay: 1000,
        },
        removeOnComplete: {
          count: 100,
          age: 3600,
        },
        removeOnFail: {
          count: 500,
          age: 86400,
        },
      },
    };

    this.queue = new Queue('email', queueOptions);
    this.queueEvents = new QueueEvents('email', queueOptions.connection);

    // Listeners de eventos
    this.setupListeners();
  }

  private setupListeners() {
    this.queueEvents.on('completed', ({ jobId }) => {
      console.log(`Job ${jobId} completed`);
    });

    this.queueEvents.on('failed', ({ jobId, failedReason }) => {
      console.error(`Job ${jobId} failed: ${failedReason}`);
    });
  }

  async addWelcomeEmail(data: { userId: string; email: string; name: string }) {
    return this.queue.add('welcome-email', data, {
      priority: 2,
      delay: 1000,
    });
  }

  async addPasswordResetEmail(data: { userId: string; email: string; token: string }) {
    return this.queue.add('password-reset-email', data, {
      priority: 1,
      delay: 5000,
    });
  }

  async addBulkEmails(jobs: Array<{ name: string; data: any }>) {
    return this.queue.addBulk(jobs);
  }

  async getJobCounts() {
    return this.queue.getJobCounts('waiting', 'active', 'completed', 'failed');
  }
}
```

---

## 4. Procesadores (Workers)

```typescript
// adapters/secondary/queue/bullmq/processors/email.processor.ts

import { Processor, WorkerHost, Process } from '@nestjs/bullmq';
import { Job } from 'bullmq';
import { Logger } from '@nestjs/common';

interface WelcomeEmailJob {
  userId: string;
  email: string;
  name: string;
}

interface PasswordResetJob {
  userId: string;
  email: string;
  token: string;
}

@Processor('email', {
  concurrency: 5,
})
export class EmailProcessor extends WorkerHost {
  private readonly logger = new Logger(EmailProcessor.name);

  async process(job: Job<WelcomeEmailJob | PasswordResetJob>): Promise<any> {
    switch (job.name) {
      case 'welcome-email':
        return this.handleWelcomeEmail(job);
      case 'password-reset-email':
        return this.handlePasswordResetEmail(job);
      default:
        this.logger.warn(`Unknown job name: ${job.name}`);
    }
  }

  private async handleWelcomeEmail(job: Job<WelcomeEmailJob>) {
    const { userId, email, name } = job.data;

    this.logger.log(`Sending welcome email to ${email}`);

    // Aquí iría la integración con el servicio de email
    // await this.emailService.sendWelcome({ to: email, name });

    this.logger.log(`Welcome email sent to ${email} (User: ${userId})`);

    return { success: true, email };
  }

  private async handlePasswordResetEmail(job: Job<PasswordResetJob>) {
    const { userId, email, token } = job.data;

    this.logger.log(`Sending password reset email to ${email}`);

    // Aquí iría la integración con el servicio de email
    // await this.emailService.sendPasswordReset({ to: email, token });

    this.logger.log(`Password reset email sent to ${email} (User: ${userId})`);

    return { success: true, email };
  }
}
```

---

## 5. Puerto de Cola (Interfaz)

```typescript
// core/ports/output/queue/queue.port.ts

export interface QueueJob<T = any> {
  name: string;
  data: T;
  options?: {
    priority?: number;
    delay?: number;
    attempts?: number;
    backoff?: {
      type: 'exponential' | 'fixed';
      delay: number;
    };
    removeOnComplete?: boolean | { count: number; age: number };
    removeOnFail?: boolean | { count: number; age: number };
    repeat?: { every: number; tz?: string };
    cron?: string;
  };
}

export interface IQueueService {
  add<T>(queueName: string, job: QueueJob<T>): Promise<string>;
  addBulk<T>(queueName: string, jobs: QueueJob<T>[]): Promise<string[]>;
  addDelayed<T>(queueName: string, job: QueueJob<T>, delay: number): Promise<string>;
  addCron<T>(queueName: string, job: QueueJob<T>, cron: string): Promise<string>;
  getJobCounts(queueName: string): Promise<any>;
}

export interface JobHandler<T = any> {
  (job: Job<T>): Promise<any>;
}
```

---

## 6. Cola de Trabajos Programados (Scheduled Jobs)

```typescript
// adapters/secondary/queue/bullmq/queues/scheduled.queue.ts

import { Injectable, Logger } from '@nestjs/common';
import { Queue, Worker } from 'bullmq';
import { ConfigService } from '@nestjs/config';

interface CleanupJob {
  daysOld: number;
}

@Injectable()
export class ScheduledQueueService {
  private readonly logger = new Logger(ScheduledQueueService.name);
  private cleanupQueue: Queue;

  constructor(private configService: ConfigService) {
    this.cleanupQueue = new Queue('scheduled', {
      connection: {
        host: this.configService.get<string>('REDIS_HOST') || 'localhost',
        port: parseInt(this.configService.get<string>('REDIS_PORT') || '6379'),
      },
    });
  }

  async scheduleCleanup(daysOld: number = 30) {
    return this.cleanupQueue.add(
      'cleanup-old-records',
      { daysOld },
      {
        repeat: {
          every: 24 * 60 * 60 * 1000, // Daily
        },
      },
    );
  }

  async scheduleReportGeneration(reportType: string) {
    return this.cleanupQueue.add(
      'generate-report',
      { reportType },
      {
        repeat: {
          every: 60 * 60 * 1000, // Hourly
        },
      },
    );
  }

  async cancelScheduledJobs() {
    const jobs = await this.cleanupQueue.getRepeatableJobs();
    for (const job of jobs) {
      await job.remove();
    }
  }
}
```

---

## 7. Retry y Dead Letter

```typescript
// retry-policy.ts

export const retryPolicy = {
  attempts: 3,
  backoff: {
    type: 'exponential' as const,
    delay: 1000,
  },
};

export const deadLetterOptions = {
  removeOnComplete: {
    count: 0, // Keep in DLQ
    age: 30 * 24 * 3600, // 30 days
  },
  removeOnFail: {
    count: 0, // Keep in DLQ
    age: 30 * 24 * 3600,
  },
};

// Ejemplo de uso
async addJobWithRetry() {
  return queue.add('process-data', data, {
    ...retryPolicy,
    ...deadLetterOptions,
  });
}
```

---

## 8. Registro en Módulo

```typescript
// modules/queue/queue.module.ts

import { Module } from '@nestjs/common';
import { BullModule } from '@nestjs/bullmq';
import { EmailQueueService } from '@adapters/secondary/queue/bullmq/queues/email.queue';
import { EmailProcessor } from '@adapters/secondary/queue/bullmq/processors/email.processor';
import { ScheduledQueueService } from '@adapters/secondary/queue/bullmq/queues/scheduled.queue';

@Module({
  imports: [
    BullModule.registerQueue(
      { name: 'email' },
      { name: 'scheduled' },
      { name: 'pdf' },
    ),
  ],
  providers: [
    EmailQueueService,
    EmailProcessor,
    ScheduledQueueService,
  ],
  exports: [
    EmailQueueService,
    ScheduledQueueService,
  ],
})
export class QueueModule {}
```

---

## 9. Uso en Handler

```typescript
// application/commands/user/create-user.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { CreateUserCommand } from './create-user.command';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';
import { EmailQueueService } from '@adapters/secondary/queue/bullmq/queues/email.queue';

@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  constructor(
    @Inject(UserRepositoryPort)
    private readonly userRepository: UserRepositoryPort,
    private readonly emailQueue: EmailQueueService,
  ) {}

  async execute(command: CreateUserCommand): Promise<User> {
    // 1. Crear usuario
    const user = await this.userRepository.create(command.dto);

    // 2. Encolar email asíncrono (NO bloquea respuesta)
    await this.emailQueue.addWelcomeEmail({
      userId: user.id,
      email: user.email,
      name: user.name,
    });

    return user;
  }
}
```

---

## 10. Patrones de Colas

| Patrón | Caso de Uso | Ejemplo |
|--------|-------------|---------|
| **Fire and Forget** | Enviar y olvidar | Email de Bienvenida |
| **Delayed** | Ejecutar después de delay | Recordatorio de pago |
| **Scheduled** | Ejecutar en horario específico | Reportes diarios |
| **Cron** | Ejecutar periódicamente | Limpieza de datos |
| **Bulk** | Procesar muchos items | Notificaciones masivas |
| **Priority** | Alta prioridad primero | Notificaciones críticas |
| **Retry** | Reintentar en caso de fallo | Sincronización de datos |
| **DLQ** | Mantener jobs fallidos | Inspección manual |

---

## Siguiente: Escenario 2

Esto completa el **Escenario 1: REST Monolito Modular**. 

**¿Estás Conforme con este primer escenario?**

Si todo está bien, podemos proceder al **Escenario 2: Multitenant** donde cubriremos:
- Tenant Resolver
- Tenant Filter/Interceptor
- Separación módulos master vs tenant
- Schema por tenant vs tabla con tenant_id

¿Procedemos con el Escenario 2?

---

*Documento basado en la implementación de BullMQ del boilerplate*