# Draft: Documentación Arquitectónica para Boilerplates

## Información del Proyecto

- **Stack**: NestJS + PostgreSQL + TypeORM
- **Tipo de Aplicación**: Servicios REST / Monolitos Modulares
- **Experiencia del Equipo**: Senior
- **Formato**: Markdown (.md)
- **Alcance**: Módulos 1-10 (Completo)

---

## Módulos de Documentación Propuestos

### Módulo 1: Fundamentos Arquitectónicos
- Principios SOLID
- Clean Code
- Patrones de diseño fundamentales

### Módulo 2: Arquitectura Hexagonal (Ports & Adapters)
- Dominio (Core)
- Puertos (Interfaces)
- Adaptadores (Infraestructura)
- Separación responsabilidad

### Módulo 3: CQRS (Command Query Responsibility Segregation)
- Commands (Escritura)
- Queries (Lectura)
- Handlers
- Separación de modelos

### Módulo 4: DDD (Domain-Driven Design)
- Entidades
- Value Objects
- Aggregates
- Domain Services
- Domain Events

### Módulo 5: Estructura de Capas NestJS
- Módulos (Modules)
- Controladores (Controllers)
- Servicios (Services)
- DTOs (Data Transfer Objects)
- Pipes y Guards

### Módulo 6: TypeORM + PostgreSQL
- Entidades y Columnas
- Relaciones (OneToOne, OneToMany, ManyToMany)
- Repositorios
- Migrations
- Transactions

### Módulo 7: TDD y Testing
- Jest configuration
- Unit Tests
- Integration Tests
- E2E Tests
- Coverage targets

### Módulo 8: Manejo de Errores y Logging
- Exception Filters
- HTTP Exception standards
- Logging estructurado
- Error responses

### Módulo 9: Autenticación y Autorización
- JWT Strategy
- Roles y Permissions
- Guards
- Decorators

### Módulo 10: Casos de Uso Escalables
- Plantillas para diferentes escenarios
- Boilerplate patterns
- Best practices

---

## Estado: Analizado - Documentación existente del usuario

**Archivos analizados:**
- `docs/backup/microservicios/02-convenciones/hexagonal-cqrs.md`
- `docs/backup/microservicios/07-team/fundamentos-teoricos/8. Hexagonal architecture.md`
- `docs/backup/microservicios/03-event-driven/outbox-pattern.md`
- `docs/backup/microservicios/03-event-driven/retry-dlq-strategy.md`
- `docs/backup/microservicios/07-team/fundamentos-teoricos/1. Event-Driven Architecture (EDA).md`

## Hallazgos del Análisis

### Arquitectura Actual del Usuario
El usuario ya tiene implementaciones avanzadas de:
- ✅ Hexagonal Architecture con estructura clara
- ✅ CQRS con @nestjs/cqrs
- ✅ Kafka/Redpanda para eventos entre servicios
- ✅ Outbox Pattern para garantizar entrega de eventos
- ✅ Retry + DLQ strategy
- ✅ Convenciones de naming bien definidas

### Estructura Hexagonal Actual
```
src/modules/[module]/
├── application/
│   ├── commands/           # Un archivo por Command
│   ├── queries/           # Un archivo por Query
│   └── dtos/
├── domain/
│   ├── entities/
│   ├── ports/out/         # Puertos explícitos
│   └── repositories/
└── infrastructure/
    ├── adapters/
    │   ├── in/rest/      # Controladores HTTP
    │   └── out/persistence/
    └── persistence/      # TypeORM entities
```

### Nueva Requerimiento
- Agregar BullMQ/Redis para colas internas (tareas asíncronas)
- Diferenciación entre Kafka (eventos inter-servicios) y BullMQ (tareas internas)

## Decisiones Tomadas
1. ✅ Arquitectura: Hexagonal Puro (confirmado por usuario)
2. ⏳ Colas: BullMQ + Redis vs otras alternativas (pendiente investigación)

## Decisiones Pendientes
- Patrón para integrar BullMQ con la arquitectura hexagonal existente
- Cómo distinguir Kafka (eventos) de BullMQ (tareas) en la documentación