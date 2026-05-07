# Convenciones de Naming

> Estándares de nomenclatura para todos los elementos del boilerplate.

## 1. Reglas Generales

| Regla | Ejemplo |
|-------|---------|
| **Archivos** | kebab-case: `user.service.ts`, `create-user.command.ts` |
| **Clases/Interfaces** | PascalCase: `UserService`, `CreateUserCommand` |
| **Constantes** | PascalCase: `MAX_RETRY_ATTEMPTS`, `DEFAULT_PAGE_SIZE` |
| **Funciones** | camelCase: `findByEmail`, `mapToResponse` |
| **Variables** | camelCase: `userList`, `currentPage` |
| **Enums** | PascalCase: `UserRole`, `OrderStatus` |
| **Enum Values** | PascalCase: `UserRole.Admin` (evitar UPPER_CASE) |

---

## 2. Entities (Dominio)

### Entity Base

```typescript
// core/domain/entities/base/base-id.entity.ts
export abstract class BaseIdEntity {
  id: string;
  createdAt: Date;
  updatedAt: Date;
}

// core/domain/entities/base/base.entity.ts
export abstract class BaseEntity {
  createdAt: Date;
  updatedAt: Date;
  deletedAt?: Date;
}
```

### Entity Concreta

```typescript
// core/domain/entities/user.entity.ts
export class UserEntity extends BaseIdEntity {
  email: string;
  name: string;
  role: UserRole;
  isActive: boolean;
}

export enum UserRole {
  Admin = 'admin',
  User = 'user',
  Guest = 'guest',
}
```

---

## 3. Value Objects

```typescript
// core/domain/value-objects/email.vo.ts
export class EmailVO {
  private constructor(public readonly value: string) {}

  static create(email: string): EmailVO {
    if (!email.includes('@')) {
      throw new Error('Invalid email format');
    }
    return new EmailVO(email.toLowerCase());
  }
}

// core/domain/value-objects/money.vo.ts
export class Money {
  private constructor(
    public readonly amount: number,
    public readonly currency: string,
  ) {}

  static create(amount: number, currency: string = 'USD'): Money {
    return new Money(Math.round(amount * 100) / 100, currency);
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot add different currencies');
    }
    return new Money(this.amount + other.amount, this.currency);
  }
}
```

---

## 4. Puertos e Interfaces

### Puerto de Salida (Repository)

```typescript
// core/ports/output/persistence/user.repository.port.ts

// Interfaz: I[Entidad]Repository o [Entidad]RepositoryPort
export interface IUserRepository {
  findById(id: string): Promise<UserEntity | null>;
  findByEmail(email: string): Promise<UserEntity | null>;
  findAll(): Promise<UserEntity[]>;
  create(entity: UserEntity): Promise<UserEntity>;
  update(id: string, entity: Partial<UserEntity>): Promise<UserEntity>;
  delete(id: string): Promise<void>;
}
```

### Puerto de Salida (Queue)

```typescript
// core/ports/output/queue/queue.port.ts

// Interfaz: I[Nombre]Service
export interface IQueueService {
  add<T>(queueName: string, data: T, options?: JobOptions): Promise<string>;
  addBulk<T>(queueName: string, jobs: Job<T>[]): Promise<string[]>;
}
```

---

## 5. Commands

### Estructura de Nombre

```
[Action][Entity]Command

Action: Create, Update, Delete, Restore, Activate, Deactivate
Entity: Nombre del aggregate/entidad en singular
```

### Ejemplos

```typescript
// application/commands/user/create-user.command.ts
export class CreateUserCommand {
  constructor(
    public readonly dto: CreateUserDto,
  ) {}
}

// application/commands/user/update-user.command.ts
export class UpdateUserCommand {
  constructor(
    public readonly id: string,
    public readonly dto: UpdateUserDto,
  ) {}
}

// application/commands/user/delete-user.command.ts
export class DeleteUserCommand {
  constructor(
    public readonly id: string,
    public readonly reason?: string,
  ) {}
}

// application/commands/order/create-order.command.ts
export class CreateOrderCommand {
  constructor(
    public readonly items: OrderItemDto[],
    public readonly customerId: string,
  ) {}
}
```

---

## 6. Queries

### Estructura de Nombre

```
[Action][Entity]Query

Action: Get, List, Find, Search
Entity: Nombre del aggregate/entidad
```

### Ejemplos

```typescript
// application/queries/user/get-user-by-id.query.ts
export class GetUserByIdQuery {
  constructor(
    public readonly id: string,
  ) {}
}

// application/queries/user/get-users-paginated.query.ts
export class GetUsersPaginatedQuery {
  constructor(
    public readonly pagination: PaginationParams,
    public readonly filters?: UserFilters,
  ) {}
}

// application/queries/user/search-users.query.ts
export class SearchUsersQuery {
  constructor(
    public readonly searchTerm: string,
  ) {}
}
```

---

## 7. Handlers

### Estructura de Nombre

```
[Action][Entity][Command|Query]Handler
```

### Ejemplos

```typescript
// application/commands/user/create-user.handler.ts
@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  // ...
}

// application/queries/user/get-user-by-id.handler.ts
@QueryHandler(GetUserByIdQuery)
export class GetUserByIdQueryHandler implements IQueryHandler<GetUserByIdQuery> {
  // ...
}
```

---

## 8. DTOs

### DTOs de Request

```typescript
// adapters/primary/http/dto/request/create-user.dto.ts

// [Action][Entity]Dto
export class CreateUserDto {
  @IsEmail()
  @IsNotEmpty()
  email: string;

  @IsString()
  @MinLength(2)
  @MaxLength(100)
  name: string;

  @IsString()
  @MinLength(8)
  password: string;

  @IsEnum(UserRole)
  role?: UserRole;
}

// update-user.dto.ts
export class UpdateUserDto {
  @IsEmail()
  email?: string;

  @IsString()
  @MinLength(2)
  @MaxLength(100)
  name?: string;

  @IsEnum(UserRole)
  role?: UserRole;
}
```

### DTOs de Response

```typescript
// adapters/primary/http/dto/response/user-response.dto.ts

// [Entity]ResponseDto
export class UserResponseDto {
  id: string;
  email: string;
  name: string;
  role: UserRole;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;

  static fromEntity(entity: UserEntity): UserResponseDto {
    return {
      id: entity.id,
      email: entity.email,
      name: entity.name,
      role: entity.role,
      isActive: entity.isActive,
      createdAt: entity.createdAt,
      updatedAt: entity.updatedAt,
    };
  }
}

// user-list-response.dto.ts (para listados)
export class UserListResponseDto {
  items: UserResponseDto[];
  total: number;
  page: number;
  pageSize: number;
  totalPages: number;
}
```

---

## 9. Entities ORM

### Estructura de Nombre

```
[Entity]OrmEntity
```

```typescript
// adapters/secondary/persistence/typeorm/entities/user.orm-entity.ts

@Entity('users')
export class UserOrmEntity extends BaseOrmEntity {
  @Column({ unique: true })
  email: string;

  @Column()
  name: string;

  @Column()
  password: string;

  @Column({ type: 'enum', enum: UserRole, default: UserRole.User })
  role: UserRole;

  @Column({ default: true })
  isActive: boolean;
}
```

---

## 10. Repositorios

### Repositorio TypeORM

```typescript
// adapters/secondary/persistence/typeorm/repositories/user.repository.ts

// [Entity]Repository (implementa puerto)
export class UserRepository implements IUserRepository {
  // ...
}
```

---

## 11. Controladores

### Estructura de Nombre

```
[Entity]Controller
```

```typescript
// adapters/primary/http/controllers/user.controller.ts

@Controller('users')
export class UsersController {
  // ...
}

// controllers/health.controller.ts
@Controller('health')
export class HealthController {
  // ...
}
```

---

## 12. Módulos NestJS

### Estructura de Nombre

```
[Entity]Module
```

```typescript
// modules/user/user.module.ts

@Module({
  imports: [TypeOrmModule.forFeature([UserOrmEntity])],
  controllers: [UsersController],
  providers: [...USER_PROVIDERS],
  exports: [UserRepository],
})
export class UsersModule {}
```

---

## 13. Servicios de Dominio

### Estructura de Nombre

```
[Entity]DomainService
```

```typescript
// core/domain/services/user.domain-service.ts

@Injectable()
export class UserDomainService {
  canActivateUser(user: UserEntity): boolean {
    return user.isActive;
  }

  validateRole(user: UserEntity, requiredRole: UserRole): boolean {
    return user.role === requiredRole || user.role === UserRole.Admin;
  }
}
```

---

## 14. Events de Dominio

### Estructura de Nombre

```
[Entity][Action]Event
```

```typescript
// core/events/user-created.event.ts

export class UserCreatedEvent {
  constructor(
    public readonly userId: string,
    public readonly email: string,
    public readonly occurredAt: Date = new Date(),
  ) {}
}

// events/order-placed.event.ts
export class OrderPlacedEvent {
  constructor(
    public readonly orderId: string,
    public readonly customerId: string,
    public readonly total: Money,
  ) {}
}
```

---

## 15. Mappers

### Estructura de Nombre

```
[Entity]Mapper
```

```typescript
// adapters/secondary/persistence/typeorm/mappers/user.mapper.ts

export class UserMapper {
  static toDomain(orm: UserOrmEntity): UserEntity {
    return {
      id: orm.id,
      email: orm.email,
      name: orm.name,
      role: orm.role,
      isActive: orm.isActive,
      createdAt: orm.createdAt,
      updatedAt: orm.updatedAt,
    };
  }

  static toOrm(entity: UserEntity): Partial<UserOrmEntity> {
    return {
      id: entity.id,
      email: entity.email,
      name: entity.name,
      role: entity.role,
      isActive: entity.isActive,
    };
  }
}
```

---

## 16. Guards

### Estructura de Nombre

```
[Action][Entity]Guard
```

```typescript
// adapters/primary/http/guards/jwt-auth.guard.ts
export class JwtAuthGuard extends AuthGuard('jwt') {}

// adapters/primary/http/guards/roles.guard.ts
export class RolesGuard extends Injectable {
  canActivate(context: ExecutionContext): boolean {
    // ...
  }
}
```

---

## 17. Decoradores

### Estructura de Nombre

```
[Feature].decorator.ts
```

```typescript
// shared/decorators/current-user.decorator.ts
export const CurrentUser = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  },
);

// shared/decorators/roles.decorator.ts
export const Roles = (...roles: UserRole[]) => SetMetadata('roles', roles);
```

---

## 18. CommonJS (Utils)

### Estructura de Nombre

```
[feature].utils.ts
```

```typescript
// shared/utils/string.utils.ts
export function slugify(text: string): string {
  return text
    .toLowerCase()
    .replace(/[^\w ]+/g, '')
    .replace(/ +/g, '-');
}

// shared/utils/date.utils.ts
export function toUTC(date: Date): Date {
  return new Date(date.toISOString());
}
```

---

## 19. Resumen de Patrones

| Elemento | Patrón | Ejemplo |
|----------|--------|---------|
| Entity Core | `[Entity]Entity` | `UserEntity` |
| Entity ORM | `[Entity]OrmEntity` | `UserOrmEntity` |
| Value Object | `[Concept]VO` o `[Concept]` | `EmailVO`, `Money` |
| Puerto | `I[Entity]Repository` o `[Entity]RepositoryPort` | `IUserRepository` |
| Command | `[Action][Entity]Command` | `CreateUserCommand` |
| Query | `[Action][Entity]Query` | `GetUserByIdQuery` |
| Handler | `[Action][Entity][Command\|Query]Handler` | `CreateUserHandler` |
| DTO Input | `[Action][Entity]Dto` | `CreateUserDto` |
| DTO Output | `[Entity]ResponseDto` | `UserResponseDto` |
| Controller | `[Entity]Controller` | `UsersController` |
| Módulo | `[Entity]Module` | `UsersModule` |
| Mapper | `[Entity]Mapper` | `UserMapper` |
| Service | `[Entity]Service` | `UserService` |

---

## Siguiente Paso

Ver **[CQRS Pattern](./cqrs-pattern.md)** para entender la implementación de Commands y Queries.

---

*Documento basado en las convenciones del boilerplate*