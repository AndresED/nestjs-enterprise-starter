# Tipos de Arquitectura en este Boilerplate

> Explicación de los diferentes tipos de arquitectura soportados y cómo se implementan.

---

## 1. Monolito Modular (REST API)

### Definición

Un **Monolito Modular** es una aplicación donde:
- Todo está desplegado en un **solo proceso** (un solo deploy)
- El código está organizado en **módulos independientes** y desacoplados
- Cada módulo tiene su propia responsabilidad de negocio
- Los módulos comparten el **Core (dominio)** pero se comunican a través de interfaces

### Estructura en este Boilerplate

```
src/
├── modules/                    ← MÓDULOS INDEPENDIENTES
│   ├── users/                 # Módulo de usuarios
│   │   ├── domain/           # Entidades, Value Objects
│   │   ├── application/      # Commands, Queries
│   │   ├── infrastructure/    # Repositorios, Controllers
│   │   └── users.module.ts   # Registro NestJS
│   │
│   ├── orders/               # Módulo de órdenes
│   │   ├── domain/
│   │   ├── application/
│   │   ├── infrastructure/
│   │   └── orders.module.ts
│   │
│   └── products/             # Módulo de productos
│       ├── domain/
│       ├── application/
│       ├── infrastructure/
│       └── products.module.ts
│
├── core/                      ← SHARED (core compartido)
│   ├── domain/               # Entidades base, Value Objects
│   ├── ports/                # Interfaces compartidas
│   └── events/               # Domain Events
│
├── adapters/                   ← ADAPTERS (implementaciones)
│   ├── primary/              # HTTP Controllers
│   └── secondary/             # TypeORM, Redis, BullMQ
│
└── app.module.ts              # Root module que importa todos
```

### Características

| Característica | Monolito Tradicional | Monolito Modular |
|----------------|---------------------|------------------|
| Acoplamiento | Alto (todo entrelazado) | Bajo (módulos independientes) |
| Despliegue | Todo junto | Todo junto (1 deploy) |
| Testing | Difícil | Fácil por módulos |
| Módulos | No hay | Cada carpeta es un módulo |

### Cuándo usar

- Proyectos donde todos los módulos se despliegan juntos
- Equipos que trabajan en una sola codebase
- Aplicaciones con dominios relacionados
- Cuando no necesitas escalar módulos independientemente

---

## 2. Multitenant SaaS

### Definición

Extensión del Monolito Modular donde múltiples organizaciones (tenants) comparten la infraestructura pero tienen datos aislados.

### Estructura

```
src/
├── modules/
│   ├── master/                ← Módulos GLOBALES (no filtran por tenant)
│   │   ├── countries/         # Países (mismo para todos)
│   │   └── currencies/        # Monedas (mismo para todos)
│   │
│   └── tenant/               ← Módulos POR TENANT (filtro automático)
│       ├── accounts/         # Cuentas (aisladas por tenant)
│       └── orders/           # Órdenes (aisladas por tenant)
│
├── tenant/                    ← Capa de multitenant
│   ├── tenant.resolver.ts    # Extrae tenant del request
│   ├── tenant.interceptor.ts # Inyecta tenant en contexto
│   └── tenant.service.ts     # Servicios de tenant
```

### Diferencia con Monolito Simple

| Aspecto | Monolito Simple | Multitenant |
|---------|-----------------|-------------|
| Datos | Compartidos | Aislados por tenant |
| Filtros | No hay | Siempre agregar tenant_id |
| Módulos | Todos iguales | Master vs Tenant |

---

## 3. Microservicios

### Definición

Arquitectura donde cada servicio es un **proceso independiente** con su propio deploy.

### Estructura

```
services/
├── api-gateway/              # Punto de entrada
├── auth-service/            # Servicio de autenticación
├── users-service/           # Servicio de usuarios
├── orders-service/          # Servicio de órdenes
└── notification-service/    # Servicio de notificaciones
```

### Características

| Aspecto | Monolito | Microservicios |
|---------|----------|----------------|
| Proceso | 1 deploy | N deploys independientes |
| Comunicación | En proceso | HTTP/gRPC/Mensajería |
| Escalabilidad | Vertical | Horizontal por servicio |
| Despliegue | Todo junto | Independiente |

---

## Comparación Final

```
┌─────────────────────────────────────────────────────────────────┐
│                    MONOLITO MODULAR (Base)                     │
│                                                                 │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐                   │
│   │  Módulo  │  │  Módulo  │  │  Módulo  │  = 1 deploy       │
│   │  Users   │  │  Orders  │  │ Products │                   │
│   └──────────┘  └──────────┘  └──────────┘                   │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              │                               │
              ▼                               ▼
┌─────────────────────────┐   ┌─────────────────────────────────┐
│    MULTITENANT          │   │        MICROSERVICIOS           │
│    (Extensión)          │   │                                 │
│                         │   │   ┌────────┐  ┌────────┐        │
│   Mismos módulos        │   │   │ Service│  │ Service│  = N    │
│   + filtro tenant       │   │   │  Auth  │  │  Users │  deploys│
│                         │   │   └────────┘  └────────┘        │
└─────────────────────────┘   └─────────────────────────────────┘
```

---

## Resumen: Qué elegir

| Si quieres... | Usa... |
|---------------|--------|
| API REST simple, todo en un deploy | **Monolito Modular** |
| Multiempresa en una codebase | **Multitenant** |
| Escalar servicios independientemente | **Microservicios** |
| Combinar: API REST + multiempresa | **Monolito Modular + Multitenant** |

---

## Siguiente Paso

Ver **[Arquitectura Hexagonal](./01-hexagonal-architecture.md)** para entender cómo se estructura cada módulo.

---

*Documento para el boilerplate NestJS*