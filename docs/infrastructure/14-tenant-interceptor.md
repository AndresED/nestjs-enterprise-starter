# Tenant Interceptor

> Agregar tenant_id automáticamente a todas las queries en el boilerplate.

## 1. Concepto

El Tenant Interceptor extrae el tenant del request y lo inyecta en el contexto de la aplicación para que sea usado automáticamente por los repositorios.

---

## 2. Implementación del Interceptor

```typescript
// tenant/tenant.interceptor.ts

import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  Inject,
} from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';
import { TenantResolver, TenantContext } from './tenant.resolver';
import { TENANT_ID, TENANT_CONTEXT } from './tenant-id.token';
import { Reflector } from '@nestjs/core';

@Injectable()
export class TenantInterceptor implements NestInterceptor {
  constructor(
    private readonly tenantResolver: TenantResolver,
    private readonly reflector: Reflector,
  ) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();

    // Ignorar rutas que no requieren tenant
    if (this.shouldSkipTenant(context)) {
      return next.handle();
    }

    try {
      // Resolver el tenant desde el request
      const tenantContext = this.tenantResolver.resolve(request);

      // Agregar al request para acceso rápido
      request.tenantContext = tenantContext;
      request.tenantId = tenantContext.id;

      // Inyectar en el contenedor de dependencias
      // (Esto hace que @Inject(TENANT_ID) funcione en cualquier servicio)

      console.log(`[TenantInterceptor] Tenant: ${tenantContext.slug} (${tenantContext.id})`);

      return next.handle().pipe(
        tap(() => {
          console.log(`[TenantInterceptor] Request completed for tenant: ${tenantContext.slug}`);
        }),
      );
    } catch (error) {
      console.error('[TenantInterceptor] Error resolving tenant:', error.message);
      throw error;
    }
  }

  /**
   * Rutas que no requieren tenant
   */
  private shouldSkipTenant(context: ExecutionContext): boolean {
    const handler = context.getHandler();
    const controller = context.getClass();

    // Metadatos para跳过 tenant
    const skipTenant = this.reflector.getAllAndOverride<boolean>('skipTenant', [
      handler,
      controller,
    ]);

    if (skipTenant) {
      return true;
    }

    // Rutas públicas por defecto
    const request = context.switchToHttp().getRequest();
    const publicPaths = [
      '/health',
      '/auth/login',
      '/auth/register',
      '/public',
    ];

    return publicPaths.some((path) => request.path.startsWith(path));
  }
}
```

---

## 3. Decorador para Saltar Tenant

```typescript
// tenant/decorators/skip-tenant.decorator.ts

import { SetMetadata } from '@nestjs/common';

export const SKIP_TENANT_KEY = 'skipTenant';
export const SkipTenant = () => SetMetadata(SKIP_TENANT_KEY, true);

// Uso:
// @SkipTenant()
// @Get('health')
// healthCheck() {}
```

---

## 4. Registro del Interceptor

```typescript
// main.ts

import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { TenantInterceptor } from './tenant/tenant.interceptor';
import { TenantResolver } from './tenant/tenant.resolver';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Obtener el reflector para pasar al interceptor
  const reflector = app.get('Reflector');

  // Registrar interceptor global
  app.useGlobalInterceptors(
    new TenantInterceptor(new TenantResolver(), reflector),
  );

  await app.listen(3000);
}
bootstrap();
```

---

## 5. Interceptor para TypeORM (Filtro Automático)

```typescript
// adapters/secondary/persistence/typeorm/tenant-query.interceptor.ts

import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';
import { Observable } from 'rxjs';
import { DataSource, EntityManager } from 'typeorm';

/**
 * Interceptor que asegura que todas las queries de TypeORM
 * incluyan el filtro de tenant_id
 */
@Injectable()
export class TenantQueryInterceptor implements NestInterceptor {
  constructor(private readonly dataSource: DataSource) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const tenantId = request.tenantId;

    if (!tenantId) {
      return next.handle();
    }

    // Agregar tenant_id a query parameters para uso en repositorio
    request.queryOptions = {
      ...request.queryOptions,
      tenantId,
    };

    return next.handle();
  }
}
```

---

## 6. Módulo de Tenant

```typescript
// modules/tenant/tenant.module.ts

import { Module, Global } from '@nestjs/common';
import { TenantResolver } from './tenant.resolver';
import { TenantInterceptor } from './tenant.interceptor';
import { TenantService } from './tenant.service';
import { TENANT_ID, TENANT_CONTEXT } from './tenant-id.token';

@Global()
@Module({
  providers: [
    TenantResolver,
    TenantService,
    TenantInterceptor,
    {
      provide: TENANT_ID,
      useValue: '', // Se sobrescribe en request
    },
    {
      provide: TENANT_CONTEXT,
      useValue: {}, // Se sobrescribe en request
    },
  ],
  exports: [
    TenantResolver,
    TenantService,
    TenantInterceptor,
    TENANT_ID,
    TENANT_CONTEXT,
  ],
})
export class TenantModule {}
```

---

## 7. Provider Dinámico para Tenant ID

```typescript
// modules/tenant/tenant.providers.ts

import { Provider, FactoryProvider, Scope, Injectable } from '@nestjs/common';
import { REQUEST } from '@nestjs/core';
import { TenantRequestScopedService } from './tenant-request-scoped.service';

// Provider que inyecta el tenantId desde el request
export const TENANT_ID_PROVIDER: FactoryProvider<string> = {
  provide: TENANT_ID,
  inject: [REQUEST],
  useFactory: (request: any) => request.tenantId || 'default',
};

// Servicio con request scope (se crea por cada request)
@Injectable({ scope: Scope.REQUEST })
export class TenantRequestScopedService {
  constructor(private readonly request: any) {}

  get tenantId(): string {
    return this.request.tenantId;
  }

  get tenantContext(): any {
    return this.request.tenantContext;
  }
}
```

---

## Siguiente Paso

Ver **[Tenant Guard](./tenant-guard.md)** para validar el acceso por tenant.

---

*Documento basado en el diseño multitenant del boilerplate*