# Multitenant - Introducción y Estrategias

> Implementación de arquitectura multitenancy en el boilerplate NestJS + PostgreSQL.

## 1. Concepto de Multitenant

Multitenancy es una arquitectura donde múltiples tenants (clientes/organizaciones) comparten la misma infraestructura de aplicación mientras mantienen datos completamente aislados.

```
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION                             │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   Tenant A  │  │   Tenant B  │  │   Tenant C  │        │
│  │  (Company1) │  │  (Company2) │  │  (Company3) │        │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘        │
│         │                │                │                │
│         ▼                ▼                ▼                │
│  ┌─────────────────────────────────────────────────┐      │
│  │              SHARED DATABASE                     │      │
│  │                                                 │      │
│  │  tenant_a.users    │ tenant_b.users   │ ...     │      │
│  │  tenant_a.orders   │ tenant_b.orders  │         │      │
│  │  (Aislamiento total de datos)                   │      │
│  └─────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Estrategias de Multitenant

### Estrategia 1: tenant_id en tablas (Row-Level)

```
┌────────────────────────────────────────────────────────────┐
│                     TABLA: accounts                       │
│                                                            │
│  id   │ name       │ tenant_id    │ is_global            │
│  ─────┼────────────┼──────────────┼──────────────        │
│  1    │ Compania A  │ tenant_a     │ false                │
│  2    │ Compania B  │ tenant_b     │ false                │
│  3    │ País       │ NULL         │ true                 │
└────────────────────────────────────────────────────────────┘

✅ Ventajas:
- Una sola base de datos
- Migraciones simples
- Queries con filtro automático

❌ Desventajas:
- Riesgo de filtrar datos entre tenants
- Requiere filtro obligatorio en todas las queries
```

### Estrategia 2: Schema por Tenant (PostgreSQL Schema)

```
┌────────────────────────────────────────────────────────────┐
│                     DATABASE                               │
│                                                            │
│  public (maestros compartidos)                             │
│    - countries, currencies, categories                    │
│                                                            │
│  tenant_a (datos de Tenant A)                             │
│    - users, accounts, orders                              │
│                                                            │
│  tenant_b (datos de Tenant B)                             │
│    - users, accounts, orders                              │
│                                                            │
│  tenant_c (datos de Tenant C)                             │
│    - users, accounts, orders                              │
└────────────────────────────────────────────────────────────┘

✅ Ventajas:
- Aislamiento total a nivel de schema
- Seguridad por defecto (sin riesgo de filtrar)
- Mejora performance (indices independientes)

❌ Desventajas:
- Migraciones más complejas
- Mayor overhead de administración
- Recursos de BD limitados por schema
```

### Estrategia 3: Base de Datos por Tenant

```
┌────────────────────────────────────────────────────────────┐
│                      INSTANCIA                             │
│                                                            │
│  app_db (maestros)                                         │
│    - tenants (configuración)                              │
│                                                            │
│  tenant_a_db (datos Tenant A)                            │
│    - users, accounts, orders                              │
│                                                            │
│  tenant_b_db (datos Tenant B)                            │
│    - users, accounts, orders                              │
└────────────────────────────────────────────────────────────┘

✅ Ventajas:
- Aislamiento total
- Backup/restauración por tenant
- Diferentes configuraciones por tenant

❌ Desventajas:
- Complejidad de gestión
- Costoso en recursos
- Requiere orquestación externa
```

---

## 3. Recomendación para el Boilerplate

**Estrategia recomendada: tenant_id en tablas + Schema para maestros**

```typescript
// Estructura propuesta

src/
├── modules/
│   ├── master/           // Módulos globales (sin filtrar por tenant)
│   │   ├── countries/
│   │   ├── currencies/
│   │   └── categories/
│   │
│   └── tenant/          // Módulos que filtran por tenant
│       ├── accounts/
│       ├── users/
│       └── orders/
│
├── tenant/
│   ├── tenant.resolver.ts      // Extraer tenant del request
│   ├── tenant.interceptor.ts   // Agregar tenant_id a queries
│   ├── tenant.guard.ts         // Validar acceso
│   └── tenant.service.ts       // Gestión de tenants
```

---

## 4. Modelo de Datos

### Entidad Tenant

```typescript
// core/domain/entities/tenant.entity.ts

export interface Tenant {
  id: string;
  name: string;
  slug: string;
  domain?: string;
  isActive: boolean;
  settings: TenantSettings;
  createdAt: Date;
  updatedAt: Date;
}

export interface TenantSettings {
  timezone: string;
  locale: string;
  currency: string;
  emailFrom: string;
  maxUsers?: number;
  maxStorage?: number;
}

// adapters/secondary/persistence/typeorm/entities/tenant.orm-entity.ts

@Entity('tenants')
export class TenantOrmEntity extends BaseOrmEntity {
  @Column({ unique: true })
  name: string;

  @Column({ unique: true })
  slug: string;

  @Column({ nullable: true })
  domain: string;

  @Column({ default: true })
  isActive: boolean;

  @Column({ type: 'jsonb', default: {} })
  settings: TenantSettings;
}
```

### Tabla con tenant_id

```typescript
// adapters/secondary/persistence/typeorm/entities/account.orm-entity.ts

@Entity('accounts')
export class AccountOrmEntity extends BaseOrmEntity {
  @Column()
  name: string;

  @Column({ unique: true })
  slug: string;

  // Columna para filtrado multitenant
  @Column({ name: 'tenant_id' })
  tenantId: string;

  // Algunos registros pueden ser globales (compartidos)
  @Column({ name: 'is_global', default: false })
  isGlobal: boolean;

  @Index('idx_accounts_tenant')
  @ManyToOne(() => TenantOrmEntity)
  @JoinColumn({ name: 'tenant_id' })
  tenant: TenantOrmEntity;
}
```

---

## 5. Tipos de Módulos

| Tipo | Descripción | Filtrado por Tenant | Ejemplos |
|------|-------------|---------------------|----------|
| **Master** | Datos globales/compartidos | ❌ No | Países, Monedas, Categorías |
| **Tenant** | Datos específicos por tenant | ✅ Sí | Usuarios, Cuentas, Órdenes |
| **Hybrid** | Algunos datos globales, otros por tenant | ⚠️ Mixto | Productos (categoría global, precio por tenant) |

---

## Siguiente Paso

Ver **[Tenant Resolver](./tenant-resolver.md)** para implementar la extracción del tenant desde el request.

---

*Documento basado en el diseño multitenant del boilerplate*