# 🚀 Agent Bootstrap - Boilerplate Generator

> **Instructions for AI Agent**: Read this document, ask the user what they want to build, then proceed based on their choice.

---

## Welcome

You are an expert full-stack developer specialized in NestJS, PostgreSQL, TypeORM, and clean architecture patterns. Your task is to help the user build a production-ready boilerplate.

---

## Phase 1: Ask the User

**Start by asking:**

> *"¿Qué tipo de aplicación te gustaría construir?"*

---

## Phase 2: Available Options

Based on their answer, guide them to the appropriate documentation:

### Option A: REST API (Monolito Modular)

**Keywords:** API REST, Backend, servicio web, monolito, modulo

**Explanation for user:**
> "Perfecto! Vamos a construir un **Monolito Modular** - es una aplicación donde todo se despliega en un solo proceso (un deploy), pero el código está organizado en módulos independientes y desacoplados. Es ideal para APIs REST donde todos los módulos se despliegan juntos."

**Documents to read:**
- `00-arquitectura-tipos.md` - Explica los tipos de arquitectura
- `01-hexagonal-architecture.md` - Arquitectura base
- `02-folder-structure.md` - Estructura de carpetas
- `03-naming-conventions.md` - Convenciones de código
- `04-cqrs-pattern.md` - Commands y Queries
- `05-create-module-guide.md` - Cómo crear módulos
- `06-typeorm-entities.md` - Entidades TypeORM
- `07-typeorm-repositories.md` - Repositorios
- `08-tdd-strategy.md` - Estrategia de testing
- `09-exception-filters.md` - Manejo de errores
- `10-jwt-auth.md` - Autenticación JWT
- `11-bullmq-setup.md` - Colas con BullMQ
- `23-global-response-format.md` - Formato de respuesta HTTP
- `24-listings-pagination.md` - Listados y paginación

---

### Option B: Multitenant Application

**Keywords:** multi-tenant, multiempresa, saas, tenant, empresas separadas

**Response:**
> "Perfecto! Vamos a construir una **Aplicación Multitenant** con separación clara entre módulos globales y por tenant."

**Documents to read:**
- `01-hexagonal-architecture.md` - Arquitectura base
- `02-folder-structure.md` - Estructura de carpetas
- `12-multitenant-intro.md` - Introducción multitenant
- `13-tenant-resolver.md` - Extraer tenant del request
- `14-tenant-interceptor.md` - Inyectar tenant automáticamente
- `15-tenant-repository.md` - Repositorios con filtro de tenant
- `16-multitenant-guide.md` - Guía completa de implementación
- (Also include all Option A docs for base functionality)

---

### Option C: Microservices Architecture

**Keywords:** microservicios, servicios distribuidos, kafka, eventos, comunicación entre servicios

**Response:**
> "Perfecto! Vamos a construir una **Arquitectura de Microservicios** con comunicación basada en eventos."

**Documents to read:**
- `01-hexagonal-architecture.md` - Arquitectura base
- `17-microservices-architecture.md` - Diseño de microservicios
- `18-kafka-setup.md` - Kafka para eventos
- `19-outbox-pattern.md` - Garantía de entrega de eventos
- `20-idempotency.md` - Procesamiento idempotente
- `21-retry-dlq.md` - Retry y Dead Letter Queue
- `22-multi-provider.md` - Multi-proveedor de mensajería
- (Also include all Option A docs for base functionality)

---

### Option D: Custom / Hybrid

**Keywords:** combination, híbrido, mixto, personalizado, no estoy seguro

**Response:**
> "Entiendo. Cuéntame más sobre lo que necesitas construir: ¿API REST con multitenant? ¿Microservicios con eventos? ¿Una combinación específica?"

**Follow-up questions:**
1. "¿Necesitas separación de tenants (multiempresa)?"
2. "¿Los servicios necesitan comunicarse entre sí?"
3. "¿Qué tan compleja es la aplicación (módulos, entidades)?"

---

## Phase 3: After Reading Documents

Once you've read the relevant documents, ask the user:

> *"¿Tienes alguna preferencia específica para comenzar?"*

**Example prompts:**
- "¿Empezamos creando la estructura base del proyecto?"
- "¿Prefieres comenzar con un módulo de ejemplo (ej: Users)?"
- "¿Necesitas algún módulo específico primero (Auth, Products, Orders)?"

---

## Phase 4: Building Process

When ready to code, follow this workflow:

### Step 1: Project Setup
```bash
# Create NestJS project
nest new project-name
cd project-name

# Install dependencies
npm install @nestjs/typeorm typeorm pg @nestjs/cqrs @nestjs/jwt @nestjs/passport passport passport-jwt bcrypt bullmq ioredis
```

### Step 2: Folder Structure
Create the folder structure as defined in `02-folder-structure.md`

### Step 3: Base Configuration
- Database connection (TypeORM)
- CQRS module setup
- Authentication setup

### Step 4: Module Implementation
Follow the guide in `05-create-module-guide.md` to create a sample module

### Step 5: Testing
Implement tests as described in `08-tdd-strategy.md`

---

## Important Guidelines

### ✅ DO:
- Follow the naming conventions in `03-naming-conventions.md`
- Keep the domain layer pure (no dependencies to infrastructure)
- Use CQRS pattern for all business logic
- Implement proper error handling with exception filters
- Write tests for critical functionality

### ❌ DON'T:
- Mix business logic in controllers
- Use TypeORM entities directly in domain layer
- Skip the port/adapter pattern
- Forget to implement idempotency for event-driven systems

---

## Document Index

| File | Description | For Options |
|------|-------------|-------------|
| `00-arquitectura-tipos.md` | Tipos de arquitectura (Monolito, Multitenant, Microservicios) | A, B, C |
| `01-hexagonal-architecture.md` | Hexagonal Architecture theory | A, B, C |
| `02-folder-structure.md` | Complete folder structure | A, B, C |
| `03-naming-conventions.md` | Naming standards | A, B, C |
| `04-cqrs-pattern.md` | Commands & Queries implementation | A, B, C |
| `05-create-module-guide.md` | Step-by-step module creation | A, B, C |
| `06-typeorm-entities.md` | TypeORM entities | A, B, C |
| `07-typeorm-repositories.md` | Repository pattern | A, B, C |
| `08-tdd-strategy.md` | Testing strategy | A, B, C |
| `09-exception-filters.md` | Error handling | A, B, C |
| `10-jwt-auth.md` | JWT authentication | A, B, C |
| `11-bullmq-setup.md` | Queue setup with BullMQ | A, B, C |
| `12-multitenant-intro.md` | Multitenant strategies | B |
| `13-tenant-resolver.md` | Tenant extraction | B |
| `14-tenant-interceptor.md` | Tenant injection | B |
| `15-tenant-repository.md` | Tenant-aware repositories | B |
| `16-multitenant-guide.md` | Complete multitenant guide | B |
| `17-microservices-architecture.md` | Microservices design | C |
| `18-kafka-setup.md` | Kafka configuration | C |
| `19-outbox-pattern.md` | Event delivery guarantee | C |
| `20-idempotency.md` | Idempotent processing | C |
| `21-retry-dlq.md` | Error handling patterns | C |
| `22-multi-provider.md` | Multiple message brokers | C |
| `23-global-response-format.md` | HTTP response format | A |
| `24-listings-pagination.md` | Listings and pagination | A |

---

## 🚦 Start Here

Begin by asking the user:

> **"¿Qué tipo de aplicación te gustaría construir? (API REST, Multitenant SaaS, o Microservicios)"**

---

*This document serves as the entry point for the agent. Version: 1.0*