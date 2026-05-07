# Listados y Paginación

> Patrón para construir listados paginados en el boilerplate.

---

## 1. Contrato de Respuesta

El API devuelve un objeto con estructura estándar:

```json
{
  "success": true,
  "statusCode": 200,
  "data": {
    "items": [ ... ],
    "pagination": { ... } | null
  },
  "timestamp": "2026-01-01T12:00:00.000Z"
}
```

---

## 2. Dos Modos de Listado

| Modo | Activación | `pagination` en respuesta | Uso |
|------|------------|---------------------------|-----|
| **Lista completa** | Sin `pagination` o `pagination=false` | `null` | Selects, exportaciones, pocos registros |
| **Paginado** | `pagination=true` | Objeto con metadatos | Tablas UI, listas grandes |

---

## 3. Objeto pagination

```typescript
export interface PaginationMetadata {
  totalItems: number;
  totalPages: number;
  currentPage: number;    // Base 1
  itemsPerPage: number;
  hasNextPage: boolean;
  hasPrevPage: boolean;
}
```

Ejemplo:
```json
{
  "totalItems": 50,
  "totalPages": 5,
  "currentPage": 1,
  "itemsPerPage": 10,
  "hasNextPage": true,
  "hasPrevPage": false
}
```

---

## 4. Query Params HTTP

| Parámetro | Tipo | Default | Descripción |
|-----------|------|---------|-------------|
| `pagination` | string | `false` | `'true'` activa paginación |
| `page` | number | 1 | Número de página |
| `itemsPerPage` | number | 10 | Tamaño de página |

Los filtros adicionales (`status`, `search`, `categoryId`, etc.) se añaden al Query y el repositorio los aplica.

---

## 5. Flujo entre Capas

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ Controller │ ──► │  QueryBus   │ ──► │   Query     │ ──► │ Repository  │
│             │     │             │     │   Handler   │     │             │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                                                    │
                                                                    ▼
                                                              ┌─────────────┐
                                                              │  PostgreSQL │
                                                              │ (skip/take) │
                                                              └─────────────┘
```

### Flujo detallado:

1. **Controller:** Lee `page`, `itemsPerPage`, `pagination` y filtros; convierte tipos; construye la Query CQRS.

2. **QueryHandler:** Decide si pagina (`query.pagination === true`); llama al repositorio.

3. **Repository:** Ejecuta `findAndCount` con `skip` / `take`; devuelve `items` + `total`.

4. **Handler:** Construye objeto `{ items, pagination }` y lo retorna.

---

## 6. Ejemplo: Repository con Paginación

```typescript
// adapters/secondary/persistence/typeorm/repositories/user.repository.ts

async findAllPaginated(
  page: number,
  pageSize: number,
  filters?: UserFilters,
): Promise<{ items: User[]; total: number }> {
  const where: FindOptionsWhere<UserOrmEntity> = {};

  // Aplicar filtros
  if (filters?.role) {
    where.role = filters.role;
  }
  if (filters?.isActive !== undefined) {
    where.isActive = filters.isActive;
  }
  if (filters?.search) {
    where.name = ILike(`%${filters.search}%`);
  }

  const skip = (page - 1) * pageSize;

  const [items, total] = await this.ormRepository.findAndCount({
    where,
    skip,
    take: pageSize,
    order: { createdAt: 'DESC' },
  });

  return { items: items.map(UserMapper.toDomain), total };
}
```

---

## 7. Ejemplo: Query

```typescript
// application/queries/user/get-users-paginated.query.ts

export class GetUsersPaginatedQuery extends Query {
  constructor(
    public readonly page: number,
    public readonly pageSize: number,
    public readonly pagination: boolean,
    public readonly filters?: UserFilters,
  ) {
    super();
  }
}
```

---

## 8. Ejemplo: Query Handler

```typescript
// application/queries/user/get-users-paginated.handler.ts

@QueryHandler(GetUsersPaginatedQuery)
export class GetUsersPaginatedQueryHandler 
  implements IQueryHandler<GetUsersPaginatedQuery> {
  
  constructor(
    @Inject(UserRepositoryPort)
    private readonly userRepository: UserRepositoryPort,
  ) {}

  async execute(query: GetUsersPaginatedQuery): Promise<UserListResponse> {
    if (query.pagination) {
      const result = await this.userRepository.findAllPaginated(
        query.page,
        query.pageSize,
        query.filters,
      );

      return {
        items: result.items.map(UserResponseDto.fromEntity),
        pagination: {
          totalItems: result.total,
          totalPages: Math.ceil(result.total / query.pageSize),
          currentPage: query.page,
          itemsPerPage: query.pageSize,
          hasNextPage: query.page < Math.ceil(result.total / query.pageSize),
          hasPrevPage: query.page > 1,
        },
      };
    }

    // Sin paginación - lista completa
    const items = await this.userRepository.findAll();
    return {
      items: items.map(UserResponseDto.fromEntity),
      pagination: null,
    };
  }
}
```

---

## 9. Ejemplo: Controller

```typescript
// adapters/primary/http/controllers/user.controller.ts

@Get()
async getUsers(
  @Query('page') page: number = 1,
  @Query('itemsPerPage') itemsPerPage: number = 10,
  @Query('pagination') pagination?: string,
  @Query('role') role?: string,
  @Query('search') search?: string,
): Promise<UserListResponse> {
  const isPaginated = pagination === 'true';
  
  return this.queryBus.execute(
    new GetUsersPaginatedQuery(
      page,
      itemsPerPage,
      isPaginated,
      { role, search },
    ),
  );
}
```

---

## 10. Extensiones (Campos Adicionales)

Para casos especiales (totales, grouping, etc.), el handler puede retornar objetos extendidos:

```typescript
// El TransformInterceptor reenvía estos campos automáticamente
interface ExtendedListResponse {
  items: User[];
  pagination: PaginationMetadata;
  summary?: { totalAmount: number };  // Extensión
  groupByRole?: boolean;                // Extensión
}
```

---

## 11. Checklist para Nuevos Listados

1. ✅ Devolver siempre `{ items, pagination }`
2. ✅ Usar `pagination=true` como activador explícito
3. ✅ Calcular `skip`/`take` solo en repository
4. ✅ Controller Delgado (lógica en handler)
5. ✅ Documentar en Swagger los query params
6. ✅ Incluir ejemplos de respuesta paginada/no paginada

---

## Siguiente Paso

Ver **[TypeORM Repositories](./07-typeorm-repositories.md)** para más detalles de implementación.

---

*Documento basado en el boilerplate NestJS*