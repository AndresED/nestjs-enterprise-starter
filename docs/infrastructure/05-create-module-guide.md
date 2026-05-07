# Guía: Crear un Nuevo Módulo

> Paso a paso para crear un nuevo módulo feature en el boilerplate.

## Resumen de Pasos

```
1. Crear estructura de carpetas
2. Definir Entity del dominio
3. Crear Puerto (interfaz)
4. Implementar Repositorio (TypeORM)
5. Crear Mapper
6. Crear Commands y Handlers
7. Crear Queries y Handlers
8. Crear DTOs (Request/Response)
9. Crear Controlador
10. Crear Módulo NestJS
11. Registrar en AppModule
```

---

## Paso 1: Estructura de Carpetas

Crear la siguiente estructura:

```
src/
├── core/
│   └── domain/
│       └── entities/
│           └── product.entity.ts
│   └── ports/
│       └── output/
│           └── persistence/
│               └── product.repository.port.ts
│
├── adapters/
│   └── secondary/
│       └── persistence/
│           └── typeorm/
│               ├── entities/
│               │   └── product.orm-entity.ts
│               ├── repositories/
│               │   └── product.repository.ts
│               └── mappers/
│                   └── product.mapper.ts
│
├── application/
│   └── commands/
│       └── product/
│           ├── create-product.command.ts
│           ├── create-product.handler.ts
│           ├── update-product.command.ts
│           ├── update-product.handler.ts
│           ├── delete-product.command.ts
│           └── delete-product.handler.ts
│   └── queries/
│       └── product/
│           ├── get-product-by-id.query.ts
│           ├── get-product-by-id.handler.ts
│           ├── get-products-paginated.query.ts
│           └── get-products-paginated.handler.ts
│
├── adapters/
│   └── primary/
│       └── http/
│           └── controllers/
│               └── product.controller.ts
│           └── dto/
│               └── request/
│                   ├── create-product.dto.ts
│                   └── update-product.dto.ts
│               └── response/
│                   └── product-response.dto.ts
│
└── modules/
    └── product/
        ├── product.module.ts
        └── product.providers.ts
```

---

## Paso 2: Entity del Dominio

```typescript
// core/domain/entities/product.entity.ts

import { BaseIdEntity } from './base/base-id.entity';

export interface Product {
  id: string;
  name: string;
  description: string;
  price: number;
  stock: number;
  categoryId: string;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

---

## Paso 3: Puerto (Interfaz)

```typescript
// core/ports/output/persistence/product.repository.port.ts

import { Product } from '@core/domain/entities/product.entity';
import { BaseRepositoryPort } from './repository.port';

export interface CreateProductPayload {
  name: string;
  description: string;
  price: number;
  stock: number;
  categoryId: string;
}

export interface UpdateProductPayload {
  name?: string;
  description?: string;
  price?: number;
  stock?: number;
  categoryId?: string;
  isActive?: boolean;
}

export interface ProductFilters {
  categoryId?: string;
  isActive?: boolean;
  search?: string;
}

export interface ProductRepositoryPort extends BaseRepositoryPort<Product> {
  findById(id: string): Promise<Product | null>;
  findByCategoryId(categoryId: string): Promise<Product[]>;
  findAllPaginated(
    page: number,
    pageSize: number,
    filters?: ProductFilters,
  ): Promise<{ items: Product[]; total: number }>;
}
```

---

## Paso 4: Entity ORM

```typescript
// adapters/secondary/persistence/typeorm/entities/product.orm-entity.ts

import { Entity, Column, PrimaryGeneratedColumn, CreateDateColumn, UpdateDateColumn, ManyToOne, OneToMany } from 'typeorm';
import { BaseOrmEntity } from './base.orm-entity';

@Entity('products')
export class ProductOrmEntity extends BaseOrmEntity {
  @Column()
  name: string;

  @Column({ type: 'text', nullable: true })
  description: string;

  @Column({ type: 'decimal', precision: 10, scale: 2 })
  price: number;

  @Column({ default: 0 })
  stock: number;

  @Column({ nullable: true })
  categoryId: string;

  @ManyToOne(() => CategoryOrmEntity, { nullable: true })
  category: CategoryOrmEntity;

  @OneToMany(() => OrderItemOrmEntity, (item) => item.product)
  orderItems: OrderItemOrmEntity[];
}
```

---

## Paso 5: Mapper

```typescript
// adapters/secondary/persistence/typeorm/mappers/product.mapper.ts

import { Product } from '@core/domain/entities/product.entity';
import { ProductOrmEntity } from '../entities/product.orm-entity';

export class ProductMapper {
  static toDomain(orm: ProductOrmEntity): Product {
    return {
      id: orm.id,
      name: orm.name,
      description: orm.description,
      price: parseFloat(orm.price.toString()),
      stock: orm.stock,
      categoryId: orm.categoryId,
      isActive: orm.isActive,
      createdAt: orm.createdAt,
      updatedAt: orm.updatedAt,
    };
  }

  static toOrm(domain: Product): Partial<ProductOrmEntity> {
    return {
      id: domain.id,
      name: domain.name,
      description: domain.description,
      price: domain.price,
      stock: domain.stock,
      categoryId: domain.categoryId,
      isActive: domain.isActive,
    };
  }
}
```

---

## Paso 6: Repository Implementación

```typescript
// adapters/secondary/persistence/typeorm/repositories/product.repository.ts

import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository, Like } from 'typeorm';
import { ProductRepositoryPort, CreateProductPayload, UpdateProductPayload, ProductFilters } from '@core/ports/output/persistence/product.repository.port';
import { ProductOrmEntity } from '../entities/product.orm-entity';
import { ProductMapper } from '../mappers/product.mapper';

@Injectable()
export class ProductRepository implements ProductRepositoryPort {
  constructor(
    @InjectRepository(ProductOrmEntity)
    private readonly ormRepository: Repository<ProductOrmEntity>,
  ) {}

  async findById(id: string): Promise<Product | null> {
    const orm = await this.ormRepository.findOne({ where: { id } });
    return orm ? ProductMapper.toDomain(orm) : null;
  }

  async findAll(): Promise<Product[]> {
    const orms = await this.ormRepository.find();
    return orms.map(ProductMapper.toDomain);
  }

  async findAllPaginated(page: number, pageSize: number, filters?: ProductFilters): Promise<{ items: Product[]; total: number }> {
    const where: any = {};
    
    if (filters?.categoryId) {
      where.categoryId = filters.categoryId;
    }
    if (filters?.isActive !== undefined) {
      where.isActive = filters.isActive;
    }
    if (filters?.search) {
      where.name = Like(`%${filters.search}%`);
    }

    const [orms, total] = await this.ormRepository.findAndCount({
      where,
      skip: (page - 1) * pageSize,
      take: pageSize,
      order: { createdAt: 'DESC' },
    });

    return {
      items: orms.map(ProductMapper.toDomain),
      total,
    };
  }

  async create(payload: CreateProductPayload): Promise<Product> {
    const orm = this.ormRepository.create({
      ...payload,
      isActive: true,
    });
    const saved = await this.ormRepository.save(orm);
    return ProductMapper.toDomain(saved);
  }

  async update(id: string, payload: UpdateProductPayload): Promise<Product> {
    await this.ormRepository.update(id, payload);
    return this.findById(id);
  }

  async delete(id: string): Promise<void> {
    await this.ormRepository.delete(id);
  }
}
```

---

## Paso 7: Commands

```typescript
// application/commands/product/create-product.command.ts

import { Command } from '@nestjs/cqrs';

export class CreateProductCommand extends Command {
  constructor(
    public readonly dto: {
      name: string;
      description?: string;
      price: number;
      stock: number;
      categoryId?: string;
    },
  ) {
    super();
  }
}

// application/commands/product/update-product.command.ts

import { Command } from '@nestjs/cqrs';

export class UpdateProductCommand extends Command {
  constructor(
    public readonly id: string,
    public readonly dto: {
      name?: string;
      description?: string;
      price?: number;
      stock?: number;
      categoryId?: string;
      isActive?: boolean;
    },
  ) {
    super();
  }
}

// application/commands/product/delete-product.command.ts

import { Command } from '@nestjs/cqrs';

export class DeleteProductCommand extends Command {
  constructor(
    public readonly id: string,
  ) {
    super();
  }
}
```

---

## Paso 8: Command Handlers

```typescript
// application/commands/product/create-product.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { CreateProductCommand } from './create-product.command';
import { ProductRepositoryPort } from '@core/ports/output/persistence/product.repository.port';

@CommandHandler(CreateProductCommand)
export class CreateProductHandler implements ICommandHandler<CreateProductCommand> {
  constructor(
    @Inject(ProductRepositoryPort)
    private readonly productRepository: ProductRepositoryPort,
  ) {}

  async execute(command: CreateProductCommand): Promise<Product> {
    return this.productRepository.create(command.dto);
  }
}

// application/commands/product/update-product.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { UpdateProductCommand } from './update-product.command';
import { ProductRepositoryPort } from '@core/ports/output/persistence/product.repository.port';

@CommandHandler(UpdateProductCommand)
export class UpdateProductHandler implements ICommandHandler<UpdateProductCommand> {
  constructor(
    @Inject(ProductRepositoryPort)
    private readonly productRepository: ProductRepositoryPort,
  ) {}

  async execute(command: UpdateProductCommand): Promise<Product> {
    const product = await this.productRepository.findById(command.id);
    if (!product) {
      throw new Error('Product not found');
    }
    return this.productRepository.update(command.id, command.dto);
  }
}

// application/commands/product/delete-product.handler.ts

import { CommandHandler, ICommandHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { DeleteProductCommand } from './delete-product.command';
import { ProductRepositoryPort } from '@core/ports/output/persistence/product.repository.port';

@CommandHandler(DeleteProductCommand)
export class DeleteProductHandler implements ICommandHandler<DeleteProductCommand> {
  constructor(
    @Inject(ProductRepositoryPort)
    private readonly productRepository: ProductRepositoryPort,
  ) {}

  async execute(command: DeleteProductCommand): Promise<void> {
    const product = await this.productRepository.findById(command.id);
    if (!product) {
      throw new Error('Product not found');
    }
    await this.productRepository.delete(command.id);
  }
}
```

---

## Paso 9: Queries

```typescript
// application/queries/product/get-product-by-id.query.ts

import { Query } from '@nestjs/cqrs';

export class GetProductByIdQuery extends Query {
  constructor(
    public readonly id: string,
  ) {
    super();
  }
}

// application/queries/product/get-products-paginated.query.ts

import { Query } from '@nestjs/cqrs';
import { ProductFilters } from '@core/ports/output/persistence/product.repository.port';

export class GetProductsPaginatedQuery extends Query {
  constructor(
    public readonly page: number = 1,
    public readonly pageSize: number = 10,
    public readonly filters?: ProductFilters,
  ) {
    super();
  }
}
```

---

## Paso 10: Query Handlers

```typescript
// application/queries/product/get-product-by-id.handler.ts

import { QueryHandler, IQueryHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { GetProductByIdQuery } from './get-product-by-id.query';
import { ProductRepositoryPort } from '@core/ports/output/persistence/product.repository.port';

@QueryHandler(GetProductByIdQuery)
export class GetProductByIdQueryHandler implements IQueryHandler<GetProductByIdQuery> {
  constructor(
    @Inject(ProductRepositoryPort)
    private readonly productRepository: ProductRepositoryPort,
  ) {}

  async execute(query: GetProductByIdQuery): Promise<Product | null> {
    return this.productRepository.findById(query.id);
  }
}

// application/queries/product/get-products-paginated.handler.ts

import { QueryHandler, IQueryHandler } from '@nestjs/cqrs';
import { Inject } from '@nestjs/common';
import { GetProductsPaginatedQuery } from './get-products-paginated.query';
import { ProductRepositoryPort } from '@core/ports/output/persistence/product.repository.port';

@QueryHandler(GetProductsPaginatedQuery)
export class GetProductsPaginatedQueryHandler implements IQueryHandler<GetProductsPaginatedQuery> {
  constructor(
    @Inject(ProductRepositoryPort)
    private readonly productRepository: ProductRepositoryPort,
  ) {}

  async execute(query: GetProductsPaginatedQuery): Promise<{ items: Product[]; total: number }> {
    return this.productRepository.findAllPaginated(
      query.page,
      query.pageSize,
      query.filters,
    );
  }
}
```

---

## Paso 11: DTOs

```typescript
// adapters/primary/http/dto/request/create-product.dto.ts

import { IsString, IsNumber, IsOptional, Min, MaxLength } from 'class-validator';

export class CreateProductDto {
  @IsString()
  @MaxLength(100)
  name: string;

  @IsString()
  @IsOptional()
  @MaxLength(500)
  description?: string;

  @IsNumber()
  @Min(0)
  price: number;

  @IsNumber()
  @Min(0)
  stock: number;

  @IsString()
  @IsOptional()
  categoryId?: string;
}

// adapters/primary/http/dto/request/update-product.dto.ts

import { PartialType } from '@nestjs/mapped-types';
import { CreateProductDto } from './create-product.dto';

export class UpdateProductDto extends PartialType(CreateProductDto) {}

// adapters/primary/http/dto/response/product-response.dto.ts

import { Product } from '@core/domain/entities/product.entity';

export class ProductResponseDto {
  id: string;
  name: string;
  description: string;
  price: number;
  stock: number;
  categoryId: string;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;

  static fromEntity(entity: Product): ProductResponseDto {
    return {
      id: entity.id,
      name: entity.name,
      description: entity.description,
      price: entity.price,
      stock: entity.stock,
      categoryId: entity.categoryId,
      isActive: entity.isActive,
      createdAt: entity.createdAt,
      updatedAt: entity.updatedAt,
    };
  }
}

// adapters/primary/http/dto/response/product-list-response.dto.ts

import { ProductResponseDto } from './product-response.dto';

export class ProductListResponseDto {
  items: ProductResponseDto[];
  total: number;
  page: number;
  pageSize: number;
  totalPages: number;

  static fromResult(result: { items: Product[]; total: number }, page: number, pageSize: number): ProductListResponseDto {
    return {
      items: result.items.map(ProductResponseDto.fromEntity),
      total: result.total,
      page,
      pageSize,
      totalPages: Math.ceil(result.total / pageSize),
    };
  }
}
```

---

## Paso 12: Controlador

```typescript
// adapters/primary/http/controllers/product.controller.ts

import { Controller, Post, Get, Put, Delete, Body, Param, Query, HttpCode, HttpStatus } from '@nestjs/common';
import { CommandBus, QueryBus } from '@nestjs/cqrs';
import { CreateProductCommand } from '@application/commands/product/create-product.command';
import { UpdateProductCommand } from '@application/commands/product/update-product.command';
import { DeleteProductCommand } from '@application/commands/product/delete-product.command';
import { GetProductByIdQuery } from '@application/queries/product/get-product-by-id.query';
import { GetProductsPaginatedQuery } from '@application/queries/product/get-products-paginated.query';
import { CreateProductDto } from '@adapters/primary/http/dto/request/create-product.dto';
import { UpdateProductDto } from '@adapters/primary/http/dto/request/update-product.dto';
import { ProductResponseDto } from '@adapters/primary/http/dto/response/product-response.dto';
import { ProductListResponseDto } from '@adapters/primary/http/dto/response/product-list-response.dto';

@Controller('products')
export class ProductsController {
  constructor(
    private readonly commandBus: CommandBus,
    private readonly queryBus: QueryBus,
  ) {}

  @Post()
  @HttpCode(HttpStatus.CREATED)
  async createProduct(@Body() dto: CreateProductDto): Promise<ProductResponseDto> {
    const product = await this.commandBus.execute(new CreateProductCommand(dto));
    return ProductResponseDto.fromEntity(product);
  }

  @Get(':id')
  async getProductById(@Param('id') id: string): Promise<ProductResponseDto | null> {
    const product = await this.queryBus.execute(new GetProductByIdQuery(id));
    return product ? ProductResponseDto.fromEntity(product) : null;
  }

  @Get()
  async getProductsPaginated(
    @Query('page') page: number = 1,
    @Query('pageSize') pageSize: number = 10,
    @Query('categoryId') categoryId?: string,
    @Query('search') search?: string,
  ): Promise<ProductListResponseDto> {
    const result = await this.queryBus.execute(
      new GetProductsPaginatedQuery(page, pageSize, { categoryId, search }),
    );
    return ProductListResponseDto.fromResult(result, page, pageSize);
  }

  @Put(':id')
  async updateProduct(
    @Param('id') id: string,
    @Body() dto: UpdateProductDto,
  ): Promise<ProductResponseDto> {
    const product = await this.commandBus.execute(new UpdateProductCommand(id, dto));
    return ProductResponseDto.fromEntity(product);
  }

  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  async deleteProduct(@Param('id') id: string): Promise<void> {
    await this.commandBus.execute(new DeleteProductCommand(id));
  }
}
```

---

## Paso 13: Módulo NestJS

```typescript
// modules/product/product.module.ts

import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { CqrsModule } from '@nestjs/cqrs';
import { ProductsController } from '@adapters/primary/http/controllers/product.controller';
import { ProductOrmEntity } from '@adapters/secondary/persistence/typeorm/entities/product.orm-entity';
import { ProductRepository } from '@adapters/secondary/persistence/typeorm/repositories/product.repository';
import { ProductRepositoryPort } from '@core/ports/output/persistence/product.repository.port';

// Command Handlers
import { CreateProductHandler } from '@application/commands/product/create-product.handler';
import { UpdateProductHandler } from '@application/commands/product/update-product.handler';
import { DeleteProductHandler } from '@application/commands/product/delete-product.handler';

// Query Handlers
import { GetProductByIdQueryHandler } from '@application/queries/product/get-product-by-id.handler';
import { GetProductsPaginatedQueryHandler } from '@application/queries/product/get-products-paginated.handler';

const CommandHandlers = [
  CreateProductHandler,
  UpdateProductHandler,
  DeleteProductHandler,
];

const QueryHandlers = [
  GetProductByIdQueryHandler,
  GetProductsPaginatedQueryHandler,
];

@Module({
  imports: [
    CqrsModule,
    TypeOrmModule.forFeature([ProductOrmEntity]),
  ],
  controllers: [ProductsController],
  providers: [
    ProductRepository,
    ...CommandHandlers,
    ...QueryHandlers,
  ],
  exports: [ProductRepositoryPort],
})
export class ProductsModule {}
```

---

## Paso 14: Registrar en AppModule

```typescript
// modules/app/app.module.ts

import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { CqrsModule } from '@nestjs/cqrs';
import { UsersModule } from '@modules/users/users.module';
import { ProductsModule } from '@modules/product/products.module';
import { HealthModule } from '@modules/health/health.module';

@Module({
  imports: [
    TypeOrmModule.forRoot({ /* config */ }),
    CqrsModule,
    UsersModule,
    ProductsModule,
    HealthModule,
  ],
})
export class AppModule {}
```

---

## Resumen de Archivos a Crear

| Tipo | Cantidad | Ubicación |
|------|----------|-----------|
| Entity (Domain) | 1 | `core/domain/entities/` |
| Puerto (Interface) | 1 | `core/ports/output/persistence/` |
| Entity ORM | 1 | `adapters/secondary/persistence/typeorm/entities/` |
| Mapper | 1 | `adapters/secondary/persistence/typeorm/mappers/` |
| Repository | 1 | `adapters/secondary/persistence/typeorm/repositories/` |
| Commands | 3 | `application/commands/[module]/` |
| Command Handlers | 3 | `application/commands/[module]/` |
| Queries | 2 | `application/queries/[module]/` |
| Query Handlers | 2 | `application/queries/[module]/` |
| DTOs Request | 2 | `adapters/primary/http/dto/request/` |
| DTOs Response | 2 | `adapters/primary/http/dto/response/` |
| Controller | 1 | `adapters/primary/http/controllers/` |
| Module | 1 | `modules/[module]/` |

**Total: 20 archivos por módulo**

---

## Siguiente Paso

Ver **[TypeORM Entities](./typeorm-entities.md)** para detalles de configuración de entidades.

---

*Guía basada en el proceso de creación de módulos del boilerplate*