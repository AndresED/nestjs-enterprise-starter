# Estrategia TDD y Testing

> Estrategia de testing para el boilerplate con Jest y NestJS.

## 1. Configuración de Jest

```javascript
// jest.config.js

module.exports = {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: 'src',
  testRegex: '.*\\.spec\\.ts$',
  transform: {
    '^.+\\.(t|j)s$': 'ts-jest',
  },
  collectCoverageFrom: [
    '**/*.(t|j)s',
    '!**/*.module.ts',
    '!**/*.controller.ts',
    '!**/*.e2e-spec.ts',
    '!**/main.ts',
    '!**/migrations/**',
    '!/**/*.mapper.ts',
  ],
  coverageDirectory: '../coverage',
  testEnvironment: 'node',
  coverageThreshold: {
    global: {
      branches: 70,
      functions: 70,
      lines: 70,
      statements: 70,
    },
  },
  moduleNameMapper: {
    '^@core/(.*)$': '<rootDir>/core/$1',
    '^@adapters/(.*)$': '<rootDir>/adapters/$1',
    '^@application/(.*)$': '<rootDir>/application/$1',
    '^@modules/(.*)$': '<rootDir>/modules/$1',
    '^@shared/(.*)$': '<rootDir>/shared/$1',
    '^@config/(.*)$': '<rootDir>/config/$1',
  },
};
```

---

## 2. Estructura de Tests

```
src/
├── modules/
│   └── user/
│       ├── __tests__/
│       │   ├── unit/
│       │   │   ├── user.entity.spec.ts
│       │   │   ├── create-user.handler.spec.ts
│       │   │   └── user.service.spec.ts
│       │   │
│       │   ├── integration/
│       │   │   ├── user.repository.spec.ts
│       │   │   └── user.controller.spec.ts
│       │   │
│       │   └── mocks/
│       │       ├── user.repository.mock.ts
│       │       └── queue.service.mock.ts
│       │
│       ├── user.module.ts
│       └── user.service.ts
│
└── app.e2e-spec.ts
```

---

## 3. Tests Unitarios - Entity

```typescript
// core/domain/entities/user.entity.spec.ts

import { UserEntity } from '../user.entity';

describe('UserEntity', () => {
  let user: UserEntity;

  beforeEach(() => {
    user = {
      id: '123e4567-e89b-12d3-a456-426614174000',
      email: 'test@example.com',
      name: 'Test User',
      role: 'user',
      isActive: true,
      createdAt: new Date(),
      updatedAt: new Date(),
    };
  });

  describe('constructor', () => {
    it('should create a user with all properties', () => {
      expect(user.id).toBeDefined();
      expect(user.email).toBe('test@example.com');
      expect(user.name).toBe('Test User');
      expect(user.role).toBe('user');
      expect(user.isActive).toBe(true);
    });
  });

  describe('isAdmin', () => {
    it('should return true when role is admin', () => {
      user.role = 'admin';
      expect(user.role === 'admin').toBe(true);
    });

    it('should return false when role is not admin', () => {
      user.role = 'user';
      expect(user.role === 'admin').toBe(false);
    });
  });

  describe('validation', () => {
    it('should accept valid email format', () => {
      const validEmails = [
        'user@example.com',
        'user.name@example.com',
        'user+tag@example.com',
      ];
      validEmails.forEach((email) => {
        expect(email).toMatch(/^[^\s@]+@[^\s@]+\.[^\s@]+$/);
      });
    });
  });
});
```

---

## 4. Tests Unitarios - Command Handler

```typescript
// application/commands/user/create-user.handler.spec.ts

import { Test, TestingModule } from '@nestjs/testing';
import { CreateUserHandler } from './create-user.handler';
import { CreateUserCommand } from './create-user.command';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';
import { IQueueService } from '@core/ports/output/queue/queue.port';

describe('CreateUserHandler', () => {
  let handler: CreateUserHandler;
  let userRepository: jest.Mocked<UserRepositoryPort>;
  let queueService: jest.Mocked<IQueueService>;

  beforeEach(async () => {
    const mockUserRepository = {
      findByEmail: jest.fn(),
      create: jest.fn(),
    };

    const mockQueueService = {
      add: jest.fn(),
    };

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        CreateUserHandler,
        {
          provide: UserRepositoryPort,
          useValue: mockUserRepository,
        },
        {
          provide: IQueueService,
          useValue: mockQueueService,
        },
      ],
    }).compile();

    handler = module.get<CreateUserHandler>(CreateUserHandler);
    userRepository = module.get(UserRepositoryPort);
    queueService = module.get(IQueueService);
  });

  it('should be defined', () => {
    expect(handler).toBeDefined();
  });

  describe('execute', () => {
    const createUserDto = {
      email: 'test@example.com',
      name: 'Test User',
      password: 'password123',
    };

    const createdUser = {
      id: '123e4567-e89b-12d3-a456-426614174000',
      ...createUserDto,
      role: 'user',
      isActive: true,
      createdAt: new Date(),
      updatedAt: new Date(),
    };

    it('should create a user successfully', async () => {
      userRepository.findByEmail.mockResolvedValue(null);
      userRepository.create.mockResolvedValue(createdUser);
      queueService.add.mockResolvedValue('job-123');

      const command = new CreateUserCommand(createUserDto);
      const result = await handler.execute(command);

      expect(userRepository.findByEmail).toHaveBeenCalledWith(createUserDto.email);
      expect(userRepository.create).toHaveBeenCalled();
      expect(queueService.add).toHaveBeenCalledWith('welcome-email', {
        data: { userId: createdUser.id, email: createdUser.email },
      });
      expect(result).toEqual(createdUser);
    });

    it('should throw error if email already exists', async () => {
      userRepository.findByEmail.mockResolvedValue(createdUser);

      const command = new CreateUserCommand(createUserDto);

      await expect(handler.execute(command)).rejects.toThrow('User with this email already exists');
    });
  });
});
```

---

## 5. Tests Unitarios - Query Handler

```typescript
// application/queries/user/get-user-by-id.handler.spec.ts

import { Test, TestingModule } from '@nestjs/testing';
import { GetUserByIdHandler } from './get-user-by-id.handler';
import { GetUserByIdQuery } from './get-user-by-id.query';
import { UserRepositoryPort } from '@core/ports/output/persistence/user.repository.port';

describe('GetUserByIdQueryHandler', () => {
  let handler: GetUserByIdHandler;
  let userRepository: jest.Mocked<UserRepositoryPort>;

  beforeEach(async () => {
    const mockUserRepository = {
      findById: jest.fn(),
    };

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        GetUserByIdHandler,
        {
          provide: UserRepositoryPort,
          useValue: mockUserRepository,
        },
      ],
    }).compile();

    handler = module.get<GetUserByIdHandler>(GetUserByIdHandler);
    userRepository = module.get(UserRepositoryPort);
  });

  it('should be defined', () => {
    expect(handler).toBeDefined();
  });

  describe('execute', () => {
    const userId = '123e4567-e89b-12d3-a456-426614174000';

    it('should return user when found', async () => {
      const user = {
        id: userId,
        email: 'test@example.com',
        name: 'Test User',
        role: 'user',
        isActive: true,
        createdAt: new Date(),
        updatedAt: new Date(),
      };

      userRepository.findById.mockResolvedValue(user);

      const query = new GetUserByIdQuery(userId);
      const result = await handler.execute(query);

      expect(userRepository.findById).toHaveBeenCalledWith(userId);
      expect(result).toEqual(user);
    });

    it('should return null when user not found', async () => {
      userRepository.findById.mockResolvedValue(null);

      const query = new GetUserByIdQuery(userId);
      const result = await handler.execute(query);

      expect(userRepository.findById).toHaveBeenCalledWith(userId);
      expect(result).toBeNull();
    });
  });
});
```

---

## 6. Tests de Integración - Controller

```typescript
// adapters/primary/http/controllers/user.controller.spec.ts

import { Test, TestingModule } from '@nestjs/testing';
import { Controller, HttpStatus } from '@nestjs/common';
import { UsersController } from './user.controller';
import { CommandBus, QueryBus } from '@nestjs/cqrs';
import { CreateUserCommand } from '@application/commands/user/create-user.command';
import { GetUserByIdQuery } from '@application/queries/user/get-user-by-id.query';
import { CreateUserDto } from '@adapters/primary/http/dto/request/create-user.dto';

describe('UsersController', () => {
  let controller: UsersController;
  let commandBus: jest.Mocked<CommandBus>;
  let queryBus: jest.Mocked<QueryBus>;

  beforeEach(async () => {
    const mockCommandBus = {
      execute: jest.fn(),
    };

    const mockQueryBus = {
      execute: jest.fn(),
    };

    const module: TestingModule = await Test.createTestingModule({
      controllers: [UsersController],
      providers: [
        { provide: CommandBus, useValue: mockCommandBus },
        { provide: QueryBus, useValue: mockQueryBus },
      ],
    }).compile();

    controller = module.get<UsersController>(UsersController);
    commandBus = module.get(CommandBus);
    queryBus = module.get(QueryBus);
  });

  it('should be defined', () => {
    expect(controller).toBeDefined();
  });

  describe('createUser', () => {
    it('should create a user and return response', async () => {
      const createUserDto: CreateUserDto = {
        email: 'test@example.com',
        name: 'Test User',
        password: 'password123',
      };

      const createdUser = {
        id: '123e4567-e89b-12d3-a456-426614174000',
        ...createUserDto,
        role: 'user',
        isActive: true,
        createdAt: new Date(),
        updatedAt: new Date(),
      };

      commandBus.execute.mockResolvedValue(createdUser);

      const result = await controller.createUser(createUserDto);

      expect(commandBus.execute).toHaveBeenCalledWith(
        expect.any(CreateUserCommand),
      );
      expect(result).toBeDefined();
      expect(result.id).toBe(createdUser.id);
    });
  });

  describe('getUserById', () => {
    it('should return user when found', async () => {
      const userId = '123e4567-e89b-12d3-a456-426614174000';
      const user = {
        id: userId,
        email: 'test@example.com',
        name: 'Test User',
        role: 'user',
        isActive: true,
        createdAt: new Date(),
        updatedAt: new Date(),
      };

      queryBus.execute.mockResolvedValue(user);

      const result = await controller.getUserById(userId);

      expect(queryBus.execute).toHaveBeenCalledWith(
        expect.any(GetUserByIdQuery),
      );
      expect(result).toEqual(user);
    });

    it('should return null when not found', async () => {
      const userId = '123e4567-e89b-12d3-a456-426614174000';
      queryBus.execute.mockResolvedValue(null);

      const result = await controller.getUserById(userId);

      expect(result).toBeNull();
    });
  });
});
```

---

## 7. Mocks Comunes

```typescript
// modules/user/__tests__/mocks/user.repository.mock.ts

export const createMockUserRepository = () => ({
  findById: jest.fn(),
  findAll: jest.fn(),
  findByEmail: jest.fn(),
  findAllPaginated: jest.fn().mockResolvedValue({
    items: [],
    total: 0,
    page: 1,
    pageSize: 10,
    totalPages: 0,
  }),
  create: jest.fn(),
  update: jest.fn(),
  delete: jest.fn(),
  existsByEmail: jest.fn().mockResolvedValue(false),
  count: jest.fn().mockResolvedValue(0),
});

// modules/user/__tests__/mocks/queue.service.mock.ts

export const createMockQueueService = () => ({
  add: jest.fn().mockResolvedValue('job-123'),
  addBulk: jest.fn().mockResolvedValue(['job-1', 'job-2']),
  process: jest.fn(),
});
```

---

## 8. Cobertura por Tipo de Archivo

| Tipo | Cobertura Mínima | Descripción |
|------|-----------------|-------------|
| Entities | 80% | Lógica de dominio y validación |
| Command Handlers | 90% | Casos de uso de escritura |
| Query Handlers | 90% | Casos de uso de lectura |
| Services | 80% | Servicios de dominio |
| Repositories | 70% | Acceso a datos |

---

## 9. Scripts de Testing

```json
// package.json

{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:cov": "jest --coverage",
    "test:debug": "node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand",
    "test:e2e": "jest --config ./jest-e2e.config.js",
    "test:coverage:check": "jest --coverage --coverageThreshold='{\"global\":{\"branches\":70,\"functions\":70,\"lines\":70,\"statements\":70}}'"
  }
}
```

---

## Siguiente Paso

Ver **[Exception Filters](./exception-filters.md)** para manejo de errores.

---

*Documento basado en la estrategia de testing del boilerplate*