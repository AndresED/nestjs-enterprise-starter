# Tenant Resolver

> Extraer el tenant del request HTTP en el boilerplate.

## 1. Concepto

El Tenant Resolver es responsable de identificar qué tenant está haciendo la request. Puede obtener el tenant de varias fuentes:

- **Header HTTP** (X-Tenant-ID o X-Tenant-Slug)
- **Subdomain** (company.app.com)
- **Token JWT** (claim tenant)
- **Query Param** (?tenant=company)

---

## 2. Implementación

```typescript
// tenant/tenant.resolver.ts

import { Injectable, BadRequestException } from '@nestjs/common';
import { Request } from 'express';

export interface TenantContext {
  id: string;
  slug: string;
  name: string;
  settings: {
    timezone: string;
    currency: string;
  };
}

@Injectable()
export class TenantResolver {
  /**
   * Resolver el tenant desde el request
   * Prioridad: JWT > Header > Subdomain > Query
   */
  resolve(request: Request): TenantContext {
    // 1. Intentar desde JWT (si está autenticado)
    const tenantFromJwt = this.resolveFromJwt(request);
    if (tenantFromJwt) {
      return tenantFromJwt;
    }

    // 2. Intentar desde Header
    const tenantFromHeader = this.resolveFromHeader(request);
    if (tenantFromHeader) {
      return tenantFromHeader;
    }

    // 3. Intentar desde Subdomain
    const tenantFromSubdomain = this.resolveFromSubdomain(request);
    if (tenantFromSubdomain) {
      return tenantFromSubdomain;
    }

    // 4. Intentar desde Query Param
    const tenantFromQuery = this.resolveFromQuery(request);
    if (tenantFromQuery) {
      return tenantFromQuery;
    }

    // No se encontró tenant - lanzar error o usar default
    throw new BadRequestException('Tenant not specified');
  }

  /**
   * Extraer tenant desde JWT token
   */
  private resolveFromJwt(request: Request): TenantContext | null {
    const user = (request as any).user;
    if (user?.tenant) {
      return {
        id: user.tenant.id,
        slug: user.tenant.slug,
        name: user.tenant.name,
        settings: user.tenant.settings,
      };
    }
    return null;
  }

  /**
   * Extraer tenant desde Header
   * Header: X-Tenant-ID o X-Tenant-Slug
   */
  private resolveFromHeader(request: Request): TenantContext | null {
    const tenantId = request.headers['x-tenant-id'] as string;
    const tenantSlug = request.headers['x-tenant-slug'] as string;

    if (tenantId || tenantSlug) {
      // Aquí se consultaría la tabla de tenants
      // Por ahora retornamos mock
      return this.getTenantByIdOrSlug(tenantId || tenantSlug);
    }

    return null;
  }

  /**
   * Extraer tenant desde Subdomain
   * Ej: company.app.com -> company
   */
  private resolveFromSubdomain(request: Request): TenantContext | null {
    const hostname = request.headers.host;
    if (!hostname) return null;

    const subdomain = hostname.split('.')[0];
    
    // Ignorar www u otros subdomains comunes
    if (['www', 'app', 'admin', 'api'].includes(subdomain)) {
      return null;
    }

    return this.getTenantBySlug(subdomain);
  }

  /**
   * Extraer tenant desde Query Param
   * Ej: ?tenant=company
   */
  private resolveFromQuery(request: Request): TenantContext | null {
    const tenantSlug = request.query.tenant as string;
    if (tenantSlug) {
      return this.getTenantBySlug(tenantSlug);
    }
    return null;
  }

  /**
   * Simulación - En producciónConsultar desde DB
   */
  private getTenantByIdOrSlug(identifier: string): TenantContext {
    // Aquí iría la consulta a la base de datos
    // SELECT * FROM tenants WHERE id = ? OR slug = ?
    return {
      id: 'tenant-' + identifier,
      slug: identifier,
      name: 'Tenant ' + identifier,
      settings: {
        timezone: 'UTC',
        currency: 'USD',
      },
    };
  }

  private getTenantBySlug(slug: string): TenantContext {
    return this.getTenantByIdOrSlug(slug);
  }
}
```

---

## 3. Token de Inyección

```typescript
// tenant/tenant-id.token.ts

export const TENANT_ID = 'TENANT_ID';
export const TENANT_CONTEXT = 'TENANT_CONTEXT';
```

---

## 4. Uso del Tenant en Servicios

```typescript
// Ejemplo de cómo inyectar el tenant en un servicio

// modules/accounts/accounts.service.ts

import { Injectable, Inject } from '@nestjs/common';
import { TENANT_ID } from '@tenant/tenant-id.token';
import { AccountRepositoryPort } from '@core/ports/output/persistence/account.repository.port';

@Injectable()
export class AccountsService {
  constructor(
    @Inject(TENANT_ID)
    private readonly tenantId: string,
    private readonly accountRepository: AccountRepositoryPort,
  ) {}

  async findAll(): Promise<Account[]> {
    // El repositorio automáticamente filtra por tenantId
    return this.accountRepository.findByTenantId(this.tenantId);
  }

  async create(data: CreateAccountDto): Promise<Account> {
    return this.accountRepository.create({
      ...data,
      tenantId: this.tenantId,
    });
  }
}
```

---

## Siguiente Paso

Ver **[Tenant Interceptor](./tenant-interceptor.md)** para agregar el tenant automáticamente a las queries.

---

*Documento basado en el diseño multitenant del boilerplate*