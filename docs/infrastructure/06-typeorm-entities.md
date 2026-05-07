# TypeORM - Entities

> Guía completa de configuración de entidades TypeORM en el boilerplate.

## 1. Entity Base

```typescript
// adapters/secondary/persistence/typeorm/entities/base.orm-entity.ts

import {
  Entity,
  PrimaryGeneratedColumn,
  CreateDateColumn,
  UpdateDateColumn,
  Column,
} from 'typeorm';

@Entity()
export abstract class BaseOrmEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @CreateDateColumn({ name: 'created_at', type: 'timestamptz' })
  createdAt: Date;

  @UpdateDateColumn({ name: 'updated_at', type: 'timestamptz' })
  updatedAt: Date;

  @Column({ name: 'deleted_at', type: 'timestamptz', nullable: true })
  deletedAt?: Date;
}
```

```typescript
// adapters/secondary/persistence/typeorm/entities/base.orm-entity.ts (versión simple)

import {
  Entity,
  PrimaryGeneratedColumn,
  CreateDateColumn,
  UpdateDateColumn,
} from 'typeorm';

export abstract class BaseOrmEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @CreateDateColumn({ type: 'timestamptz' })
  createdAt: Date;

  @UpdateDateColumn({ type: 'timestamptz' })
  updatedAt: Date;
}
```

---

## 2. Entity con Soft Deletes

```typescript
// adapters/secondary/persistence/typeorm/entities/user.orm-entity.ts

import {
  Entity,
  Column,
  PrimaryGeneratedColumn,
  CreateDateColumn,
  UpdateDateColumn,
  OneToMany,
  ManyToOne,
  JoinColumn,
  Index,
} from 'typeorm';
import { BaseOrmEntity } from './base.orm-entity';

export enum UserRole {
  Admin = 'admin',
  User = 'user',
  Guest = 'guest',
}

@Entity('users')
@Index('idx_users_email', ['email'], { unique: true })
@Index('idx_users_role', ['role'])
@Index('idx_users_is_active', ['isActive'])
export class UserOrmEntity extends BaseOrmEntity {
  @Column({ unique: true })
  email: string;

  @Column()
  name: string;

  @Column({ select: false })
  password: string;

  @Column({
    type: 'enum',
    enum: UserRole,
    default: UserRole.User,
  })
  role: UserRole;

  @Column({ default: true })
  isActive: boolean;

  @Column({ nullable: true })
  avatarUrl?: string;

  @Column({ name: 'last_login_at', type: 'timestamptz', nullable: true })
  lastLoginAt?: Date;

  @OneToMany(() => OrderOrmEntity, (order) => order.user)
  orders: OrderOrmEntity[];

  @ManyToOne(() => TenantOrmEntity, { nullable: true, eager: true })
  @JoinColumn({ name: 'tenant_id' })
  tenant?: TenantOrmEntity;

  @Column({ name: 'tenant_id', nullable: true })
  tenantId?: string;
}
```

---

## 3. Tipos de Columnas

```typescript
// Ejemplos de diferentes tipos de columnas

@Entity('examples')
export class ExampleOrmEntity extends BaseOrmEntity {
  // String
  @Column({ length: 255 })
  name: string;

  @Column({ type: 'text' })
  description: string;

  @Column({ type: 'varchar', length: 50 })
  code: string;

  // Numbers
  @Column({ type: 'int' })
  count: number;

  @Column({ type: 'bigint' })
  bigNumber: number;

  @Column({ type: 'decimal', precision: 10, scale: 2 })
  price: number;

  @Column({ type: 'float' })
  rating: number;

  // Boolean
  @Column({ default: true })
  isActive: boolean;

  // Date/Time
  @Column({ type: 'date' })
  birthDate: Date;

  @Column({ type: 'time' })
  startTime: string;

  @Column({ type: 'timestamptz' })
  timestamp: Date;

  @Column({ type: 'timestamp' })
  createdAt: Date;

  // Arrays
  @Column('simple-array')
  tags: string[];

  @Column('simple-json', { nullable: true })
  metadata: Record<string, any>;

  // Enums
  @Column({
    type: 'enum',
    enum: OrderStatus,
    default: OrderStatus.Pending,
  })
  status: OrderStatus;

  // UUID
  @Column({ type: 'uuid' })
  referenceId: string;

  // JSONB (PostgreSQL)
  @Column({ type: 'jsonb', nullable: true })
  config: Record<string, any>;

  // Columnas calculadas (virtuales)
  @Column({ nullable: true })
  externalId?: string;

  get fullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }
}

export enum OrderStatus {
  Pending = 'pending',
  Processing = 'processing',
  Completed = 'completed',
  Cancelled = 'cancelled',
}
```

---

## 4. Relaciones

### OneToMany / ManyToOne

```typescript
// Order (One) -> OrderItems (Many)

@Entity('orders')
export class OrderOrmEntity extends BaseOrmEntity {
  @Column()
  total: number;

  @Column({
    type: 'enum',
    enum: OrderStatus,
    default: OrderStatus.Pending,
  })
  status: OrderStatus;

  @ManyToOne(() => UserOrmEntity, (user) => user.orders)
  @JoinColumn({ name: 'user_id' })
  user: UserOrmEntity;

  @Column({ name: 'user_id' })
  userId: string;

  @OneToMany(() => OrderItemOrmEntity, (item) => item.order, { cascade: true })
  items: OrderItemOrmEntity[];
}

@Entity('order_items')
export class OrderItemOrmEntity extends BaseOrmEntity {
  @Column()
  quantity: number;

  @Column({ type: 'decimal', precision: 10, scale: 2 })
  unitPrice: number;

  @ManyToOne(() => OrderOrmEntity, (order) => order.items)
  @JoinColumn({ name: 'order_id' })
  order: OrderOrmEntity;

  @Column({ name: 'order_id' })
  orderId: string;

  @ManyToOne(() => ProductOrmEntity)
  @JoinColumn({ name: 'product_id' })
  product: ProductOrmEntity;

  @Column({ name: 'product_id' })
  productId: string;
}
```

### ManyToMany

```typescript
// Roles <-> Permissions

@Entity('roles')
export class RoleOrmEntity extends BaseOrmEntity {
  @Column({ unique: true })
  name: string;

  @Column({ nullable: true })
  description: string;

  @ManyToMany(() => PermissionOrmEntity, (permission) => permission.roles, { eager: true })
  @JoinTable({
    name: 'role_permissions',
    joinColumn: { name: 'role_id', referencedColumnName: 'id' },
    inverseJoinColumn: { name: 'permission_id', referencedColumnName: 'id' },
  })
  permissions: PermissionOrmEntity[];
}

@Entity('permissions')
export class PermissionOrmEntity extends BaseOrmEntity {
  @Column({ unique: true })
  name: string;

  @Column({ nullable: true })
  description: string;

  @ManyToMany(() => RoleOrmEntity, (role) => role.permissions)
  roles: RoleOrmEntity[];
}
```

### OneToOne

```typescript
// User -> UserProfile (OneToOne)

@Entity('users')
export class UserOrmEntity extends BaseOrmEntity {
  @Column({ unique: true })
  email: string;

  @Column()
  name: string;

  @OneToOne(() => UserProfileOrmEntity, (profile) => profile.user, { cascade: true })
  @JoinColumn({ name: 'profile_id' })
  profile: UserProfileOrmEntity;
}

@Entity('user_profiles')
export class UserProfileOrmEntity extends BaseOrmEntity {
  @Column({ nullable: true })
  bio: string;

  @Column({ nullable: true })
  avatarUrl: string;

  @Column({ nullable: true })
  phone: string;

  @OneToOne(() => UserOrmEntity, (user) => user.profile)
  user: UserOrmEntity;
}
```

---

## 5. Entity con Tenant (Multitenant)

```typescript
// Entity con soporte para multitenant

@Entity('accounts')
export class AccountOrmEntity extends BaseOrmEntity {
  @Column()
  name: string;

  @Column({ unique: true })
  slug: string;

  @Column({ default: true })
  isActive: boolean;

  // Filter por tenant automáticamente
  @Column({ name: 'tenant_id' })
  tenantId: string;

  @ManyToOne(() => TenantOrmEntity)
  @JoinColumn({ name: 'tenant_id' })
  tenant: TenantOrmEntity;
}

// En el repositorio, siempre filtrar por tenantId
@Injectable()
export class AccountRepository implements IAccountRepository {
  constructor(
    @InjectRepository(AccountOrmEntity)
    private readonly ormRepository: Repository<AccountOrmEntity>,
    @Inject(TENANT_ID) private readonly tenantId: string,
  ) {}

  async findAll(): Promise<Account[]> {
    const orms = await this.ormRepository.find({
      where: { tenantId: this.tenantId }, // Filtro automático
    });
    return orms.map(AccountMapper.toDomain);
  }
}
```

---

## 6. Options de Entity

```typescript
@Entity('users', {
  // Nombre de la tabla (opcional si es igual al nombre de clase en kebab-case)
  name: 'users',
  
  // Schema de la base de datos
  schema: 'public',
  
  // Nombre de la tabla en la DB (si difiere del nombre de entity)
  database: 'my_database',
  
  // Índices
  indices: [
    {
      name: 'idx_user_email',
      columns: ['email'],
      unique: true,
    },
    {
      name: 'idx_user_created',
      columns: ['createdAt'],
    },
  ],
  
  // Constraints
  uniqueConstraints: [
    {
      name: 'uq_user_email',
      columns: ['email'],
    },
  ],
  
  // Nombres de columnas
  columnNamingStrategy: 'camel', // 'camel' | 'pascal' | 'snake' | 'exact'
  
  // Eliminación lógica por defecto
  deleteDateColumn: 'deletedAt',
  
  // Validar columnas al cargar
  validateSchema: true,
})
export class UserOrmEntity extends BaseOrmEntity {
  // ...
}
```

---

## 7. Configuración Global

```typescript
// config/database/typeorm.config.ts

import { TypeOrmModuleOptions } from '@nestjs/typeorm';

export const typeormConfig: TypeOrmModuleOptions = {
  type: 'postgres',
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '5432'),
  username: process.env.DB_USERNAME || 'postgres',
  password: process.env.DB_PASSWORD || 'postgres',
  database: process.env.DB_NAME || 'boilerplate',
  
  // Entidades
  entities: ['**/*.orm-entity.ts'],
  
  //auto load entities: false,
  
  // Logging
  logging: process.env.NODE_ENV === 'development' ? ['query', 'error'] : false,
  
  // Migrations
  migrations: ['src/migrations/*.ts'],
  migrationsTableName: 'migrations',
  migrationsRun: true,
  
  // Pool de conexiones
  pool: {
    max: 20,
    min: 2,
    acquire: 30000,
    idle: 10000,
  },
  
  // SSL (producción)
  ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: false } : false,
  
  // Naming strategy
  namingStrategy: new SnakeNamingStrategy(),
  
  // Synchronize (SOLO desarrollo)
  synchronize: process.env.NODE_ENV !== 'production',
};
```

---

## 8. Best Practices

### ✅ Hacer

```typescript
// ✅ Usar uuid para IDs
@PrimaryGeneratedColumn('uuid')
id: string;

// ✅ Usar timestamptz para timestamps
@CreateDateColumn({ type: 'timestamptz' })
createdAt: Date;

// ✅ Indicar nombre de columna explícitamente
@Column({ name: 'user_id' })
userId: string;

// ✅ Usar precisión para decimales
@Column({ type: 'decimal', precision: 10, scale: 2 })
price: number;

// ✅ Indicar nullable explícitamente
@Column({ nullable: true })
description?: string;

// ✅ Crear índices para queries frecuentes
@Index('idx_product_category', ['categoryId'])
```

### ❌ Evitar

```typescript
// ❌ No usar synchronize en producción
// Configurar migrations en vez

// ❌ No usar entity como modelo de dominio
// Crear mapper para separar responsabilidades

// ❌ No exponer password en queries
@Column({ select: false })
password: string;

// ❌ No usar relaciones cargadas por defecto (eager)
// Usar lazy loading o query separadas
```

---

## Siguiente Paso

Ver **[TypeORM Repositories](./typeorm-repositories.md)** para implementación de repositorios.

---

*Documento basado en las prácticas de TypeORM del boilerplate*