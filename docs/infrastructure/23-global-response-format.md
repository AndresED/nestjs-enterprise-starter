# Formato de Respuesta HTTP Global

> Contrato unificado para respuestas de API en el boilerplate.

---

## 1. Concepto

El API expone un **contrato de envelope** común para todas las respuestas (éxito y error). Esto garantiza que frontends y clientes siempre tengan la misma forma de parsear respuestas.

---

## 2. Interfaz ApiResponse

```typescript
// shared/types/api-response.interface.ts

export interface ApiResponse<T> {
  success: boolean;
  data: T;
  meta?: Record<string, any>;
  message?: string | string[];
  error?: string;
  statusCode: number;
  timestamp: string;
}
```

---

## 3. Registro en main.ts

```typescript
// main.ts

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Registro de interceptors y filtros globales
  app.useGlobalInterceptors(
    new TransformInterceptor(),
    new LoggingInterceptor(),
  );
  
  app.useGlobalFilters(new AllExceptionsFilter());

  await app.listen(3000);
}
```

---

## 4. Respuestas Exitosas - TransformInterceptor

### Comportamiento

1. Toma el valor devuelto por el controlador/handler
2. Si `data` es un objeto con **`items`** (array) → normaliza paginación
3. En cualquier otro caso, `data` es el payload tal cual

### Respuesta al cliente

```json
{
  "success": true,
  "statusCode": 200,
  "data": { ... },
  "timestamp": "2026-01-01T12:00:00.000Z"
}
```

### Implementación

```typescript
// shared/interceptors/transform.interceptor.ts

@Injectable()
export class TransformInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      map((data) => {
        const response = context.switchToHttp().getResponse();
        const statusCode = response.statusCode;

        // Normalizar listados paginados
        if (data && typeof data === 'object' && Array.isArray(data.items)) {
          return {
            success: true,
            statusCode,
            data: {
              items: data.items,
              pagination: data.pagination || null,
            },
            timestamp: new Date().toISOString(),
          };
        }

        // Respuesta simple
        return {
          success: true,
          statusCode,
          data,
          timestamp: new Date().toISOString(),
        };
      }),
    );
  }
}
```

---

## 5. Errores - AllExceptionsFilter

### Respuesta al cliente

```json
{
  "success": false,
  "statusCode": 400,
  "data": null,
  "message": "Texto de error o [\"array\", \"de\", \"errores\"]",
  "error": "Bad Request",
  "timestamp": "2026-01-01T12:00:00.000Z"
}
```

### Tipos de errores manejados

| Origen | Comportamiento |
|--------|----------------|
| **HttpException** | Status del exception; message desde getResponse() |
| **TypeORM Error** | Mapeo códigos PostgreSQL (23505→409, 23503→400) |
| **Error genérico** | Mensajes genéricos en producción |

### Implementación

```typescript
// shared/filters/all-exceptions.filter.ts

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();
    const request = ctx.getRequest();

    let statusCode = HttpStatus.INTERNAL_SERVER_ERROR;
    let message = 'Internal server error';
    let error = 'Internal Server Error';

    if (exception instanceof HttpException) {
      statusCode = exception.getStatus();
      const exceptionResponse = exception.getResponse();
      
      message = typeof exceptionResponse === 'object' 
        ? (exceptionResponse as any).message || exception.message 
        : exception.message;
      
      error = typeof exceptionResponse === 'object' 
        ? (exceptionResponse as any).error || HttpStatus[statusCode] 
        : HttpStatus[statusCode];
    }

    // Logging
    if (statusCode >= 500) {
      this.logger.error(`${exception}`, (exception as Error).stack);
    } else {
      this.logger.warn(`${message}`);
    }

    const responseBody = {
      success: false,
      statusCode,
      data: null,
      message,
      error,
      timestamp: new Date().toISOString(),
    };

    response.status(statusCode).json(responseBody);
  }
}
```

---

## 6. Logging - LoggingInterceptor

```typescript
// shared/interceptors/logging.interceptor.ts

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger(LoggingInterceptor.name);

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const { method, url } = request;
    const now = Date.now();

    return next.handle().pipe(
      tap(() => {
        const duration = Date.now() - now;
        this.logger.debug(`${method} ${url} - ${duration}ms`);
      }),
      catchError((error) => {
        this.logger.error(`${method} ${url}`, error.stack);
        throw error;
      }),
    );
  }
}
```

---

## 7. Checklist de Implementación

1. ✅ Definir `ApiResponse<T>` interfaz en `shared/types/`
2. ✅ Registrar `TransformInterceptor` y `AllExceptionsFilter` en `main.ts`
3. ✅ Implementar `LoggingInterceptor` (recomendado)
4. ✅ No alterar respuestas en middleware personalizado
5. ✅ Documentar en Swagger los esquemas de respuesta

---

## Siguiente Paso

Ver **[Listings y Paginación](./24-listings-pagination.md)** para el patrón de listados.

---

*Documento basado en el boilerplate NestJS*