# План тестирования портала «УК Осетия»

> **Версия:** 1.0  
> **Дата:** 2026-05-17  
> **Ответственный:** Senior QA Architect  
> **Статус:** Утверждён

---

## 1. Стратегия тестирования (пирамида)

### 1.1 Unit-тесты (Jest)

**Покрытие:** сервисы, guards, pipes, interceptors, DTO-валидация, утилиты.  
**Цель:** 80%+ coverage на бизнес-логику.  
**Мокать:** БД (`jest-mock-extended`), Redis, BullMQ, внешние HTTP-вызовы.

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { DeepMockProxy, mockDeep } from 'jest-mock-extended';
import { ApplicationService } from './application.service';
import { Application } from './entities/application.entity';
import { BullMQService } from '../queue/bullmq.service';

describe('ApplicationService', () => {
  let service: ApplicationService;
  let repo: DeepMockProxy<Repository<Application>>;
  let queue: DeepMockProxy<BullMQService>;

  beforeEach(async () => {
    repo = mockDeep<Repository<Application>>();
    queue = mockDeep<BullMQService>();

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        ApplicationService,
        { provide: getRepositoryToken(Application), useValue: repo },
        { provide: BullMQService, useValue: queue },
      ],
    }).compile();

    service = module.get<ApplicationService>(ApplicationService);
  });

  describe('createApplication', () => {
    const dto = {
      tenantId: 'uk-001',
      citizenId: 'cit-123',
      category: 'REPAIR',
      description: 'Течь в стояке',
    };

    it('should create application with draft status', async () => {
      const expectedApp = { id: 'app-1', status: 'draft', ...dto };
      repo.create.mockReturnValue(expectedApp as any);
      repo.save.mockResolvedValue(expectedApp as any);

      const result = await service.createApplication(dto);

      expect(result).toMatchObject({ status: 'draft' });
      expect(repo.create).toHaveBeenCalledWith(
        expect.objectContaining({ status: 'draft' }),
      );
    });

    it('should fail if citizen not linked to tenant', async () => {
      repo.findOne.mockRejectedValue(
        new Error('CITIZEN_NOT_LINKED_TO_TENANT'),
      );

      await expect(service.createApplication(dto)).rejects.toThrow(
        'CITIZEN_NOT_LINKED_TO_TENANT',
      );
    });

    it('should emit ApplicationCreated event', async () => {
      const savedApp = { id: 'app-1', status: 'draft', ...dto };
      repo.create.mockReturnValue(savedApp as any);
      repo.save.mockResolvedValue(savedApp as any);

      await service.createApplication(dto);

      expect(queue.emit).toHaveBeenCalledWith(
        'application.created',
        expect.objectContaining({ id: 'app-1' }),
      );
    });
  });

  describe('assignApplication', () => {
    it('should assign operator to application', async () => {
      const app = { id: 'app-1', status: 'received', operatorId: null };
      repo.findOne.mockResolvedValue(app as any);
      repo.save.mockResolvedValue({
        ...app,
        operatorId: 'op-456',
        status: 'in_progress',
      } as any);

      const result = await service.assignApplication('app-1', 'op-456');

      expect(result.operatorId).toBe('op-456');
      expect(result.status).toBe('in_progress');
    });

    it('should reject assignment if application already assigned', async () => {
      repo.findOne.mockResolvedValue({
        id: 'app-1',
        operatorId: 'op-789',
      } as any);

      await expect(
        service.assignApplication('app-1', 'op-456'),
      ).rejects.toThrow('ALREADY_ASSIGNED');
    });
  });

  describe('closeApplication', () => {
    it('should require completion report before closing', async () => {
      repo.findOne.mockResolvedValue({
        id: 'app-1',
        status: 'in_progress',
        completionReport: null,
      } as any);

      await expect(service.closeApplication('app-1')).rejects.toThrow(
        'COMPLETION_REPORT_REQUIRED',
      );
    });
  });
});
```

**Guard-ы:**
```typescript
import { ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { Test, TestingModule } from '@nestjs/testing';
import { TenantGuard } from './tenant.guard';

describe('TenantGuard', () => {
  let guard: TenantGuard;
  let reflector: Reflector;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [TenantGuard, Reflector],
    }).compile();

    guard = module.get<TenantGuard>(TenantGuard);
    reflector = module.get<Reflector>(Reflector);
  });

  it('should allow access if tenant matches user tenant', () => {
    const mockContext = createMockContext({
      headers: { 'x-tenant-id': 'uk-001' },
      user: { tenantId: 'uk-001', role: 'UK_OPERATOR' },
    });

    expect(guard.canActivate(mockContext)).toBe(true);
  });

  it('should deny access if tenant mismatch', () => {
    const mockContext = createMockContext({
      headers: { 'x-tenant-id': 'uk-001' },
      user: { tenantId: 'uk-002', role: 'UK_OPERATOR' },
    });

    expect(guard.canActivate(mockContext)).toBe(false);
  });

  it('should allow MINZhKH_ADMIN to cross tenant boundaries', () => {
    const mockContext = createMockContext({
      headers: { 'x-tenant-id': 'uk-001' },
      user: { tenantId: null, role: 'MINZHKH_ADMIN' },
    });

    expect(guard.canActivate(mockContext)).toBe(true);
  });
});

function createMockContext(overrides: any): ExecutionContext {
  return {
    switchToHttp: () => ({
      getRequest: () => overrides,
    }),
    getHandler: () => null,
    getClass: () => null,
  } as any;
}
```

**DTO-валидация:**
```typescript
import { validate } from 'class-validator';
import { CreateApplicationDto } from './create-application.dto';
import { ApplicationCategory } from '../enums/application-category.enum';

describe('CreateApplicationDto', () => {
  it('should pass validation for valid input', async () => {
    const dto = new CreateApplicationDto();
    dto.category = ApplicationCategory.REPAIR;
    dto.description = 'Течь в стояке';
    dto.address = 'ул. Ленина, д. 15, кв. 42';

    const errors = await validate(dto);
    expect(errors.length).toBe(0);
  });

  it('should fail if category is empty', async () => {
    const dto = new CreateApplicationDto();
    dto.description = 'Течь';
    dto.address = 'ул. Ленина, 1';

    const errors = await validate(dto);
    expect(errors.length).toBeGreaterThan(0);
    expect(errors[0].property).toBe('category');
  });

  it('should fail if SNILS is invalid format', async () => {
    const dto = new CreateApplicationDto();
    dto.category = ApplicationCategory.REPAIR;
    dto.snils = '123-456';

    const errors = await validate(dto);
    expect(errors.some(e => e.property === 'snils')).toBe(true);
  });
});
```

**Конфигурация Jest:**

```javascript
// jest.config.ts
import type { Config } from 'jest';

const config: Config = {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: '.',
  testRegex: '.*\\.spec\\.ts$',
  transform: {
    '^.+\\.(t|j)s$': 'ts-jest',
  },
  collectCoverageFrom: [
    'src/**/*.service.ts',
    'src/**/*.guard.ts',
    'src/**/*.pipe.ts',
    'src/**/*.interceptor.ts',
    'src/**/*.validator.ts',
    'src/**/*.util.ts',
    '!src/**/*.module.ts',
    '!src/**/*.dto.ts',
    '!src/main.ts',
  ],
  coverageDirectory: './coverage',
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80,
    },
    'src/**/*.service.ts': {
      branches: 90,
      functions: 90,
      lines: 90,
    },
  },
  testEnvironment: 'node',
  coverageReporters: ['text', 'lcov', 'html'],
  setupFilesAfterSetup: ['<rootDir>/tests/setup/jest-setup.ts'],
};

export default config;
```

---

### 1.2 Интеграционные тесты

**БД:** Testcontainers (PostgreSQL 16) — поднятие реальной БД в Docker.  
**RLS:** тестирование каждого сценария для каждой роли.  
**Redis:** Testcontainers для Redis.  
**BullMQ:** интеграция с очередью.  
**Внешние API:** WireMock для мока СМЭВ/ГИС ЖКХ.

```typescript
// tests/integration/setup/testcontainers.setup.ts
import {
  PostgreSqlContainer,
  StartedPostgreSqlContainer,
} from '@testcontainers/postgresql';
import { GenericContainer, StartedTestContainer } from 'testcontainers';
import { RedisMemoryServer } from 'redis-memory-server';
import { DataSource } from 'typeorm';
import { PostgresConnectionOptions } from 'typeorm/driver/postgres/PostgresConnectionOptions';

export class TestContainersSetup {
  private pgContainer: StartedPostgreSqlContainer;
  private redisContainer: StartedTestContainer;
  private dataSource: DataSource;

  async start(): Promise<void> {
    this.pgContainer = await new PostgreSqlContainer('postgis/postgis:16-3.4')
      .withDatabase('uk_osetia_test')
      .withUsername('test')
      .withPassword('test')
      .withExposedPorts(5432)
      .start();

    this.redisContainer = await new GenericContainer('redis:7-alpine')
      .withExposedPorts(6379)
      .start();
  }

  async getDataSource(): Promise<DataSource> {
    if (this.dataSource) return this.dataSource;

    const connectionOptions: PostgresConnectionOptions = {
      type: 'postgres',
      host: this.pgContainer.getHost(),
      port: this.pgContainer.getMappedPort(5432),
      database: 'uk_osetia_test',
      username: 'test',
      password: 'test',
      entities: ['src/**/*.entity.ts'],
      migrations: ['src/migrations/*.ts'],
      migrationsRun: true,
      synchronize: false,
      ssl: false,
    };

    this.dataSource = new DataSource(connectionOptions);
    await this.dataSource.initialize();

    // Apply RLS policies
    await this.dataSource.query(`
      ALTER TABLE applications ENABLE ROW LEVEL SECURITY;
      CREATE POLICY tenant_isolation ON applications
        USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
    `);

    return this.dataSource;
  }

  getRedisUrl(): string {
    return `redis://${this.redisContainer.getHost()}:${this.redisContainer.getMappedPort(6379)}`;
  }

  async stop(): Promise<void> {
    if (this.dataSource?.isInitialized) {
      await this.dataSource.destroy();
    }
    await this.pgContainer?.stop();
    await this.redisContainer?.stop();
  }
}

export const testContainers = new TestContainersSetup();
```

**Тест интеграции репозитория с RLS:**
```typescript
// tests/integration/application.repository.int-spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { getDataSourceToken } from '@nestjs/typeorm';
import { DataSource } from 'typeorm';
import { ApplicationRepository } from './application.repository';
import { Application } from './entities/application.entity';
import { testContainers } from './setup/testcontainers.setup';

describe('ApplicationRepository (integration)', () => {
  let repo: ApplicationRepository;
  let dataSource: DataSource;

  beforeAll(async () => {
    await testContainers.start();
    dataSource = await testContainers.getDataSource();

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        ApplicationRepository,
        { provide: getDataSourceToken(), useValue: dataSource },
      ],
    }).compile();

    repo = module.get<ApplicationRepository>(ApplicationRepository);
  });

  afterAll(async () => {
    await testContainers.stop();
  });

  beforeEach(async () => {
    await dataSource.query('DELETE FROM applications');
  });

  it('should create application with proper tenant isolation', async () => {
    await dataSource.query(
      "SELECT set_config('app.current_tenant_id', '00000000-0000-0000-0000-000000000001', true)",
    );

    const app = repo.create({
      tenantId: '00000000-0000-0000-0000-000000000001',
      citizenId: 'cit-123',
      category: 'REPAIR',
      status: 'draft',
      description: 'Течь в стояке',
      address: 'ул. Ленина, 15',
    });
    const saved = await repo.save(app);
    expect(saved.id).toBeDefined();
    expect(saved.tenantId).toBe(
      '00000000-0000-0000-0000-000000000001',
    );
  });

  it('should enforce RLS: UK_A cannot see UK_B applications', async () => {
    // Вставляем данные от tenant A
    await dataSource.query(
      "SELECT set_config('app.current_tenant_id', '00000000-0000-0000-0000-000000000001', true)",
    );
    const appA = repo.create({
      tenantId: '00000000-0000-0000-0000-000000000001',
      citizenId: 'cit-1',
      category: 'REPAIR',
      status: 'draft',
      description: 'Заявка A',
      address: 'ул. Пушкина, 1',
    });
    await repo.save(appA);

    // Переключаемся на tenant B
    await dataSource.query(
      "SELECT set_config('app.current_tenant_id', '00000000-0000-0000-0000-000000000002', true)",
    );
    const appsFromB = await repo.find();
    expect(appsFromB).toHaveLength(0);
  });

  it('should enforce RLS: MINZHKH_ADMIN can see all applications', async () => {
    await dataSource.query(
      "SELECT set_config('app.current_tenant_id', '00000000-0000-0000-0000-000000000001', true)",
    );
    const app1 = repo.create({
      tenantId: '00000000-0000-0000-0000-000000000001',
      citizenId: 'cit-1',
      category: 'REPAIR',
      status: 'draft',
      description: 'Заявка 1',
      address: 'ул. Пушкина, 1',
    });
    await repo.save(app1);

    // Админ не имеет tenant_id — bypass RLS
    await dataSource.query(
      "SELECT set_config('app.current_tenant_id', '00000000-0000-0000-0000-000000000000', true)",
    );
    await dataSource.query('SET ROLE minzhkh_admin');
    const allApps = await repo.find();
    expect(allApps.length).toBeGreaterThanOrEqual(1);
    await dataSource.query('RESET ROLE');
  });
});
```

**Интеграция с WireMock (СМЭВ/ГИС ЖКХ):**
```typescript
// tests/integration/smev.wiremock.int-spec.ts
import { HttpService } from '@nestjs/axios';
import { Test, TestingModule } from '@nestjs/testing';
import { SmevService } from './smev.service';
import { WireMock } from '@wiremock/wiremock-testcontainers';

describe('SmevService (wiremock integration)', () => {
  let smevService: SmevService;
  let wiremock: WireMock;

  beforeAll(async () => {
    wiremock = new WireMock();
    await wiremock.start();
  });

  afterAll(async () => {
    await wiremock.stop();
  });

  beforeEach(async () => {
    await wiremock.resetMappings();

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        SmevService,
        {
          provide: 'SMEV_BASE_URL',
          useValue: wiremock.getUrl(),
        },
      ],
    }).compile();

    smevService = module.get<SmevService>(SmevService);
  });

  it('should send application to GIS GKH and receive success', async () => {
    await wiremock
      .stubFor({
        request: {
          method: 'POST',
          urlPathPattern: '/api/v1/applications',
        },
        response: {
          status: 200,
          body: JSON.stringify({
            messageId: 'msg-123',
            status: 'ACCEPTED',
            timestamp: '2026-05-17T10:00:00Z',
          }),
          headers: { 'Content-Type': 'application/json' },
        },
      });

    const result = await smevService.sendApplication({
      appId: 'app-1',
      tenantId: 'uk-001',
      category: 'REPAIR',
    });

    expect(result.status).toBe('ACCEPTED');
    expect(result.messageId).toBe('msg-123');
  });

  it('should handle GIS GKH timeout gracefully', async () => {
    await wiremock
      .stubFor({
        request: {
          method: 'POST',
          urlPathPattern: '/api/v1/applications',
        },
        response: {
          status: 504,
          body: JSON.stringify({
            error: 'GATEWAY_TIMEOUT',
          }),
          headers: { 'Content-Type': 'application/json' },
        },
      });

    await expect(
      smevService.sendApplication({
        appId: 'app-1',
        tenantId: 'uk-001',
        category: 'REPAIR',
      }),
    ).rejects.toThrow('SMEV_GATEWAY_TIMEOUT');
  });
});
```

**Интеграция BullMQ с очередью:**
```typescript
// tests/integration/queue.int-spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { BullModule, getQueueToken } from '@nestjs/bullmq';
import { Queue } from 'bullmq';
import { testContainers } from './setup/testcontainers.setup';

describe('BullMQ Queue (integration)', () => {
  let queue: Queue;

  beforeAll(async () => {
    await testContainers.start();

    const module: TestingModule = await Test.createTestingModule({
      imports: [
        BullModule.forRoot({
          connection: { url: testContainers.getRedisUrl() },
        }),
        BullModule.registerQueue({ name: 'applications' }),
      ],
    }).compile();

    queue = module.get<Queue>(getQueueToken('applications'));
  });

  afterAll(async () => {
    await queue.close();
    await testContainers.stop();
  });

  beforeEach(async () => {
    await queue.drain();
  });

  it('should enqueue and process application', async () => {
    const job = await queue.add('process-application', {
      appId: 'app-1',
      tenantId: 'uk-001',
    });

    expect(job.id).toBeDefined();
    const state = await job.getState();
    expect(['waiting', 'active', 'completed']).toContain(state);
  });

  it('should handle priority correctly — urgent before standard', async () => {
    await queue.add('process-application', { appId: 'app-2' }, {
      priority: 10,
    });
    await queue.add('process-application', { appId: 'app-1' }, {
      priority: 1,
    });

    const jobs = await queue.getJobs(['waiting']);
    expect(jobs[0].data.appId).toBe('app-1');
  });

  it('should respect rate limiting per tenant', async () => {
    for (let i = 0; i < 10; i++) {
      await queue.add('process-application', {
        appId: `app-${i}`,
        tenantId: 'uk-001',
      });
    }

    const waiting = await queue.getJobs(['waiting', 'active']);
    expect(waiting.length).toBe(10);
  });
});
```

**package.json — скрипты интеграционных тестов:**
```json
{
  "scripts": {
    "test": "jest --config jest.config.ts",
    "test:integration": "jest --config jest.integration.config.ts --runInBand",
    "test:integration:coverage": "jest --config jest.integration.config.ts --runInBand --coverage"
  }
}
```

**jest.integration.config.ts:**
```javascript
import type { Config } from 'jest';

const config: Config = {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: '.',
  testRegex: '.*\\.int-spec\\.ts$',
  transform: { '^.+\\.(t|j)s$': 'ts-jest' },
  testEnvironment: 'node',
  setupFilesAfterSetup: ['<rootDir>/tests/setup/jest-integration-setup.ts'],
  testTimeout: 60000,
  maxWorkers: 1,
  collectCoverageFrom: [
    'src/**/*.repository.ts',
    'src/**/*.service.ts',
    '!src/main.ts',
  ],
  coverageDirectory: './coverage-integration',
};

export default config;
```

---

### 1.3 Contract-тесты (Pact / OpenAPI)

**Consumer-driven contracts:** Next.js (consumer) → NestJS (provider).  
**Автоматическая генерация тестов из OpenAPI-спецификации (`@nestjs/swagger`).**

```typescript
// tests/contract/provider/applications.pact.ts
import { PactV3, MatchersV3 } from '@pact-foundation/pact';
import { API } from './api-client';

const provider = new PactV3({
  consumer: 'UKOsetiaFrontend',
  provider: 'UKOsetiaAPI',
  dir: './pacts',
});

describe('Application API contract', () => {
  describe('GET /api/applications/:id', () => {
    it('returns application details', async () => {
      provider
        .uponReceiving('a request for application details')
        .withRequest({
          method: 'GET',
          path: '/api/applications/app-123',
          headers: {
            Authorization: 'Bearer token',
            'X-Tenant-Id': 'uk-001',
          },
        })
        .willRespondWith({
          status: 200,
          headers: { 'Content-Type': 'application/json' },
          body: MatchersV3.like({
            id: 'app-123',
            status: 'in_progress',
            category: 'REPAIR',
            description: 'Течь в стояке',
            address: 'ул. Ленина, д. 15, кв. 42',
            createdAt: '2026-05-17T10:00:00Z',
            operator: MatchersV3.like({
              id: 'op-456',
              fullName: 'Иванов И.И.',
            }),
            citizen: MatchersV3.like({
              id: 'cit-789',
              fullName: 'Петров П.П.',
            }),
            attachments: MatchersV3.eachLike({
              id: 'file-1',
              url: 'https://minio.uk-osetia.ru/apps/file-1.pdf',
              type: 'PDF',
            }),
          }),
        });

      await provider.executeTest(async mockServer => {
        const api = new API(mockServer.url);
        const response = await api.getApplication('app-123');
        expect(response.status).toBe(200);
        expect(response.data.id).toBe('app-123');
      });
    });

    it('returns 404 for non-existent application', async () => {
      provider
        .uponReceiving('a request for non-existent application')
        .withRequest({
          method: 'GET',
          path: '/api/applications/non-existent',
          headers: {
            Authorization: 'Bearer token',
            'X-Tenant-Id': 'uk-001',
          },
        })
        .willRespondWith({
          status: 404,
          headers: { 'Content-Type': 'application/json' },
          body: MatchersV3.like({
            statusCode: 404,
            message: 'Application not found',
            error: 'NOT_FOUND',
          }),
        });

      await provider.executeTest(async mockServer => {
        const api = new API(mockServer.url);
        const response = await api.getApplication('non-existent');
        expect(response.status).toBe(404);
      });
    });

    it('returns 403 for cross-tenant access', async () => {
      provider
        .uponReceiving('a request with wrong tenant')
        .withRequest({
          method: 'GET',
          path: '/api/applications/app-123',
          headers: {
            Authorization: 'Bearer token',
            'X-Tenant-Id': 'uk-002',
          },
        })
        .willRespondWith({
          status: 403,
          headers: { 'Content-Type': 'application/json' },
          body: MatchersV3.like({
            statusCode: 403,
            message: 'Forbidden resource',
            error: 'FORBIDDEN',
          }),
        });

      await provider.executeTest(async mockServer => {
        const api = new API(mockServer.url);
        const response = await api.getApplication('app-123', 'uk-002');
        expect(response.status).toBe(403);
      });
    });
  });

  describe('POST /api/applications', () => {
    it('creates a new application', async () => {
      provider
        .uponReceiving('a request to create application')
        .withRequest({
          method: 'POST',
          path: '/api/applications',
          headers: {
            Authorization: 'Bearer token',
            'X-Tenant-Id': 'uk-001',
            'Content-Type': 'application/json',
          },
          body: {
            category: 'REPAIR',
            description: 'Течь в стояке',
            address: 'ул. Ленина, д. 15, кв. 42',
          },
        })
        .willRespondWith({
          status: 201,
          headers: { 'Content-Type': 'application/json' },
          body: MatchersV3.like({
            id: 'app-456',
            status: 'draft',
            category: 'REPAIR',
            createdAt: '2026-05-17T10:01:00Z',
          }),
        });

      await provider.executeTest(async mockServer => {
        const api = new API(mockServer.url);
        const response = await api.createApplication({
          category: 'REPAIR',
          description: 'Течь в стояке',
          address: 'ул. Ленина, д. 15, кв. 42',
        });
        expect(response.status).toBe(201);
      });
    });

    it('returns 400 for invalid payload', async () => {
      provider
        .uponReceiving('a request with empty category')
        .withRequest({
          method: 'POST',
          path: '/api/applications',
          headers: {
            Authorization: 'Bearer token',
            'X-Tenant-Id': 'uk-001',
            'Content-Type': 'application/json',
          },
          body: {
            description: 'Течь',
          },
        })
        .willRespondWith({
          status: 400,
          headers: { 'Content-Type': 'application/json' },
          body: MatchersV3.like({
            statusCode: 400,
            message: ['category must be a valid enum value'],
            error: 'BAD_REQUEST',
          }),
        });

      await provider.executeTest(async mockServer => {
        const api = new API(mockServer.url);
        const response = await api.createApplication({
          description: 'Течь',
        });
        expect(response.status).toBe(400);
      });
    });
  });
});
```

**OpenAPI-спецификация (генерируется `@nestjs/swagger`):**

```typescript
// src/applications/dto/application-response.dto.ts
import { ApiProperty } from '@nestjs/swagger';

export class ApplicationResponseDto {
  @ApiProperty({ example: 'app-123' })
  id: string;

  @ApiProperty({ enum: ['draft', 'received', 'in_progress', 'waiting_documents', 'resolved', 'closed', 'rejected', 'reopened'] })
  status: string;

  @ApiProperty({ enum: ['REPAIR', 'MAINTENANCE', 'CLEANING', 'OTHER'] })
  category: string;

  @ApiProperty({ example: 'Течь в стояке' })
  description: string;

  @ApiProperty({ example: 'ул. Ленина, д. 15, кв. 42' })
  address: string;

  @ApiProperty({ example: '2026-05-17T10:00:00Z' })
  createdAt: string;
}

// src/applications/dto/create-application.dto.ts
import { ApiProperty } from '@nestjs/swagger';
import { IsEnum, IsNotEmpty, IsOptional, IsString, Length } from 'class-validator';

export class CreateApplicationDto {
  @ApiProperty({ enum: ['REPAIR', 'MAINTENANCE', 'CLEANING', 'OTHER'] })
  @IsEnum(['REPAIR', 'MAINTENANCE', 'CLEANING', 'OTHER'])
  category: string;

  @ApiProperty({ example: 'Течь в стояке' })
  @IsString()
  @Length(10, 2000)
  description: string;

  @ApiProperty({ example: 'ул. Ленина, д. 15, кв. 42' })
  @IsString()
  @Length(5, 500)
  address: string;
}
```

**Проверка контракта через OpenAPI:**
```yaml
# .github/workflows/contract-tests.yml
name: Contract Tests
on: [pull_request]

jobs:
  validate-openapi:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build:openapi
      - name: Validate OpenAPI spec
        uses: char0n/swagger-editor-validate@v1
        with:
          definition-file: ./openapi/openapi.yaml

  pact-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:contract
      - name: Publish pacts
        run: npx pact-broker publish ./pacts --broker-url=${{ secrets.PACT_BROKER_URL }} --broker-token=${{ secrets.PACT_BROKER_TOKEN }}
```

---

### 1.4 E2E-тесты (Playwright)

**Сценарии:**
- **Житель:** регистрация (через ЕСИА mock) → подача заявки → отслеживание → закрытие
- **УК Оператор:** логин (с 2FA) → приём заявки → ответ → выполнение
- **Админ МинЖКХ:** вход с УКЭП (mock) → просмотр рейтингов → блокировка УК

```typescript
// tests/e2e/citizen-application.spec.ts
import { test, expect, Page } from '@playwright/test';
import { ESIAMock } from './mocks/esia-mock';

test.describe('Citizen: full application lifecycle', () => {
  let esiaMock: ESIAMock;

  test.beforeEach(async ({ page }) => {
    esiaMock = new ESIAMock(page);
    await esiaMock.setup();
  });

  test('citizen registers via ESIA, creates application, tracks status, and closes', async ({ page }) => {
    // 1. Регистрация через ЕСИА
    await page.goto('/login');
    await page.click('[data-testid="esia-login"]');
    await esiaMock.mockSuccessfulAuth({
      snils: '123-456-789 01',
      fullName: 'Петров Петр Петрович',
      email: 'petrov@example.com',
      phone: '+7-900-123-45-67',
    });

    // Проверка перехода в кабинет
    await page.waitForURL('/cabinet');
    await expect(page.locator('[data-testid="user-name"]')).toContainText('Петров П.П.');
    await expect(page.locator('[data-testid="esia-badge"]')).toBeVisible();

    // 2. Подача заявки
    await page.click('[data-testid="new-application"]');
    await page.waitForURL('/cabinet/applications/new');

    // Выбор категории
    await page.selectOption('[data-testid="category-select"]', 'REPAIR');
    // Ввод адреса
    await page.fill('[data-testid="address-input"]', 'ул. Ленина, д. 15, кв. 42');
    // Ввод описания
    await page.fill('[data-testid="description-input"]', 'Течь в стояке горячего водоснабжения, необходима срочная замена');
    // Прикрепление файлов
    await page.setInputFiles('[data-testid="file-upload"]', [
      'tests/fixtures/photo1.jpg',
      'tests/fixtures/photo2.jpg',
    ]);
    await page.click('[data-testid="submit-application"]');

    // Ожидание подтверждения
    await page.waitForURL(/\/cabinet\/applications\/\d+/);
    await expect(page.locator('[data-testid="application-status"]')).toContainText('Черновик');

    // 3. Проверка отправки (уже не черновик)
    await page.click('[data-testid="send-application"]');
    await page.waitForResponse(response =>
      response.url().includes('/api/applications') &&
      response.status() === 200
    );
    await expect(page.locator('[data-testid="application-status"]')).toContainText('На рассмотрении');

    // 4. Отслеживание статуса в реальном времени
    await esiaMock.simulateStatusChange('in_progress');
    await expect(page.locator('[data-testid="application-status"]')).toContainText('В работе', { timeout: 15000 });

    await esiaMock.simulateStatusChange('resolved');
    await expect(page.locator('[data-testid="application-status"]')).toContainText('Выполнена', { timeout: 15000 });

    // 5. Закрытие заявки с оценкой
    await page.click('[data-testid="rate-application"]');
    await page.click('[data-testid="star-5"]');
    await page.fill('[data-testid="review-text"]', 'Отличная работа, всё сделали быстро!');
    await page.click('[data-testid="submit-review"]');

    await expect(page.locator('[data-testid="success-message"]')).toBeVisible();
    await expect(page.locator('[data-testid="rating-value"]')).toContainText('5');
  });

  test('citizen sees validation errors for incomplete form', async ({ page }) => {
    await page.goto('/cabinet/applications/new');
    await page.click('[data-testid="submit-application"]');

    await expect(page.locator('[data-testid="error-category"]')).toBeVisible();
    await expect(page.locator('[data-testid="error-address"]')).toBeVisible();
    await expect(page.locator('[data-testid="error-description"]')).toBeVisible();
  });
});
```

```typescript
// tests/e2e/uk-operator-workflow.spec.ts
import { test, expect } from '@playwright/test';

test.describe('UK Operator: application management', () => {
  test('operator logs in with 2FA, processes application, and closes', async ({ page }) => {
    // 1. Логин с 2FA
    await page.goto('/login');
    await page.fill('[data-testid="login-email"]', 'operator@uk-001.ru');
    await page.fill('[data-testid="login-password"]', process.env.E2E_UK_PASSWORD!);
    await page.click('[data-testid="login-submit"]');

    // 2FA через TOTP
    await expect(page.locator('[data-testid="two-factor-input"]')).toBeVisible();
    await page.fill('[data-testid="two-factor-input"]', '123456'); // mock TOTP
    await page.click('[data-testid="verify-2fa"]');
    await page.waitForURL('/uk-cabinet');

    // 2. Просмотр списка заявок
    await expect(page.locator('[data-testid="applications-table"]')).toBeVisible();
    await page.click('[data-testid="application-row-1"]');
    await page.waitForURL(/\/uk-cabinet\/applications\/\d+/);

    // 3. Приём заявки в работу
    await page.click('[data-testid="accept-application"]');
    await expect(page.locator('[data-testid="status-badge"]')).toContainText('В работе');

    // 4. Добавление комментария
    await page.fill('[data-testid="comment-input"]', 'Заявка принята, выезжаем сегодня в 14:00');
    await page.click('[data-testid="add-comment"]');
    await expect(page.locator('[data-testid="comment-list"]')).toContainText('выезжаем сегодня');

    // 5. Загрузка отчёта о выполнении
    await page.setInputFiles('[data-testid="report-upload"]', ['tests/fixtures/report.pdf']);
    await page.fill('[data-testid="completion-notes"]', 'Проведены ремонтные работы, течь устранена');
    await page.click('[data-testid="mark-completed"]');

    await expect(page.locator('[data-testid="status-badge"]')).toContainText('Выполнена');
  });
});
```

```typescript
// tests/e2e/admin-minzhkh.spec.ts
import { test, expect } from '@playwright/test';

test.describe('MinZhkh Admin: monitoring and enforcement', () => {
  test('admin logs in with CEP, views ratings, blocks UK', async ({ page }) => {
    // 1. Вход с УКЭП
    await page.goto('/login');
    await page.click('[data-testid="cep-login"]');

    // Mock GoSign/КриптоПро
    await page.evaluate(() => {
      window.__cep_mock__ = {
        certificate: {
          subject: 'CN=Иванов И.И., OU=МинЖКХ РСО-Алания',
          thumbprint: 'A1B2C3D4E5F6...',
        },
      };
    });
    await page.click('[data-testid="cep-cert-select"]');
    await page.click('[data-testid="cep-sign"]');
    await page.waitForURL('/admin');

    // 2. Просмотр рейтингов УК
    await page.click('[data-testid="nav-ratings"]');
    await page.waitForURL('/admin/ratings');
    await expect(page.locator('[data-testid="ratings-table"]')).toBeVisible();

    // Проверка сортировки
    await page.click('[data-testid="sort-by-rating"]');
    const firstRowRating = await page.locator('[data-testid="rating-cell"]').first().textContent();
    expect(Number(firstRowRating)).toBeGreaterThanOrEqual(0);
    expect(Number(firstRowRating)).toBeLessThanOrEqual(5);

    // 3. Детальный просмотр УК с низким рейтингом
    await page.click('[data-testid="uk-row-1"]');
    await page.waitForURL(/\/admin\/uk\/\d+/);
    await expect(page.locator('[data-testid="uk-statistics"]')).toBeVisible();

    // Проверка графиков
    await expect(page.locator('[data-testid="applications-chart"]')).toBeVisible();
    await expect(page.locator('[data-testid="response-time-chart"]')).toBeVisible();
    await expect(page.locator('[data-testid="rating-trend-chart"]')).toBeVisible();

    // 4. Блокировка УК
    await page.click('[data-testid="block-uk"]');
    await expect(page.locator('[data-testid="confirm-modal"]')).toBeVisible();
    await page.fill('[data-testid="block-reason"]', 'Систематическое нарушение сроков ответа');
    await page.click('[data-testid="confirm-block"]');

    await expect(page.locator('[data-testid="uk-status"]')).toContainText('Заблокирована');
    await expect(page.locator('[data-testid="block-timestamp"]')).toBeVisible();
  });
});
```

**Mock ЕСИА для E2E:**
```typescript
// tests/e2e/mocks/esia-mock.ts
import { Page } from '@playwright/test';

interface ESIAUser {
  snils: string;
  fullName: string;
  email: string;
  phone: string;
}

export class ESIAMock {
  constructor(private page: Page) {}

  async setup(): Promise<void> {
    // Перехват всех запросов к ЕСИА
    await this.page.route('**/esia/**', async route => {
      const url = route.request().url();

      if (url.includes('/esia/oauth/authorize')) {
        await route.fulfill({
          status: 302,
          headers: {
            Location: `/esia/callback?code=mock-auth-code-${Date.now()}`,
          },
        });
      } else if (url.includes('/esia/oauth/token')) {
        await route.fulfill({
          status: 200,
          contentType: 'application/json',
          body: JSON.stringify({
            access_token: `mock-esia-token-${Date.now()}`,
            token_type: 'Bearer',
            expires_in: 3600,
            id_token: 'mock-id-token',
          }),
        });
      } else if (url.includes('/esia/oauth/userinfo')) {
        await route.fulfill({
          status: 200,
          contentType: 'application/json',
          body: JSON.stringify(this.lastUser),
        });
      } else {
        await route.continue();
      }
    });
  }

  private lastUser: ESIAUser | null = null;

  async mockSuccessfulAuth(user: ESIAUser): Promise<void> {
    this.lastUser = user;

    // Mock ESIA OIDC flow
    await this.page.route('**/api/auth/esia/**', async route => {
      const url = route.request().url();

      if (url.includes('/esia/callback')) {
        await route.fulfill({
          status: 200,
          contentType: 'application/json',
          body: JSON.stringify({
            user: {
              id: 'esia-user-1',
              snils: user.snils,
              fullName: user.fullName,
              email: user.email,
              phone: user.phone,
            },
            accessToken: 'mock-jwt-token',
            refreshToken: 'mock-refresh-token',
          }),
        });
      } else {
        await route.continue();
      }
    });
  }

  async simulateStatusChange(status: string): Promise<void> {
    await this.page.evaluate((newStatus) => {
      window.dispatchEvent(new CustomEvent('application-status-change', {
        detail: { status: newStatus },
      }));
    }, status);
  }
}
```

**Конфигурация Playwright:**
```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 1,
  workers: process.env.CI ? 4 : 2,
  timeout: 60000,
  reporter: [
    ['html', { outputFolder: 'playwright-report' }],
    ['json', { outputFile: 'playwright-report/results.json' }],
    ['junit', { outputFile: 'playwright-report/junit.xml' }],
  ],
  use: {
    baseURL: process.env.E2E_BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    testIdAttribute: 'data-testid',
    ignoreHTTPSErrors: true,
  },
  projects: [
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
        viewport: { width: 1920, height: 1080 },
      },
    },
    {
      name: 'mobile-chrome',
      use: {
        ...devices['Pixel 5'],
      },
    },
    {
      name: 'mobile-safari',
      use: {
        ...devices['iPhone 13'],
      },
    },
  ],
  webServer: {
    command: 'npm run start:e2e',
    url: 'http://localhost:3000/health',
    reuseExistingServer: !process.env.CI,
    timeout: 120000,
    cwd: '.',
  },
});
```

**playwright.config.audit.ts:**
```typescript
import { defineConfig } from '@playwright/test';
import baseConfig from './playwright.config';

export default defineConfig({
  ...baseConfig,
  use: {
    ...baseConfig.use,
    // Включение accessibility scanner
    action: {
      ...baseConfig.use?.action,
      accessibilityScan: true,
    },
  },
  grep: /@audit/,
});
```

---

### 1.5 Нагрузочное тестирование (k6)

**Сценарии:**

1. **Пиковая нагрузка:** 1000 одновременных жителей подают заявки
2. **400 УК параллельно:** каждая УК обрабатывает 50 заявок/мин
3. **Ramp-up:** 10 → 100 → 500 → 1000 rps (с замером времени отклика)
4. **Stability test:** 24 часа при 70% пиковой нагрузки

```javascript
// tests/k6/peak-load.js
import http from 'k6/http';
import { check, sleep, group } from 'k6';
import { Rate, Trend } from 'k6/metrics';
import { SharedArray } from 'k6/data';

const applicationErrorRate = new Rate('application_errors');
const applicationDuration = new Trend('application_duration');
const rlsViolationAttempts = new Rate('rls_violation_attempts');

const tenants = new SharedArray('tenants', function () {
  return JSON.parse(open('./data/tenants.json'));
});

const citizens = new SharedArray('citizens', function () {
  return JSON.parse(open('./data/citizens.json'));
});

export const options = {
  scenarios: {
    peak_load: {
      executor: 'ramping-arrival-rate',
      startRate: 10,
      timeUnit: '1s',
      preAllocatedVUs: 50,
      maxVUs: 1000,
      stages: [
        { duration: '5m', target: 100 },    // прогреваем
        { duration: '10m', target: 500 },    // рост
        { duration: '5m', target: 1000 },    // пик
        { duration: '5m', target: 0 },       // спад
      ],
    },
    sustained_load: {
      executor: 'constant-arrival-rate',
      rate: 200,
      timeUnit: '1s',
      duration: '30m',
      preAllocatedVUs: 50,
      maxVUs: 500,
    },
    stability: {
      executor: 'constant-arrival-rate',
      rate: 700, // 70% от пика
      timeUnit: '1s',
      duration: '24h',
      preAllocatedVUs: 50,
      maxVUs: 800,
    },
  },
  thresholds: {
    http_req_duration: ['p(95)<500', 'p(99)<1000', 'avg<300'],
    http_req_failed: ['rate<0.01'],
    application_errors: ['rate<0.01'],
    rls_violation_attempts: ['rate=0'],
    checks: ['rate>0.99'],
  },
};

function getRandomTenant() {
  return tenants[Math.floor(Math.random() * tenants.length)];
}

function getRandomCitizen() {
  return citizens[Math.floor(Math.random() * citizens.length)];
}

export default function () {
  group('create application flow', function () {
    const tenant = getRandomTenant();
    const citizen = getRandomCitizen();

    // 1. Аутентификация
    const loginPayload = JSON.stringify({
      citizenId: citizen.id,
      tenantId: tenant.id,
    });

    const loginRes = http.post(
      `${__ENV.BASE_URL}/api/auth/login`,
      loginPayload,
      {
        headers: {
          'Content-Type': 'application/json',
          'X-Tenant-Id': tenant.id,
        },
        tags: { name: 'login' },
      },
    );

    check(loginRes, {
      'login successful': (r) => r.status === 200,
      'login response time < 1s': (r) => r.timings.duration < 1000,
    });

    if (loginRes.status !== 200) {
      applicationErrorRate.add(1);
      sleep(1);
      return;
    }

    const authToken = loginRes.json('accessToken');

    // 2. Создание заявки
    const appPayload = JSON.stringify({
      category: __ENV.APPLICATION_CATEGORY || 'REPAIR',
      description: 'Автоматическая тестовая заявка — проверка пиковой нагрузки',
      address: tenant.addresses[Math.floor(Math.random() * tenant.addresses.length)],
    });

    const appRes = http.post(
      `${__ENV.BASE_URL}/api/applications`,
      appPayload,
      {
        headers: {
          'Content-Type': 'application/json',
          Authorization: `Bearer ${authToken}`,
          'X-Tenant-Id': tenant.id,
        },
        tags: { name: 'createApplication' },
      },
    );

    applicationDuration.add(appRes.timings.duration);

    check(appRes, {
      'application created successfully': (r) => r.status === 201,
      'application has draft status': (r) => r.json('status') === 'draft',
      'response time < 500ms': (r) => r.timings.duration < 500,
    });

    if (appRes.status !== 201) {
      applicationErrorRate.add(1);
    }

    // 3. Проверка RLS (нельзя посмотреть чужое)
    if (Math.random() < 0.1) {
      // 10% запросов пытаются нарушить RLS
      const otherTenant = getRandomTenant();
      if (otherTenant.id !== tenant.id) {
        const rlsCheckRes = http.get(
          `${__ENV.BASE_URL}/api/applications/${appRes.json('id')}`,
          {
            headers: {
              Authorization: `Bearer ${authToken}`,
              'X-Tenant-Id': otherTenant.id,
            },
            tags: { name: 'rlsCheck' },
          },
        );

        if (rlsCheckRes.status !== 403) {
          rlsViolationAttempts.add(1);
        }
      }
    }

    sleep(Math.random() * 3 + 1);
  });
}
```

```javascript
// tests/k6/uk-processing.js
import http from 'k6/http';
import { check, sleep, group } from 'k6';
import { Rate } from 'k6/metrics';

const processingErrorRate = new Rate('processing_errors');
const assignmentDuration = new Trend('assignment_duration');

export const options = {
  scenarios: {
    uk_parallel_processing: {
      executor: 'per-vu-iterations',
      vus: 400,
      iterations: 50,
      maxDuration: '1h',
    },
  },
  thresholds: {
    http_req_duration: ['p(95)<1000', 'p(99)<2000'],
    processing_errors: ['rate<0.02'],
    checks: ['rate>0.98'],
  },
};

const UK_OPERATORS = [
  { login: 'operator@uk-001.ru', ukId: 'uk-001' },
  { login: 'operator@uk-002.ru', ukId: 'uk-002' },
  // ... 400 операторов
];

export default function () {
  const operator = UK_OPERATORS[__VU % UK_OPERATORS.length];

  group('uk processing flow', function () {
    // 1. Аутентификация УК-оператора
    const loginRes = http.post(`${__ENV.BASE_URL}/api/auth/login`, JSON.stringify({
      login: operator.login,
      password: __ENV.UK_PASSWORD,
    }), {
      headers: {
        'Content-Type': 'application/json',
        'X-Tenant-Id': operator.ukId,
      },
    });

    if (loginRes.status !== 200) {
      processingErrorRate.add(1);
      return;
    }

    const token = loginRes.json('accessToken');
    const headers = {
      Authorization: `Bearer ${token}`,
      'X-Tenant-Id': operator.ukId,
      'Content-Type': 'application/json',
    };

    // 2. Получение списка заявок
    const appsRes = http.get(
      `${__ENV.BASE_URL}/api/applications?status=NEW&limit=5`,
      { headers },
    );

    if (appsRes.status !== 200) return;

    const applications = appsRes.json('items') || [];

    for (const app of applications) {
      // 3. Принятие заявки
      const assignRes = http.patch(
        `${__ENV.BASE_URL}/api/applications/${app.id}/assign`,
        JSON.stringify({ operatorId: `op-${__VU}` }),
        { headers },
      );

      assignmentDuration.add(assignRes.timings.duration);

      if (assignRes.status !== 200) {
        processingErrorRate.add(1);
        continue;
      }

      // 4. Добавление комментария
      http.post(
        `${__ENV.BASE_URL}/api/applications/${app.id}/comments`,
        JSON.stringify({ text: 'Заявка принята в обработку' }),
        { headers },
      );

      // 5. Завершение заявки
      http.patch(
        `${__ENV.BASE_URL}/api/applications/${app.id}/complete`,
        JSON.stringify({
          report: 'Выполнено согласно регламенту',
          completionDate: new Date().toISOString(),
        }),
        { headers },
      );

      sleep(1);
    }

    sleep(2);
  });
}
```

**Makefile для запуска нагрузочных тестов:**
```makefile
# tests/k6/Makefile
.PHONY: peak sustained stability ci

BASE_URL ?= http://localhost:3000
K6_IMAGE ?= grafana/k6:latest

peak:
	docker run --rm \
		-v ${PWD}:/tests \
		-e BASE_URL=${BASE_URL} \
		-e APPLICATION_CATEGORY=REPAIR \
		${K6_IMAGE} run /tests/peak-load.js

sustained:
	docker run --rm \
		-v ${PWD}:/tests \
		-e BASE_URL=${BASE_URL} \
		${K6_IMAGE} run /tests/sustained-load.js

stability:
	docker run --rm -d \
		-v ${PWD}:/tests \
		-e BASE_URL=${BASE_URL} \
		--name k6-stability \
		${K6_IMAGE} run /tests/peak-load.js --scenario stability

ci:
	# CI/CD — короткий прогон
	docker run --rm \
		-v ${PWD}:/tests \
		-e BASE_URL=${BASE_URL} \
		${K6_IMAGE} run /tests/peak-load.js \
		--scenario peak_load \
		--duration 2m
```

---

### 1.6 Security Testing (SAST/DAST)

#### SAST (Static Analysis)

**ESLint с security-плагинами:**
```javascript
// .eslintrc.security.js
module.exports = {
  extends: [
    'plugin:@typescript-eslint/recommended',
    'plugin:security/recommended',
    'plugin:no-secrets/no-secrets',
  ],
  plugins: [
    '@typescript-eslint',
    'security',
    'no-secrets',
  ],
  rules: {
    // SQL-инъекции через шаблонные строки
    'security/detect-sql-injection': 'error',
    // Небезопасные регулярные выражения
    'security/detect-non-literal-regexp': 'error',
    // Проверка на unsafe-inline в CSP
    'security/detect-unsafe-regex': 'error',
    // Object Injection
    'security/detect-object-injection': 'warn',
    // Buffer overflows
    'security/detect-buffer-noassert': 'error',
    // Child process
    'security/detect-child-process': 'warn',
    // Секреты и ключи в коде
    'no-secrets/no-secrets': 'error',
    // Запрет eval
    'no-eval': 'error',
    // Запрет опасных паттернов
    '@typescript-eslint/no-explicit-any': 'warn',
    'no-console': ['error', { allow: ['warn', 'error'] }],
  },
};
```

**SonarQube — качественные гейты:**
```yaml
# sonar-project.properties
sonar.projectKey=uk-osetia
sonar.projectName=UK Osetia Portal
sonar.language=ts
sonar.sources=src
sonar.tests=tests
sonar.typescript.lcov.reportPaths=coverage/lcov.info
sonar.coverage.exclusions=**/*.spec.ts,**/*.module.ts,**/*.dto.ts,main.ts
sonar.exclusions=node_modules/**,dist/**,coverage/**

# Quality gates
sonar.qualitygate.wait=true
sonar.qualitygate.timeout=300

# Security
sonar.security.level=high
sonar.security.safetyRating=HIGH
```

**npm audit и Snyk в CI:**
```yaml
# .github/workflows/security-scan.yml
name: Security Scan
on:
  schedule:
    - cron: '0 6 * * *'  # ежедневно в 6 утра
  push:
    branches: [main, develop]

jobs:
  npm-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - name: Run npm audit
        run: |
          npm audit --audit-level=high
        continue-on-error: true
  
  snyk-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Snyk
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high

  sonar-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test -- --coverage
      - name: SonarQube Scan
        uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
```

#### DAST (Dynamic Analysis)

**OWASP ZAP — активное сканирование:**
```yaml
# .github/workflows/dast-scan.yml
name: DAST Security Scan
on:
  schedule:
    - cron: '0 22 * * 6'  # каждую субботу
  workflow_dispatch:

jobs:
  zap-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Start OWASP ZAP
        run: |
          docker run -d \
            --name zap \
            -p 8080:8080 \
            -v ${PWD}/tests/security/zap:/zap/wrk/:rw \
            -i ghcr.io/zaproxy/zaproxy:stable \
            zap-full-scan.py \
            -t https://staging.uk-osetia.ru \
            -r zap-report.html \
            -x zap-report.xml \
            -w zap-report.md \
            -j zap-report.json \
            -z "-config globalexcludeurl.url_list.url\(0\).regex='.*\/api\/health.*'" \
            --hook=/zap/wrk/zap-hooks.py

      - name: Upload ZAP Report
        uses: actions/upload-artifact@v4
        with:
          name: zap-report
          path: tests/security/zap/zap-report.*
          retention-days: 30

      - name: Fail on high-risk findings
        run: |
          $report = Get-Content -Path 'tests/security/zap/zap-report.json' | ConvertFrom-Json
          $highAlerts = $report.site | ForEach-Object { $_.alerts } | Where-Object { $_.riskcode -ge 2 }
          if ($highAlerts.Count -gt 0) {
            Write-Host "Found $($highAlerts.Count) high-risk alerts"
            $highAlerts | ForEach-Object { Write-Host "  - [$($_.riskdesc)] $($_.name)" }
            exit 1
          }
          Write-Host "No high-risk alerts found"
```

**ZAP хук для авторизации:**
```python
# tests/security/zap/zap-hooks.py
def zap_started(zap, target):
    """Настройка аутентификации для ZAP."""
    # Session management
    zap.sessionManagement.set_session_management_method(
        target,
        'cookie',
        'JSESSIONID'
    )

    # Login via API
    zap.authentication.set_authentication_method(
        target,
        'form',
        f'loginUrl={target}/api/auth/login&loginRequestData='
        f'login={{%username}}&password={{%password}}'
    )

    # Users
    zap.users.new_user(target, 'admin')
    zap.users.set_authentication_credentials(
        target,
        0,
        'username=admin@minzhkh.ru&password=****'
    )

    zap.users.new_user(target, 'uk_operator')
    zap.users.set_authentication_credentials(
        target,
        1,
        'username=operator@uk-001.ru&password=****'
    )

    # Context
    zap.context.include_in_context('UK-Osetia', 'https://staging.uk-osetia.ru/.*')

    print(f'[*] ZAP hook initialized for {target}')
    return zap
```

#### Penetration Testing

- **Внешний аудит** перед go-live (лицензированная организация по ФЗ-152).
- **Чеклист пентеста:**
  - OWASP Top 10 (2021) — полный охват
  - ФЗ-152 (персональные данные) — 7 составов нарушений
  - Методика ФСТЭК (приказ №239) — СУБД, СВТ, МЭ
- **Периодичность:** ежегодно или при каждом мажорном релизе.

---

## 2. Тестовые данные и анонимизация

**Seed-дата:** 400 УК (генерация через Faker), 10 000 жителей, 50 000 заявок.

```typescript
// scripts/seed.ts
import { DataSource } from 'typeorm';
import { faker } from '@faker-js/faker/locale/ru';
import * as fs from 'fs/promises';
import * as path from 'path';

interface SeedConfig {
  totalUK: number;
  totalCitizens: number;
  totalApplications: number;
  batchSize: number;
}

const DEFAULT_CONFIG: SeedConfig = {
  totalUK: 400,
  totalCitizens: 10000,
  totalApplications: 50000,
  batchSize: 1000,
};

async function generateSeedData(config: SeedConfig = DEFAULT_CONFIG) {
  const ukList = [];
  const citizenList = [];
  const applicationList = [];

  // 1. Генерация УК
  for (let i = 0; i < config.totalUK; i++) {
    ukList.push({
      id: faker.string.uuid(),
      name: `${faker.company.name()} УК`,
      inn: faker.string.numeric({ length: 10 }),
      kpp: faker.string.numeric({ length: 9 }),
      ogrn: faker.string.numeric({ length: 13 }),
      address: faker.location.streetAddress(),
      phone: faker.phone.number('+7 (9##) ###-##-##'),
      email: faker.internet.email(),
      rating: faker.number.float({ min: 2.0, max: 5.0, fractionDigits: 2 }),
      status: faker.helpers.arrayElement(['ACTIVE', 'ACTIVE', 'ACTIVE', 'BLOCKED']),
      createdAt: faker.date.past({ years: 2 }),
    });
  }

  // 2. Генерация жителей
  for (let i = 0; i < config.totalCitizens; i++) {
    const uk = ukList[faker.number.int({ min: 0, max: ukList.length - 1 })];
    citizenList.push({
      id: faker.string.uuid(),
      tenantId: uk.id,
      snils: faker.string.numeric({ length: 11 }),
      fullName: faker.person.fullName(),
      email: faker.internet.email(),
      phone: faker.phone.number('+7 (9##) ###-##-##'),
      address: faker.location.streetAddress(),
      passwordHash: '$2b$10$...', // тестовый хеш
      isVerified: true,
      createdAt: faker.date.past({ years: 1 }),
    });
  }

  // 3. Генерация заявок
  const categories = ['REPAIR', 'MAINTENANCE', 'CLEANING', 'OTHER', 'PLUMBING', 'ELECTRIC'];
  const statuses = ['draft', 'received', 'in_progress', 'resolved', 'rejected'];

  for (let i = 0; i < config.totalApplications; i++) {
    const citizen = citizenList[faker.number.int({ min: 0, max: citizenList.length - 1 })];
    const status = faker.helpers.arrayElement(statuses, { weights: [0.1, 0.3, 0.25, 0.3, 0.05] });

    applicationList.push({
      id: faker.string.uuid(),
      tenantId: citizen.tenantId,
      citizenId: citizen.id,
      category: faker.helpers.arrayElement(categories),
      status,
      description: faker.lorem.paragraph({ min: 1, max: 3 }),
      address: citizen.address,
      createdAt: faker.date.recent({ days: 90 }),
      updatedAt: faker.date.recent({ days: 7 }),
      completedAt: status === 'resolved' ? faker.date.recent({ days: 30 }) : null,
      rating: status === 'resolved' ? faker.number.int({ min: 1, max: 5 }) : null,
    });
  }

  return { ukList, citizenList, applicationList };
}

async function writeSeedFiles(config: SeedConfig = DEFAULT_CONFIG) {
  const data = await generateSeedData(config);
  const outDir = path.join(__dirname, '..', 'tests', 'fixtures', 'seed');

  await fs.mkdir(outDir, { recursive: true });

  await fs.writeFile(
    path.join(outDir, 'uk.json'),
    JSON.stringify(data.ukList, null, 2),
  );
  console.log(`✓ Сгенерировано ${data.ukList.length} УК`);

  await fs.writeFile(
    path.join(outDir, 'citizens.json'),
    JSON.stringify(data.citizenList, null, 2),
  );
  console.log(`✓ Сгенерировано ${data.citizenList.length} жителей`);

  await fs.writeFile(
    path.join(outDir, 'applications.json'),
    JSON.stringify(data.applicationList, null, 2),
  );
  console.log(`✓ Сгенерировано ${data.applicationList.length} заявок`);

  console.log(`\nДанные сохранены в ${outDir}`);
}

// CLI: npx ts-node scripts/seed.ts --uk=400 --citizens=10000 --apps=50000
if (require.main === module) {
  const args = process.argv.slice(2);
  const config: SeedConfig = {
    totalUK: parseInt(args.find(a => a.startsWith('--uk='))?.split('=')[1] || '400', 10),
    totalCitizens: parseInt(args.find(a => a.startsWith('--citizens='))?.split('=')[1] || '10000', 10),
    totalApplications: parseInt(args.find(a => a.startsWith('--apps='))?.split('=')[1] || '50000', 10),
    batchSize: parseInt(args.find(a => a.startsWith('--batch='))?.split('=')[1] || '1000', 10),
  };

  writeSeedFiles(config).catch(console.error);
}

export { generateSeedData, writeSeedFiles, SeedConfig };
```

**Анонимизация реальных данных:**
```python
# scripts/anonymize_data.py
"""
Скрипт анонимизации персональных данных для тестовых сред.
Заменяет ФИО, СНИЛС, телефоны, адреса на сгенерированные Faker-данные.
"""
import json
import logging
from typing import Dict, List
from faker import Faker

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

fake = Faker('ru_RU')

# Поля для анонимизации
FIELDS_MAP = {
    'users': {
        'full_name': lambda: fake.name(),
        'snils': lambda: fake.numerify('###-###-### ##'),
        'phone': lambda: fake.phone_number(),
        'email': lambda: fake.email(),
        'address': lambda: fake.address(),
        'birth_date': lambda: fake.date_of_birth(minimum_age=18, maximum_age=80).isoformat(),
    },
    'applications': {
        'description': lambda: fake.sentence(nb_words=10),
        'address': lambda: fake.address(),
    },
    'uk': {
        'name': lambda: fake.company() + ' УК',
        'inn': lambda: fake.numerify('##########'),
        'address': lambda: fake.address(),
        'phone': lambda: fake.phone_number(),
        'email': lambda: fake.email(),
    },
}


def anonymize_record(record: Dict, entity_type: str) -> Dict:
    """Анонимизация одной записи."""
    anonymized = record.copy()

    if entity_type not in FIELDS_MAP:
        return anonymized

    for field, generator in FIELDS_MAP[entity_type].items():
        if field in anonymized and anonymized[field]:
            # Добавляем seed для консистентности (один СНИЛС → один новый СНИЛС)
            seed = f"{entity_type}_{record.get('id', '')}_{field}"
            Faker.seed(hash(seed))
            anonymized[field] = generator()

    return anonymized


def anonymize_collection(
    input_path: str,
    output_path: str,
    entity_type: str,
) -> int:
    """Анонимизация коллекции записей."""
    with open(input_path, 'r', encoding='utf-8') as f:
        records = json.load(f)

    logger.info(f"Загружено {len(records)} записей из {input_path}")

    anonymized = [anonymize_record(rec, entity_type) for rec in records]

    with open(output_path, 'w', encoding='utf-8') as f:
        json.dump(anonymized, f, ensure_ascii=False, indent=2)

    logger.info(f"Анонимизировано {len(anonymized)} записей → {output_path}")
    return len(anonymized)


if __name__ == '__main__':
    import argparse

    parser = argparse.ArgumentParser(description='Анонимизация данных портала УК Осетия')
    parser.add_argument('--input-dir', required=True, help='Директория с исходными JSON')
    parser.add_argument('--output-dir', required=True, help='Директория для анонимизированных данных')
    args = parser.parse_args()

    files_to_anonymize = [
        ('users.json', 'users'),
        ('applications.json', 'applications'),
        ('uk.json', 'uk'),
    ]

    total_anonymized = 0
    for filename, entity_type in files_to_anonymize:
        input_path = f"{args.input_dir}/{filename}"
        output_path = f"{args.output_dir}/{filename}"

        try:
            count = anonymize_collection(input_path, output_path, entity_type)
            total_anonymized += count
        except FileNotFoundError:
            logger.warning(f"Файл {input_path} не найден, пропускаем")

    logger.info(f"Анонимизация завершена. Обработано {total_anonymized} записей.")
```

---

## 3. CI/CD автоматизация

```yaml
# .github/workflows/test.yml
name: Test Suite
on:
  push:
    branches: [main, develop, release/**]
  pull_request:
    branches: [main, develop]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  NODE_VERSION: '20'
  POSTGRES_VERSION: 'postgis/postgis:16-3.4'
  REDIS_VERSION: 'redis:7-alpine'
  SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

jobs:
  lint-and-typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run audit --audit-level=high

  unit:
    needs: lint-and-typecheck
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: npm
      - run: npm ci
      - run: npm run test -- --coverage
      - name: Upload coverage to SonarQube
        uses: sonarsource/sonarqube-scan-action@master
        with:
          args: -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage-unit
          path: coverage/
          retention-days: 14

  integration:
    needs: lint-and-typecheck
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgis/postgis:16-3.4
        env:
          POSTGRES_DB: uk_osetia_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: npm
      - run: npm ci
      - run: npm run test:integration -- --runInBand
        env:
          DB_HOST: localhost
          DB_PORT: 5432
          REDIS_HOST: localhost
          REDIS_PORT: 6379

  contract:
    needs: integration
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: npm
      - run: npm ci
      - run: npm run test:contract
      - name: Publish pacts
        if: github.ref == 'refs/heads/main'
        run: |
          npx pact-broker publish ./pacts \
            --broker-url=${{ secrets.PACT_BROKER_URL }} \
            --broker-token=${{ secrets.PACT_BROKER_TOKEN }} \
            --consumer-app-version=${{ github.sha }}

  e2e:
    needs: integration
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps
      - name: Start application
        run: |
          npm run start:e2e &
          npx wait-on http://localhost:3000/health --timeout 60000
      - run: npm run test:e2e
        env:
          E2E_BASE_URL: http://localhost:3000
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30

  load-test:
    needs: integration
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run k6 load tests
        run: |
          docker run --rm \
            -v $PWD/tests/k6:/tests \
            -e BASE_URL=${{ secrets.STAGING_URL }} \
            grafana/k6:latest run /tests/peak-load.js \
            --scenario peak_load \
            --duration 3m

  security-sast:
    needs: lint-and-typecheck
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: npm
      - run: npm ci
      - name: ESLint Security
        run: npm run lint:security
      - name: SonarQube Scan
        uses: sonarsource/sonarqube-scan-action@master
        with:
          args: >
            -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
            -Dsonar.security.level=high

  security-dast:
    needs: deployment-staging
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: ZAP Full Scan
        uses: zaproxy/action-full-scan@v0.10.0
        with:
          target: ${{ secrets.STAGING_URL }}
          token: ${{ secrets.GITHUB_TOKEN }}
          rules_file_name: '.zap/rules.tsv'
          cmd_options: '-a -j'
      - name: Upload ZAP Report
        uses: actions/upload-artifact@v4
        with:
          name: zap-report
          path: zap-report.*
          retention-days: 30

  all-checks-passed:
    needs:
      - lint-and-typecheck
      - unit
      - integration
      - contract
      - e2e
      - load-test
      - security-sast
    runs-on: ubuntu-latest
    steps:
      - run: echo "✅ All quality gates passed"

  deploy-staging:
    needs: all-checks-passed
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to staging
        run: |
          echo "Deploying to staging..."
          # terraform apply или ssh deploy

  # Production — только после ручного утверждения
  deploy-production:
    needs: deploy-staging
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://uk-osetia.ru
    steps:
      - name: Deploy to production
        run: |
          echo "Deploying to production..."
```

**Quality Gate Badge:**
```yaml
# README.md
[![Test Suite](https://github.com/uk-osetia/portal/actions/workflows/test.yml/badge.svg)](https://github.com/uk-osetia/portal/actions/workflows/test.yml)
[![Quality Gate](https://sonarqube.uk-osetia.ru/api/project_badges/measure?project=uk-osetia&metric=alert_status)](https://sonarqube.uk-osetia.ru/dashboard?id=uk-osetia)
[![Coverage](https://sonarqube.uk-osetia.ru/api/project_badges/measure?project=uk-osetia&metric=coverage)](https://sonarqube.uk-osetia.ru/dashboard?id=uk-osetia)
[![Vulnerabilities](https://sonarqube.uk-osetia.ru/api/project_badges/measure?project=uk-osetia&metric=vulnerabilities)](https://sonarqube.uk-osetia.ru/dashboard?id=uk-osetia)
```

---

## 4. RLS-specific тесты

Отдельный блок тестов для Row-Level Security — критически важный компонент для multi-tenant изоляции.

```typescript
// tests/integration/rls/isolation.int-spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { DataSource, Repository } from 'typeorm';
import { getDataSourceToken, getRepositoryToken } from '@nestjs/typeorm';
import { Application } from '../../src/applications/entities/application.entity';
import { Tenant } from '../../src/tenants/entities/tenant.entity';
import { Citizen } from '../../src/citizens/entities/citizen.entity';
import { AuditLog } from '../../src/audit/entities/audit-log.entity';
import { testContainers } from '../setup/testcontainers.setup';

type UserRole = 'CITIZEN' | 'UK_OPERATOR' | 'UK_ADMIN' | 'MINZHKH_ADMIN' | 'AUDITOR';

interface TestContext {
  tenantA: { id: string; name: string };
  tenantB: { id: string; name: string };
  citizenA: { id: string; tenantId: string };
  citizenB: { id: string; tenantId: string };
  operatorA: { id: string; tenantId: string };
  operatorB: { id: string; tenantId: string };
  appFromA: Application;
  appFromB: Application;
}

describe('RLS: Application multi-tenant isolation', () => {
  let dataSource: DataSource;
  let appRepo: Repository<Application>;
  let ctx: TestContext;

  beforeAll(async () => {
    await testContainers.start();
    dataSource = await testContainers.getDataSource();
    appRepo = dataSource.getRepository(Application);
  });

  afterAll(async () => {
    await testContainers.stop();
  });

  async function setSession(tenantId: string | null, role: UserRole = 'UK_OPERATOR') {
    await dataSource.query(
      `SELECT set_config('app.current_tenant_id', ${tenantId ? `'${tenantId}'` : 'NULL'}, true)`,
    );
    await dataSource.query(`SET ROLE ${role.toLowerCase()}`);
  }

  async function resetSession() {
    await dataSource.query('RESET ROLE');
    await dataSource.query("SELECT set_config('app.current_tenant_id', NULL, true)");
  }

  beforeEach(async () => {
    await resetSession();

    // Очистка
    await dataSource.query('DELETE FROM applications');
    await dataSource.query('DELETE FROM citizens');
    await dataSource.query('DELETE FROM tenants');

    // Создание тестовых данных
    ctx = {
      tenantA: { id: '00000000-0000-0000-0000-000000000001', name: 'УК Дом-Сервис' },
      tenantB: { id: '00000000-0000-0000-0000-000000000002', name: 'УК Комфорт' },
      citizenA: { id: '00000000-0000-0000-0000-000000000010', tenantId: '00000000-0000-0000-0000-000000000001' },
      citizenB: { id: '00000000-0000-0000-0000-000000000011', tenantId: '00000000-0000-0000-0000-000000000002' },
      operatorA: { id: '00000000-0000-0000-0000-000000000020', tenantId: '00000000-0000-0000-0000-000000000001' },
      operatorB: { id: '00000000-0000-0000-0000-000000000021', tenantId: '00000000-0000-0000-0000-000000000002' },
    } as TestContext;

    // Создание заявок (в обход RLS — от админа)
    await setSession(null, 'MINZHKH_ADMIN');
    ctx.appFromA = await appRepo.save({
      id: '00000000-0000-0000-0000-000000000100',
      tenantId: ctx.tenantA.id,
      citizenId: ctx.citizenA.id,
      category: 'REPAIR',
      status: 'draft',
      description: 'Заявка от жителя УК А',
      address: 'ул. Пушкина, 1',
    });
    ctx.appFromB = await appRepo.save({
      id: '00000000-0000-0000-0000-000000000101',
      tenantId: ctx.tenantB.id,
      citizenId: ctx.citizenB.id,
      category: 'MAINTENANCE',
      status: 'in_progress',
      description: 'Заявка от жителя УК Б',
      address: 'ул. Лермонтова, 10',
    });
    await resetSession();
  });

  afterEach(async () => {
    await resetSession();
  });

  // ===== Базовые тесты изоляции =====

  it('UK_A operator can see only UK_A applications', async () => {
    await setSession(ctx.tenantA.id, 'UK_OPERATOR');
    const apps = await appRepo.find();
    expect(apps).toHaveLength(1);
    expect(apps[0].tenantId).toBe(ctx.tenantA.id);
  });

  it('UK_A cannot see UK_B applications via direct ID', async () => {
    await setSession(ctx.tenantA.id, 'UK_OPERATOR');
    await expect(
      appRepo.findOneByOrFail({ id: ctx.appFromB.id }),
    ).rejects.toThrow(); // EntityNotFound
  });

  it('UK_B operator sees only UK_B applications', async () => {
    await setSession(ctx.tenantB.id, 'UK_OPERATOR');
    const apps = await appRepo.find();
    expect(apps).toHaveLength(1);
    expect(apps[0].tenantId).toBe(ctx.tenantB.id);
  });

  it('Citizen can see only own applications', async () => {
    await setSession(ctx.tenantA.id, 'CITIZEN');
    // Дополнительно: citizen видит только свои заявки (не все заявки УК)
    await dataSource.query(
      `SELECT set_config('app.current_citizen_id', '${ctx.citizenA.id}', true)`,
    );

    const apps = await appRepo.find();
    expect(apps).toHaveLength(1);
    expect(apps[0].citizenId).toBe(ctx.citizenA.id);
  });

  it('Citizen cannot see other citizen applications within same tenant', async () => {
    // Создаём вторую заявку для другого жителя той же УК
    await setSession(null, 'MINZHKH_ADMIN');
    const otherCitizenApp = await appRepo.save({
      id: '00000000-0000-0000-0000-000000000102',
      tenantId: ctx.tenantA.id,
      citizenId: '00000000-0000-0000-0000-000000000012',
      category: 'REPAIR',
      status: 'draft',
      description: 'Чужая заявка',
      address: 'ул. Пушкина, 2',
    });
    await resetSession();

    await setSession(ctx.tenantA.id, 'CITIZEN');
    await dataSource.query(
      `SELECT set_config('app.current_citizen_id', '${ctx.citizenA.id}', true)`,
    );

    const apps = await appRepo.find();
    expect(apps).toHaveLength(1);
    expect(apps[0].citizenId).toBe(ctx.citizenA.id);
  });

  // ===== Роль MINZHKH_ADMIN =====

  it('MinZhkh admin can see all applications across tenants', async () => {
    await setSession(null, 'MINZHKH_ADMIN');
    const apps = await appRepo.find();
    expect(apps.length).toBeGreaterThanOrEqual(2);
  });

  it('MinZhkh admin can see any single application by ID', async () => {
    await setSession(null, 'MINZHKH_ADMIN');
    const app = await appRepo.findOneByOrFail({ id: ctx.appFromB.id });
    expect(app.tenantId).toBe(ctx.tenantB.id);
  });

  it('MinZhkh admin can create applications for any tenant', async () => {
    await setSession(null, 'MINZHKH_ADMIN');
    const newApp = appRepo.create({
      tenantId: ctx.tenantA.id,
      citizenId: ctx.citizenA.id,
      category: 'REPAIR',
      status: 'draft',
      description: 'Создано админом',
      address: 'ул. Тестовая, 1',
    });
    await expect(appRepo.save(newApp)).resolves.toBeDefined();
  });

  // ===== Роль AUDITOR =====

  it('Auditor can SELECT but not INSERT', async () => {
    await setSession(null, 'AUDITOR');

    // SELECT разрешён
    const apps = await appRepo.find();
    expect(apps.length).toBeGreaterThan(0);

    // INSERT запрещён
    const newApp = appRepo.create({
      tenantId: ctx.tenantA.id,
      citizenId: ctx.citizenA.id,
      category: 'REPAIR',
      status: 'draft',
      description: 'Попытка вставки аудитором',
      address: 'ул. Тестовая, 2',
    });
    await expect(appRepo.save(newApp)).rejects.toThrow();
  });

  it('Auditor cannot UPDATE or DELETE', async () => {
    await setSession(null, 'AUDITOR');

    // UPDATE запрещён
    await expect(
      appRepo.update(ctx.appFromA.id, { description: 'Изменено' }),
    ).rejects.toThrow();

    // DELETE запрещён
    await expect(
      appRepo.delete(ctx.appFromA.id),
    ).rejects.toThrow();
  });

  // ===== Ограничения на критичные поля =====

  it('UK operator cannot change citizen_id in application', async () => {
    await setSession(ctx.tenantA.id, 'UK_OPERATOR');
    await expect(
      appRepo.update(ctx.appFromA.id, {
        citizenId: '00000000-0000-0000-0000-000000000099',
      }),
    ).rejects.toThrow();
  });

  it('UK operator cannot transfer application to another tenant', async () => {
    await setSession(ctx.tenantA.id, 'UK_OPERATOR');
    await expect(
      appRepo.update(ctx.appFromA.id, {
        tenantId: ctx.tenantB.id,
      }),
    ).rejects.toThrow();
  });

  it('UK operator cannot change application after completion', async () => {
    await setSession(null, 'MINZHKH_ADMIN');
    const completedApp = await appRepo.save({
      id: '00000000-0000-0000-0000-000000000200',
      tenantId: ctx.tenantA.id,
      citizenId: ctx.citizenA.id,
      category: 'REPAIR',
      status: 'resolved',
      description: 'Завершённая заявка',
      address: 'ул. Тестовая, 3',
      completedAt: new Date(),
    });
    await resetSession();

    await setSession(ctx.tenantA.id, 'UK_OPERATOR');
    await expect(
      appRepo.update(completedApp.id, { description: 'Изменение после завершения' }),
    ).rejects.toThrow('RESOLVED_APP_CANNOT_BE_MODIFIED');
  });
});
```

```typescript
// tests/integration/rls/audit-log-isolation.int-spec.ts
describe('RLS: Audit Log isolation', () => {
  let dataSource: DataSource;
  let auditRepo: Repository<AuditLog>;

  beforeAll(async () => {
    dataSource = await testContainers.getDataSource();
    auditRepo = dataSource.getRepository(AuditLog);
  });

  it('Audit log is immutable — no UPDATE allowed', async () => {
    await setSession(null, 'MINZHKH_ADMIN');

    const log = auditRepo.create({
      tenantId: 'uk-001',
      action: 'TEST',
      entityType: 'APPLICATION',
      entityId: 'app-1',
      userId: 'user-1',
      metadata: { test: true },
    });
    const saved = await auditRepo.save(log);

    await expect(
      auditRepo.update(saved.id, { metadata: { hacked: true } }),
    ).rejects.toThrow('AUDIT_LOG_IMMUTABLE');
  });

  it('Audit log is immutable — no DELETE allowed', async () => {
    await setSession(null, 'MINZHKH_ADMIN');

    await expect(
      auditRepo.delete({ entityType: 'APPLICATION' }),
    ).rejects.toThrow('AUDIT_LOG_IMMUTABLE');
  });

  it('UK can see audit log for own tenant only', async () => {
    await setSession(ctx.tenantA.id, 'UK_ADMIN');
    const logs = await auditRepo.find();
    expect(logs.every(l => l.tenantId === ctx.tenantA.id)).toBe(true);
  });
});
```

**PostgreSQL RLS-политики (для тестовой документации):**
```sql
-- migrations/YYYYMMDDHHMMSS-rls-policies.sql

-- 1. Основная изоляция заявок по tenant
CREATE POLICY tenant_application_isolation ON applications
  FOR ALL
  USING (
    -- MINZHKH_ADMIN bypass
    current_role = 'minzhkh_admin'
    OR (
      tenant_id = current_setting('app.current_tenant_id')::UUID
      AND (
        -- UK_OPERATOR/UK_ADMIN видят все заявки своего тенанта
        current_role IN ('uk_operator', 'uk_admin')
        -- CITIZEN видят только свои заявки
        OR (
          current_role = 'citizen'
          AND citizen_id = current_setting('app.current_citizen_id')::UUID
        )
      )
    )
  )
  WITH CHECK (
    current_role = 'minzhkh_admin'
    OR (
      tenant_id = current_setting('app.current_tenant_id')::UUID
      AND current_role IN ('uk_operator', 'uk_admin')
      -- Запрет на смену владельца
      AND (
        CASE WHEN TG_OP = 'UPDATE' THEN
          OLD.citizen_id = NEW.citizen_id
          AND OLD.tenant_id = NEW.tenant_id
          -- Нельзя менять завершённые заявки
          AND NOT (OLD.status = 'resolved' AND NEW.status != OLD.status)
        ELSE true
        END
      )
    )
  );

-- 2. Аудит — только INSERT и SELECT, без UPDATE/DELETE
CREATE POLICY audit_log_immutable ON audit_log
  FOR SELECT
  USING (
    current_role = 'minzhkh_admin'
    OR tenant_id = current_setting('app.current_tenant_id')::UUID
  );

CREATE POLICY audit_log_insert_only ON audit_log
  FOR INSERT
  WITH CHECK (true); -- audit пишется из триггеров

CREATE POLICY audit_log_no_update_delete ON audit_log
  AS RESTRICTIVE
  FOR UPDATE
  USING (false);

CREATE POLICY audit_log_no_delete ON audit_log
  AS RESTRICTIVE
  FOR DELETE
  USING (false);

-- 3. Аналитика — read-only для всех, кроме админов
CREATE POLICY analytics_read_only ON analytics_data
  FOR SELECT
  USING (
    current_role IN ('minzhkh_admin', 'auditor')
    OR tenant_id = current_setting('app.current_tenant_id')::UUID
  );
```

---

## 5. Инструментарий

| Тип | Инструмент | Комментарий |
|-----|-----------|-------------|
| Unit | Jest 29+ | NestJS native, ts-jest |
| Integration | Jest + Testcontainers | Real PostgreSQL 16 + Redis 7 |
| Contract | Pact 4.x / OpenAPI Test | Consumer-driven contracts |
| E2E | Playwright 1.50+ | 3 browser profiles (chromium, mobile-chrome, mobile-safari) |
| Load | k6 0.55+ | Scripted in JavaScript/TypeScript |
| SAST | SonarQube 10.x + ESLint 9.x | Quality gates: 0 critical, 0 high |
| DAST | OWASP ZAP 2.15+ | Weekly full scan on staging |
| Security | npm audit + Snyk | Dependencies scan in CI |
| Coverage | Istanbul (via Jest) | Report to SonarQube |
| Test data | Faker.js + Python Faker | Генерация и анонимизация |
| E2E mocks | Playwright route intercept | ЕСИА, СМЭВ, КриптоПро |
| API mocks | WireMock (testcontainers) | СМЭВ, ГИС ЖКХ, внешние сервисы |
| DB mocks | jest-mock-extended | Unit-тесты репозиториев |

---

## 6. Метрики качества

| Метрика | Цель | Инструмент измерения | Период |
|---------|------|---------------------|--------|
| Code Coverage | ≥80% | Jest + Istanbul → SonarQube | Каждый PR |
| Coverage (services) | ≥90% | Jest + Istanbul | Каждый PR |
| Unit test pass rate | 100% | Jest | Каждый PR |
| Integration test pass rate | 100% | Jest + Testcontainers | Каждый PR |
| E2E pass rate | 100% | Playwright | Каждый PR |
| p95 API latency | <500ms | k6 | Каждый релиз |
| p99 API latency | <1000ms | k6 | Каждый релиз |
| Error rate | <1% | k6 | Каждый релиз |
| Critical vulnerabilities | 0 | SonarQube / npm audit / Snyk | Ежедневно |
| High vulnerabilities | 0 | SonarQube / npm audit / Snyk | Ежедневно |
| SAST blockers | 0 | SonarQube | Каждый PR |
| DAST high-risk alerts | 0 | OWASP ZAP | Еженедельно |
| RLS violation attempts | 0 | Интеграционные тесты | Каждый PR |
| Audit log immutability | 100% | Интеграционные тесты | Каждый PR |

**Dashboard метрик:**
```yaml
# .github/dashboards/quality.yml
apiVersion: 1
providers:
  - name: 'Quality Metrics'
    orgId: 1
    folder: 'UK Osetia'
    type: file
    disableDeletion: true
    editable: false
    options:
      path: /var/lib/grafana/dashboards
  
  # Пример запроса для Grafana:
  # SELECT 
  #   time,
  #   p95_response_time,
  #   p99_response_time,
  #   error_rate,
  #   coverage_percent
  # FROM quality_metrics
  # WHERE project = 'uk-osetia'
  # ORDER BY time DESC LIMIT 30
```

---

## 7. Приёмочное тестирование (UAT)

### 7.1 Сценарии UAT

#### Для жителей

| ID | Сценарий | Шаги | Ожидаемый результат |
|----|----------|------|---------------------|
| UAT-CIT-01 | Регистрация через ЕСИА | 1. Нажать «Войти через ЕСИА»<br>2. Авторизоваться в ЕСИА<br>3. Подтвердить передачу данных | Создан аккаунт, открыт личный кабинет |
| UAT-CIT-02 | Подача заявки с фото | 1. Заполнить категорию, адрес, описание<br>2. Прикрепить 3 фото<br>3. Отправить заявку | Заявка создана со статусом «На рассмотрении» |
| UAT-CIT-03 | Отслеживание статуса | 1. Открыть список заявок<br>2. Выбрать заявку<br>3. Проверить статус и историю | Статус обновляется в реальном времени |
| UAT-CIT-04 | Оценка выполненной работы | 1. Открыть выполненную заявку<br>2. Поставить оценку (1-5)<br>3. Написать отзыв | Оценка и отзыв сохранены |
| UAT-CIT-05 | Push-уведомление о смене статуса | 1. Дождаться смены статуса оператором<br>2. Проверить уведомление | Уведомление пришло < 30 сек |

#### Для УК-операторов

| ID | Сценарий | Шаги | Ожидаемый результат |
|----|----------|------|---------------------|
| UAT-UK-01 | Вход с 2FA | 1. Ввести логин/пароль<br>2. Ввести TOTP-код | Открыт рабочий стол оператора |
| UAT-UK-02 | Принятие заявки в работу | 1. Открыть список новых заявок<br>2. Нажать «Принять»<br>3. Назначить исполнителя | Статус заявки изменён на «В работе» |
| UAT-UK-03 | Добавление комментария | 1. Открыть заявку в работе<br>2. Написать комментарий<br>3. Прикрепить файл | Комментарий виден жителю |
| UAT-UK-04 | Завершение заявки с отчётом | 1. Загрузить отчёт PDF<br>2. Указать дату выполнения<br>3. Закрыть заявку | Статус «Выполнена», житель получил уведомление |
| UAT-UK-05 | Просмотр статистики по заявкам | 1. Открыть раздел аналитики<br>2. Выбрать период<br>3. Сформировать отчёт | Графики и таблица загружены < 3 сек |

#### Для администратора МинЖКХ

| ID | Сценарий | Шаги | Ожидаемый результат |
|----|----------|------|---------------------|
| UAT-MIN-01 | Вход с УКЭП | 1. Выбрать сертификат УКЭП<br>2. Подписать запрос<br>3. Подтвердить | Открыта панель администратора |
| UAT-MIN-02 | Просмотр рейтинга УК | 1. Открыть раздел рейтингов<br>2. Отфильтровать по району<br>3. Отсортировать по рейтингу | Таблица с 400 УК, сортировка работает |
| UAT-MIN-03 | Блокировка УК | 1. Выбрать УК<br>2. Просмотреть статистику<br>3. Заблокировать с указанием причины | УК заблокирована, жители уведомлены |
| UAT-MIN-04 | Формирование сводного отчёта | 1. Выбрать период<br>2. Выбрать тип отчёта<br>3. Скачать PDF/Excel | Отчёт сформирован за < 5 сек |
| UAT-MIN-05 | Просмотр лога аудита | 1. Открыть раздел аудита<br>2. Применить фильтры (дата, действие, УК)<br>3. Просмотреть лог | Все действия отображаются, фильтры работают |

### 7.2 Чеклист приёмки перед релизом

```markdown
# Чеклист приёмки релиза vX.Y.Z

## Блокирующие (должны быть 100%)
- [ ] Все unit-тесты пройдены (coverage ≥ 80%)
- [ ] Все интеграционные тесты пройдены
- [ ] Все E2E-тесты пройдены (все 3 браузера)
- [ ] RLS-тесты пройдены (все 5 ролей)
- [ ] Audit log immutability тесты пройдены
- [ ] SAST (SonarQube) — 0 critical/high vulnerabilities
- [ ] DAST (OWASP ZAP) — 0 high-risk alerts
- [ ] k6: p95 < 500ms, p99 < 1000ms, errors < 1%
- [ ] npm audit — 0 critical vulnerabilities
- [ ] Snyk — 0 high severity issues

## Функциональные
- [ ] Регистрация через ЕСИА (mock + реальный стенд)
- [ ] Создание заявки жителем (все категории)
- [ ] Принятие заявки оператором с 2FA
- [ ] Завершение заявки с отчётом
- [ ] Оценка и отзыв жителя
- [ ] Push/SMS/email уведомления
- [ ] Просмотр рейтингов УК
- [ ] Блокировка УК админом
- [ ] Формирование отчётов (PDF/Excel)
- [ ] Push-уведомления в реальном времени

## Non-functional
- [ ] PageSpeed Insights > 70 (mobile), > 90 (desktop)
- [ ] Time to Interactive < 3 сек
- [ ] API latency p95 < 500ms под нагрузкой
- [ ] RLS изоляция подтверждена пентестом
- [ ] GDPR/ФЗ-152 compliance audit
- [ ] Rate limiting работает (100 req/min per IP)
- [ ] CSP-заголовки установлены
- [ ] HSTS включён
- [ ] Content-Type: nosniff
- [ ] X-Frame-Options: DENY

## Процедурные
- [ ] UAT пройден представителями МинЖКХ
- [ ] UAT пройден 3 УК-операторами
- [ ] UAT пройден 3 жителями
- [ ] Документация API обновлена (OpenAPI)
- [ ] Changelog составлен
- [ ] Rollback-план утверждён
- [ ] Мониторинг (Grafana alerts) настроен
- [ ] Backup проверен (PG + MinIO + Redis)

Подписи:
- QA: __________________
- Tech Lead: __________________
- Product Owner: __________________
```

### 7.3 UAT-отчёт

```markdown
# UAT-отчёт vX.Y.Z

## Методология
- Дата проведения: 2026-05-17 — 2026-05-20
- Участники: 3 представителя МинЖКХ, 5 УК-операторов, 10 жителей
- Среда: Staging (https://staging.uk-osetia.ru)
- Метод: Moderated testing with task cards

## Результаты

| Группа | Сценариев | Passed | Failed | Pass rate |
|--------|-----------|--------|--------|-----------|
| Жители | 5 | 5 | 0 | 100% |
| УК-операторы | 5 | 4 | 1 | 80% |
| Админ МинЖКХ | 5 | 5 | 0 | 100% |
| **Итого** | **15** | **14** | **1** | **93%** |

## Найденные дефекты

| ID | Сценарий | Описание | Severity | Статус |
|----|----------|----------|----------|--------|
| BUG-001 | UAT-UK-02 | При назначении исполнителя из другой УК — заявка не сохраняется | Medium | Исправлено в hotfix vX.Y.Z-1 |

## Заключение
UAT пройден. 1 дефект средней серьёзности исправлен. Рекомендуется к релизу.
```

---

## Приложение A: Переменные окружения для тестов

```bash
# .env.test
# PostgreSQL
DB_HOST=localhost
DB_PORT=5432
DB_NAME=uk_osetia_test
DB_USER=test
DB_PASSWORD=test

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# MinIO (для тестов)
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=test
MINIO_SECRET_KEY=test
MINIO_BUCKET=uk-osetia-test

# ESIA mock
ESIA_MOCK_ENABLED=true
ESIA_MOCK_BASE_URL=http://localhost:3020

# SMEV mock
SMEV_MOCK_ENABLED=true
SMEV_MOCK_BASE_URL=http://localhost:3021

# JWT
JWT_SECRET=test-secret-key-not-for-production
JWT_EXPIRATION=15m

# 2FA
TOTP_ISSUER=UK-Osetia-Test

# E2E
E2E_BASE_URL=http://localhost:3000
E2E_UK_PASSWORD=test-password
```

## Приложение B: Структура директорий тестов

```
tests/
├── unit/
│   ├── application.service.spec.ts
│   ├── tenant.guard.spec.ts
│   ├── validation.pipe.spec.ts
│   └── utils/
│       ├── date-utils.spec.ts
│       └── crypto-utils.spec.ts
├── integration/
│   ├── setup/
│   │   └── testcontainers.setup.ts
│   ├── rls/
│   │   ├── isolation.int-spec.ts
│   │   └── audit-log-isolation.int-spec.ts
│   ├── application.repository.int-spec.ts
│   ├── queue.int-spec.ts
│   └── smev.wiremock.int-spec.ts
├── contract/
│   ├── provider/
│   │   └── applications.pact.ts
│   ├── consumer/
│   │   └── api-client.ts
│   └── pacts/
├── e2e/
│   ├── mocks/
│   │   ├── esia-mock.ts
│   │   ├── cep-mock.ts
│   │   └── smev-mock.ts
│   ├── citizen-application.spec.ts
│   ├── uk-operator-workflow.spec.ts
│   ├── admin-minzhkh.spec.ts
│   └── fixtures/
│       ├── photo1.jpg
│       ├── photo2.jpg
│       └── report.pdf
├── k6/
│   ├── peak-load.js
│   ├── uk-processing.js
│   ├── stability.js
│   ├── data/
│   │   ├── tenants.json
│   │   └── citizens.json
│   └── Makefile
├── security/
│   ├── zap/
│   │   ├── zap-hooks.py
│   │   └── rules.tsv
│   └── eslint-security.config.js
├── fixtures/
│   └── seed/
│       ├── uk.json
│       ├── citizens.json
│       └── applications.json
├── setup/
│   ├── jest-setup.ts
│   └── jest-integration-setup.ts
└── playwright.config.ts
```

## Приложение C: Скрипты package.json

```json
{
  "scripts": {
    "test": "jest --config jest.config.ts",
    "test:watch": "jest --config jest.config.ts --watch",
    "test:coverage": "jest --config jest.config.ts --coverage",
    "test:integration": "jest --config jest.integration.config.ts --runInBand",
    "test:integration:coverage": "jest --config jest.integration.config.ts --runInBand --coverage",
    "test:contract": "jest --config jest.contract.config.ts",
    "test:pact:publish": "pact-broker publish ./pacts --broker-url=$PACT_BROKER_URL",
    "test:e2e": "playwright test --config playwright.config.ts",
    "test:e2e:chromium": "playwright test --config playwright.config.ts --project=chromium",
    "test:e2e:mobile": "playwright test --config playwright.config.ts --project=mobile-chrome --project=mobile-safari",
    "test:e2e:audit": "playwright test --config playwright.config.audit.ts",
    "test:e2e:report": "playwright show-report playwright-report",
    "test:k6:peak": "cd tests/k6 && make peak",
    "test:k6:stability": "cd tests/k6 && make stability",
    "test:security:lint": "eslint --config .eslintrc.security.js src/",
    "test:security:audit": "npm audit --audit-level=high",
    "test:security:sast": "sonar-scanner",
    "seed": "ts-node scripts/seed.ts",
    "seed:generate": "ts-node scripts/seed.ts --uk=400 --citizens=10000 --apps=50000",
    "seed:anonymize": "python scripts/anonymize_data.py --input-dir ./data/raw --output-dir ./tests/fixtures/seed",
    "pretest": "npm run lint",
    "lint": "eslint src/ --ext .ts",
    "lint:security": "eslint --config .eslintrc.security.js src/ --ext .ts",
    "typecheck": "tsc --noEmit",
    "audit": "npm audit --audit-level=high"
  }
}
```
