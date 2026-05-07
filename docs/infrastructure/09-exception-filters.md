# Manejo de Errores y Exception Filters

> Implementación de manejo de excepciones en el boilerplate NestJS.

## 1. Estructura de Errores

```
src/
├── shared/
│   └── filters/
│       ├── http-exception.filter.ts
│       ├── all-exceptions.filter.ts
│       ├── validation-exception.filter.ts
│       └── error-response.dto.ts
│
├── shared/
│   └── exceptions/
│       ├── base.exception.ts
│       ├── business.exception.ts
│       ├── not-found.exception.ts
│       ├── unauthorized.exception.ts
│       └── validation.exception.ts
```

---

## 2. Formato de Respuesta de Error

```typescript
// adapters/primary/http/dto/response/error-response.dto.ts

export class ErrorResponseDto {
  statusCode: number;
  error: string;
  message: string | string[];
  timestamp: string;
  path: string;
  traceId?: string;

  static fromException(
    statusCode: number,
    error: string,
    message: string | string[],
    path: string,
    traceId?: string,
  ): ErrorResponseDto {
    return {
      statusCode,
      error,
      message,
      timestamp: new Date().toISOString(),
      path,
      traceId,
    };
  }
}

export class ValidationErrorResponseDto extends ErrorResponseDto {
  errors: ValidationError[];

  static fromValidationErrors(
    errors: ValidationError[],
    path: string,
    traceId?: string,
  ): ValidationErrorResponseDto {
    return {
      statusCode: 400,
      error: 'Bad Request',
      message: 'Validation failed',
      timestamp: new Date().toISOString(),
      path,
      traceId,
      errors,
    };
  }
}

export interface ValidationError {
  field: string;
  message: string;
  value?: any;
}
```

---

## 3. Excepciones Personalizadas

```typescript
// shared/exceptions/base.exception.ts

export abstract class BaseException extends Error {
  abstract readonly statusCode: number;
  abstract readonly error: string;

  constructor(
    readonly message: string,
    readonly details?: any,
  ) {
    super(message);
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }

  toJSON() {
    return {
      statusCode: this.statusCode,
      error: this.error,
      message: this.message,
      details: this.details,
    };
  }
}

// shared/exceptions/not-found.exception.ts

export class NotFoundException extends BaseException {
  readonly statusCode = 404;
  readonly error = 'Not Found';

  constructor(resource: string, identifier?: string) {
    super(
      identifier
        ? `${resource} with id '${identifier}' not found`
        : `${resource} not found`,
    );
  }
}

// shared/exceptions/business.exception.ts

export class BusinessException extends BaseException {
  readonly statusCode: number;
  readonly error = 'Business Rule Violation';

  constructor(message: string, statusCode: number = 400, details?: any) {
    super(message, details);
    this.statusCode = statusCode;
  }
}

// shared/exceptions/unauthorized.exception.ts

export class UnauthorizedException extends BaseException {
  readonly statusCode = 401;
  readonly error = 'Unauthorized';

  constructor(message: string = 'Authentication required') {
    super(message);
  }
}

// shared/exceptions/forbidden.exception.ts

export class ForbiddenException extends BaseException {
  readonly statusCode = 403;
  readonly error = 'Forbidden';

  constructor(message: string = 'Access denied') {
    super(message);
  }
}

// shared/exceptions/conflict.exception.ts

export class ConflictException extends BaseException {
  readonly statusCode = 409;
  readonly error = 'Conflict';

  constructor(message: string) {
    super(message);
  }
}
```

---

## 4. Exception Filters

```typescript
// shared/filters/http-exception.filter.ts

import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpException,
  HttpStatus,
} from '@nestjs/common';
import { Request, Response } from 'express';
import { ErrorResponseDto } from '@adapters/primary/http/dto/response/error-response.dto';

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();
    const status = exception.getStatus();
    const exceptionResponse = exception.getResponse();

    const errorResponse = ErrorResponseDto.fromException(
      status,
      typeof exceptionResponse === 'object' && 'error' in exceptionResponse
        ? exceptionResponse.error
        : HttpStatus[status],
      typeof exceptionResponse === 'object' && 'message' in exceptionResponse
        ? exceptionResponse.message
        : exception.getMessage(),
      request.url,
    );

    response.status(status).json(errorResponse);
  }
}
```

```typescript
// shared/filters/all-exceptions.filter.ts

import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpStatus,
  Logger,
} from '@nestjs/common';
import { Request, Response } from 'express';
import { ErrorResponseDto } from '@adapters/primary/http/dto/response/error-response.dto';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    let status = HttpStatus.INTERNAL_SERVER_ERROR;
    let error = 'Internal Server Error';
    let message = 'An unexpected error occurred';

    if (exception instanceof Error) {
      message = exception.message;

      // Manejar errores personalizados
      if ('statusCode' in exception && 'error' in exception) {
        status = (exception as any).statusCode;
        error = (exception as any).error;
      }

      // Logging
      this.logger.error(
        `${exception.name}: ${exception.message}`,
        exception.stack,
      );
    }

    const errorResponse = ErrorResponseDto.fromException(
      status,
      error,
      message,
      request.url,
    );

    response.status(status).json(errorResponse);
  }
}
```

```typescript
// shared/filters/validation-exception.filter.ts

import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  BadRequestException,
} from '@nestjs/common';
import { Request, Response } from 'express';
import { ValidationErrorResponseDto } from '@adapters/primary/http/dto/response/error-response.dto';

interface ValidationError {
  field: string;
  message: string;
  value?: any;
}

@Catch(BadRequestException)
export class ValidationExceptionFilter implements ExceptionFilter {
  catch(exception: BadRequestException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    const exceptionResponse = exception.getResponse();

    // Transformar errores de class-validator
    let errors: ValidationError[] = [];

    if (typeof exceptionResponse === 'object' && 'message' in exceptionResponse) {
      const messages = Array.isArray(exceptionResponse.message)
        ? exceptionResponse.message
        : [exceptionResponse.message];

      errors = messages.map((msg: string) => ({
        field: this.extractField(msg),
        message: msg,
      }));
    }

    const errorResponse = ValidationErrorResponseDto.fromValidationErrors(
      errors,
      request.url,
    );

    response.status(400).json(errorResponse);
  }

  private extractField(message: string): string {
    // Extraer nombre del campo del mensaje de error
    // Ej: "email must be a valid email" -> "email"
    const match = message.match(/^(\w+)\s+/);
    return match ? match[1] : 'unknown';
  }
}
```

---

## 5. Registro Global de Filters

```typescript
// main.ts

import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import { AppModule } from './app.module';
import { AllExceptionsFilter } from './shared/filters/all-exceptions.filter';
import { HttpExceptionFilter } from './shared/filters/http-exception.filter';
import { ValidationExceptionFilter } from './shared/filters/validation-exception.filter';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Pipes globales
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
      transformOptions: {
        enableImplicitConversion: true,
      },
    }),
  );

  // Filters globales
  app.useGlobalFilters(
    new AllExceptionsFilter(),
    new HttpExceptionFilter(),
    new ValidationExceptionFilter(),
  );

  await app.listen(3000);
}
bootstrap();
```

---

## 6. Uso en Handlers

```typescript
// application/commands/user/create-user.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { CreateUserCommand } from './create-user.command';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';
import { NotFoundException } from '@shared/exceptions/not-found.exception';
import { ConflictException } from '@shared/exceptions/conflict.exception';

@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  constructor(
    @Inject(UserRepositoryPort)
    private readonly userRepository: UserRepositoryPort,
  ) {}

  async execute(command: CreateUserCommand): Promise<User> {
    // Verificar si existe
    const exists = await this.userRepository.existsByEmail(command.dto.email);
    if (exists) {
      throw new ConflictException('User with this email already exists');
    }

    // Crear usuario
    const user = await this.userRepository.create(command.dto);

    return user;
  }
}

// application/queries/user/get-user-by-id.handler.ts

import { QueryHandler, IQueryHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { GetUserByIdQuery } from './get-user-by-id.query';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';
import { NotFoundException } from '@shared/exceptions/not-found.exception';

@QueryHandler(GetUserByIdQuery)
export class GetUserByIdQueryHandler implements IQueryHandler<GetUserByIdQuery> {
  constructor(
    @Inject(UserRepositoryPort)
    private readonly userRepository: UserRepositoryPort,
  ) {}

  async execute(query: GetUserByIdQuery): Promise<User | null> {
    const user = await this.userRepository.findById(query.id);

    if (!user) {
      throw new NotFoundException('User', query.id);
    }

    return user;
  }
}
```

---

## 7. Logging Estructurado

```typescript
// shared/utils/logger.ts

import { Logger } from '@nestjs/common';

export class AppLogger extends Logger {
  logRequest(method: string, path: string, statusCode: number, duration: number) {
    this.log(`${method} ${path} ${statusCode} - ${duration}ms`);
  }

  logError(error: Error, context?: string) {
    this.error(error.message, error.stack, context);
  }

  logBusinessEvent(event: string, data: any) {
    this.log(`[BUSINESS] ${event}`, JSON.stringify(data));
  }
}
```

---

## Siguiente Paso

Ver **[JWT Auth](./jwt-auth.md)** para implementación de autenticación.

---

*Documento basado en el manejo de errores del boilerplate*