# 🚀 NestJS Boilerplate - Clean Architecture

> Boilerplate production-ready para aplicaciones NestJS con PostgreSQL, TypeORM y arquitectura hexagonal.

---

## 📋 Descripción

Este es un **boilerplate modular y escalable** diseñado para crear aplicaciones NestJS con las mejores prácticas de desarrollo:

- **Arquitectura Hexagonal** (Ports & Adapters)
- **CQRS** (Command Query Responsibility Segregation)
- **TypeORM** con PostgreSQL
- **Soporte Multitenant** (opcional)
- **Microservicios** con Kafka (opcional)
- **Colas asíncronas** con BullMQ + Redis

---

## 🏗️ Estructura del Proyecto

```
boilerplate/
├── docs/
│   ├── requirements/           # Requerimientos del sistema (SPECs)
│   └── infrastructure/         # Documentación técnica del boilerplate
│
├── src/                       # Código fuente del boilerplate
│
├── package.json
├── tsconfig.json
└── README.md                  # ← Este archivo
```

---

## 📚 Documentación

### Para Agentes IA

Si eres un agente IA, comienza por:

```bash
# Lee el archivo de entrada para agentes
docs/infrastructure/README-AGENT.md
```

Este archivo te guiará para preguntar al usuario qué desea construir y qué documentos leer.

### Estructura de Documentación

Los archivos de documentación están en `docs/infrastructure/`:

| Archivo | Contenido |
|---------|-----------|
| `01-hexagonal-architecture.md` | Arquitectura hexagonal |
| `02-folder-structure.md` | Estructura de carpetas |
| `03-naming-conventions.md` | Convenciones de nombre |
| `04-cqrs-pattern.md` | Commands y Queries |
| `05-create-module-guide.md` | Guía para crear módulos |
| `06-typeorm-entities.md` | Entities TypeORM |
| `07-typeorm-repositories.md` | Repositorios |
| `08-tdd-strategy.md` | Estrategia de testing |
| `09-exception-filters.md` | Manejo de errores |
| `10-jwt-auth.md` | Autenticación JWT |
| `11-bullmq-setup.md` | Colas BullMQ |
| `12-multitenant-intro.md` | Multitenant intro |
| `13-tenant-resolver.md` | Tenant resolver |
| `14-tenant-interceptor.md` | Tenant interceptor |
| `15-tenant-repository.md` | Tenant repository |
| `16-multitenant-guide.md` | Guía multitenant |
| `17-microservices-architecture.md` | Microservicios |
| `18-kafka-setup.md` | Kafka setup |
| `19-outbox-pattern.md` | Outbox pattern |
| `20-idempotency.md` | Idempotencia |
| `21-retry-dlq.md` | Retry y DLQ |
| `22-multi-provider.md` | Multi-provider |
| `23-global-response-format.md` | Formato de respuesta HTTP |
| `24-listings-pagination.md` | Listados y paginación |

---

## 🎯 Modos de Uso

### Opción 1: REST API (Monolito Modular)

Para APIs REST con arquitectura hexagonal y CQRS.

**Docs principales:**
- `01-hexagonal-architecture.md`
- `02-folder-structure.md`
- `03-naming-conventions.md`
- `04-cqrs-pattern.md`
- `23-global-response-format.md`
- `24-listings-pagination.md`
- `05-typeorm-entities.md`
- `07-typeorm-repositories.md`
- `10-jwt-auth.md`

---

### Opción 2: Multitenant SaaS

Para aplicaciones multiempresa con aislamiento de datos.

**Docs principales:**
- `12-multitenant-intro.md`
- `13-tenant-resolver.md`
- `14-tenant-interceptor.md`
- `15-tenant-repository.md`
- `16-multitenant-guide.md`

---

### Opción 3: Microservicios

Para arquitecturas distribuidas con comunicación por eventos.

**Docs principales:**
- `17-microservices-architecture.md`
- `18-kafka-setup.md`
- `19-outbox-pattern.md`
- `20-idempotency.md`
- `21-retry-dlq.md`
- `22-multi-provider.md`

---

## 🛠️ Tech Stack

| Componente | Tecnología |
|------------|------------|
| Framework | NestJS |
| ORM | TypeORM |
| Base de Datos | PostgreSQL |
| Cache/Colas | Redis + BullMQ |
| Mensajería | Kafka (opcional) |
| Autenticación | JWT + Passport |
| Testing | Jest |

---

## 📦 Instalación

```bash
# Clonar el repositorio
git clone <repo-url>
cd boilerplate

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tu configuración

# Ejecutar migraciones
npm run migration:run

# Iniciar servidor
npm run start:dev
```

---

## ⚡ Inicio Rápido

### 1. Crear un Nuevo Módulo

```bash
# Following la guía: docs/infrastructure/05-create-module-guide.md
```

### 2. Estructura de un Módulo (Siguiendo Arquitectura Hexagonal)

```
src/
├── core/                           # Domain - Logica de negocio pura
│   ├── domain/
│   │   ├── entities/
│   │   ├── value-objects/
│   │   └── services/
│   └── ports/
│       ├── input/
│       └── output/
│
├── adapters/                       # Implementaciones concretas
│   ├── primary/
│   │   └── http/                   # Controllers, DTOs, Guards
│   └── secondary/
│       ├── persistence/            # TypeORM repositories
│       ├── queue/                  # BullMQ
│       └── cache/                  # Redis
│
├── application/                   # CQRS - Commands y Queries
│   ├── commands/
│   └── queries/
│
└── modules/                        # Organizacion NestJS
    └── [module-name]/
```

### 3. Patrón CQRS

```typescript
// Command
export class CreateUserCommand extends Command {
  constructor(public readonly dto: CreateUserDto) {}
}

// Handler
@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  async execute(command: CreateUserCommand): Promise<User> {
    return this.userRepository.create(command.dto);
  }
}
```

---

## 📖 Guías por Tema

### Para Empezar

1. **Lee la arquitectura:** `docs/infrastructure/01-hexagonal-architecture.md`
2. **Entiende la estructura:** `docs/infrastructure/02-folder-structure.md`
3. **Sigue el naming:** `docs/infrastructure/03-naming-conventions.md`

### Implementación

4. **Crea tu primer módulo:** `docs/infrastructure/05-create-module-guide.md`
5. **Configura TypeORM:** `docs/infrastructure/06-typeorm-entities.md`
6. **Implementa testing:** `docs/infrastructure/08-tdd-strategy.md`

### Funcionalidades Extras

7. **Autenticación:** `docs/infrastructure/10-jwt-auth.md`
8. **Colas:** `docs/infrastructure/11-bullmq-setup.md`
9. **Multitenant:** `docs/infrastructure/12-multitenant-intro.md`
10. **Microservicios:** `docs/infrastructure/17-microservices-architecture.md`
11. **Respuestas HTTP:** `docs/infrastructure/23-global-response-format.md`
12. **Listados y Paginación:** `docs/infrastructure/24-listings-pagination.md`

---

## 🤖 Para Agentes IA

**Instrucciones:**

1. Lee `docs/infrastructure/README-AGENT.md` para entender cómo proceder
2. Pregunta al usuario qué quiere construir
3. Selecciona los documentos relevantes según su respuesta
4. Sigue las guías para implementar el código

---

## 📝 Commits Semánticos

Este proyecto sigue el estándar de commits:

```
feat: Nueva funcionalidad
fix: Corrección de bug
docs: Documentación
refactor: Refactorización
test: Tests
chore: Mantenimiento
```

---

## 🔄 Próximos Pasos

- [ ] Agregar más módulos de ejemplo
- [ ] Mejorar documentación de deployment
- [ ] Agregar Docker Compose
- [ ] Integrar con más proveedores de mensajería

---

## 📞 Soporte

Para preguntas o sugerencias, abre un issue en el repositorio.

---

*Versión: 1.0.0 | Last Updated: 2026*