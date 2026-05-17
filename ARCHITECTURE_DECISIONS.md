# Architecture Decision Records — УК Осетия

> Дата начала: май 2026
> Статус: утверждённый документ архитектурного комитета

---

## ADR-001: Модульный монолит на NestJS

**Status:** Accepted

**Context:** Система обслуживает 400+ управляющих компаний, жителей и МинЖКХ. Домен имеет чёткие границы: заявки, уведомления, аналитика, интеграции, аудит. Команда на старте — 3–5 разработчиков.

Рассматривались альтернативы:
- **Микросервисы** — 400 УК ≠ 400 микросервисов. Это 400 тенантов в одном домене. Микросервисы добавили бы накладные расходы на межсервисное взаимодействие (HTTP/gRPC retry, circuit breaker, service mesh, распределённые транзакции) без выигрыша в изоляции — её даёт RLS. Операционная сложность неоправданна для команды 3–5 человек.
- **Serverless (Lambda + API Gateway)** — холодный старт для государственного портала неприемлем, сложность локальной разработки и отладки высока.
- **Plain Express/Fastify без DI** — отсутствие встроенной модульной системы и контейнера приведёт к спагетти-коду.

**Decision:** NestJS в конфигурации модульного монолита (single deployable, process-per-module boundaries).

Структура модулей:

```
src/
  modules/
    citizen/        # Жители: регистрация (ЕСИА), заявки, голосования
    uk/             # УК: dashboard, обработка заявок, отчёты
    minzhkh/        # МинЖКХ: контроль, рейтинги, принудительные меры
    applications/   # Домен заявок (core business logic)
    audit/          # Аудит действий (immutable log)
    analytics/      # Расчёт рейтингов, витрины данных
    integration/    # СМЭВ, ГИС ЖКХ, ЕСИА, внешние API
    notification/   # Email, SMS, Push (через BullMQ)
    tenant/         # Реестр УК, настройки тенантов
    file/           # MinIO upload/download, virus scan
    auth/           # Аутентификация (ЕСИА, 2FA, УКЭП)
    common/         # Shared kernel: guards, interceptors, filters, pipes
```

Коммуникация между модулями:
- **DI через NestJS Module Ref** — для прямых вызовов сервисов в рамках одного процесса.
- **Event Bus** — `@nestjs/EventEmitter` для слабосвязанных реакций (например, `ApplicationCreated` → `NotificationModule.SendEmail`).
- **CQRS Command/Query Bus** — для cross-module операций (модуль A отправляет команду, модуль B обрабатывает).

**Consequences:**
- (+) Один процесс деплоя, простое CI/CD, минимум DevOps-накладных.
- (+) Локальная разработка: `npm run start:dev` без Docker Compose с 10 сервисами.
- (+) Полный control над транзакциями (TypeORM transaction через один DataSource).
- (-) Бинарный размер деплоя растёт; через 3–4 года может потребоваться выделение `IntegrationModule` в отдельный процесс.
- (-) Обновление любой зависимости требует передеплоя всего приложения (lockstep deployment).
- Триггер для расщепления: когда `IntegrationModule` потребует отдельного rate limiting или версии Node.js, отпочковываем его как микросервис.

---

## ADR-002: Тенантность через Row-Level Security (RLS)

**Status:** Accepted

**Context:** 400+ УК, каждая видит только свои заявки, файлы, жителей. Изоляция должна быть гарантирована на уровне БД — никакой код не должен иметь возможности запросить данные чужого тенанта.

Рассматривались стратегии:
- **Отдельные схемы `uk_{id}`** — 400 схем = 400× миграции, 400× мониторинг, 400× настройка бэкапов; невозможно индексировать cross-tenant аналитику.
- **Отдельные БД** — ещё хуже: пул соединений умножается на 400, нельзя делать JOIN для рейтингов.
- **Шардирование по tenant_id** — преждевременно для 400 УК с ~5000 заявок/год каждая.

**Decision:** Единые таблицы с колонкой `tenant_id` (UUID) и RLS-политиками на PostgreSQL.

```sql
-- Реестр УК
CREATE TABLE uk_tenants (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    short_name  TEXT NOT NULL,
    full_name   TEXT NOT NULL,
    inn         TEXT NOT NULL UNIQUE,
    ogrn        TEXT NOT NULL UNIQUE,
    status      TEXT NOT NULL DEFAULT 'active'
                  CHECK (status IN ('active','suspended','blocked')),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Пример защищённой таблицы
CREATE TABLE applications (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES uk_tenants(id),
    citizen_id  UUID NOT NULL,
    status      TEXT NOT NULL DEFAULT 'draft',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- RLS
ALTER TABLE applications ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON applications FOR ALL
    USING (app.is_tenant_staff() AND tenant_id = app.current_tenant_id());

CREATE POLICY admin_read_all ON applications FOR ALL
    USING (app.is_minzhkh_admin());
```

Механизм установки сессионных переменных:

```typescript
// NestJS Guard
@Injectable()
export class TenantGuard implements CanActivate {
  async canActivate(context: ExecutionContext): Promise<boolean> {
    const req = context.switchToHttp().getRequest();
    const tenantId = req.user.tenantId; // из JWT / сессии
    await getManager().query(
      `SELECT * FROM app.set_session_context($1, $2, $3)`,
      [tenantId, req.user.id, req.user.role],
    );
    return true;
  }
}
```

Критические детали:
- `SET config ... true` — параметр `true` делает конфиг локальным для транзакции (сбрасывается после COMMIT/ROLLBACK).
- Используется `set_config` в начале каждого HTTP-запроса (Guard) или каждой обработки из очереди.
- Индексы обязательно включают `tenant_id` как leading column: `CREATE INDEX idx_applications_tenant ON applications(tenant_id, status)`.
- Для кросс-тенантных запросов (админы МинЖКХ) — функции app.is_minzhkh_admin() и app.is_auditor() возвращают true, bypass RLS.

**Consequences:**
- (+) Физическая изоляция на уровне БД — никакой баг в коде не приведёт к утечке данных.
- (+) Один набор таблиц — миграции простые и быстрые.
- (+) Cross-tenant аналитика (рейтинг УК) — обычный SQL-запрос.
- (-) RLS добавляет накладные расходы ~3–5% на каждый запрос (проверка политики).
- (-) Нельзя делать `ALTER TABLE ... SET WITHOUT RLS` без audit.
- (-) Нужно следить, чтобы все запросы шли через `TenantGuard` — забытый Guard может открыть данные.

---

## ADR-003: Физическое разделение Main / Audit / Analytics БД

**Status:** Accepted

**Context:** Три разных класса нагрузки:

| Нагрузка | Характеристики | Требования |
|----------|---------------|------------|
| OLTP (оперативные данные) | Множество коротких транзакций, конкурентная запись, чтение по id | HA, низкая латентность |
| Immutable audit | Append-only, запрет UPDATE/DELETE, hash chain | Compliance (ФЗ-152), never delete |
| Аналитика | Полносканирующие запросы, агрегации, OLAP | Не влиять на OLTP, партиции |

**Decision:** Три физически разделённых инстанса PostgreSQL.

```
┌─────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
│   Main DB (OLTP)    │  │  Audit Log DB (Imm.)  │  │  Analytics DB (DWH)  │
│ PostgreSQL 16       │  │  PostgreSQL 16        │  │  PostgreSQL 16       │
│                     │  │                      │  │        или           │
│ Нормализованная 3NF  │  │  Одна таблица:      │  │  ClickHouse         │
│ uk_tenants          │  │  audit_log           │  │                      │
│ applications        │  │  - id (bigserial)    │  │  Витрины:            │
│ citizens            │  │  - table_name        │  │  rating_monthly      │
│ file_attachments    │  │  - operation (I/U/D) │  │  minzhkh_dashboard   │
│ справочники         │  │  - old_data (jsonb)  │  │                      │
│ ...                 │  │  - new_data (jsonb)  │  │  Партиции по месяцу  │
│                     │  │  - performed_by      │  │                      │
│ Patroni HA          │  │  - performed_at      │  │  Обновление:         │
│ sync/async реплика  │  │  - hash (SHA-256)    │  │  CDC (Debezium)     │
│                     │  │  - prev_hash         │  │  или scheduled job   │
│                     │  │                      │  │  (каждый час)        │
│                     │  │  Триггеры:           │  │                      │
│                     │  │  REJECT UPDATE/DELETE│  │                      │
└─────────────────────┘  └──────────────────────┘  └──────────────────────┘
```

-- Статусы заявок (полный lifecycle):
-- draft → received → in_progress → waiting_documents → resolved → closed
--                                              ↓             ↓
--                                         in_progress     reopened → in_progress
-- received → rejected (конечный)

Immutable audit log — таблица:

```sql
CREATE TABLE audit_log (
    id            BIGSERIAL PRIMARY KEY,
    table_name    TEXT NOT NULL,
    operation     CHAR(1) NOT NULL CHECK (operation IN ('I','U','D')),
    old_data      JSONB,
    new_data      JSONB,
    performed_by  UUID NOT NULL,
    performed_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    hash          TEXT NOT NULL,
    prev_hash     TEXT NOT NULL,
    session_id    UUID,
    CONSTRAINT audit_unique_hash UNIQUE (hash)
);

-- Trigger: запрет UPDATE
CREATE OR REPLACE FUNCTION reject_mutation()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'audit_log is immutable: UPDATE/DELETE forbidden';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_no_update
    BEFORE UPDATE ON audit_log
    FOR EACH ROW EXECUTE FUNCTION reject_mutation();

CREATE TRIGGER trg_audit_no_delete
    BEFORE DELETE ON audit_log
    FOR EACH ROW EXECUTE FUNCTION reject_mutation();
```

Hash chain гарантирует неизменность: каждый новый хеш включает хеш предыдущей записи. `prev_hash` первой записи — строка из 64 нулей.

**Consequences:**
- (+) Никакая нагрузка от аналитики не влияет на скорость обработки заявок.
- (+) Аудит невозможно модифицировать даже при прямом доступе к БД (триггеры + hash chain).
- (+) Упрощается backup/RPO: Main — PITR каждые 15 минут, Audit — полный бэкап раз в день.
- (-) Три базы = три точки мониторинга, три конфигурации бэкапов.
- (-) Нужна синхронизация схем между Main и Analytics (лягушка-миграция).
- (-) Задержка аналитики от 1 часа до суток (в зависимости от выбранного способа синхронизации).

---

## ADR-004: CQRS + Event Sourcing для жизненного цикла заявки

**Status:** Accepted

**Context:** Заявка жителя проходит чёткие статусы: `new → assigned → in_progress → resolved → confirmed`. Требуется полная история переходов с временными метками и ответственными лицами. Для остальных сущностей (УК, справочники) полная event store избыточна.

**Decision:** Комбинированный подход: Event Sourcing только для `applications`, CQRS на уровне всех модулей.

### CQRS — NestJS CQRS поверх всех модулей

```typescript
// Command — мутация
export class CreateApplicationCommand implements ICommand {
  constructor(
    public readonly tenantId: string,
    public readonly citizenId: string,
    public readonly description: string,
    public readonly attachmentIds: string[],
  ) {}
}

@CommandHandler(CreateApplicationCommand)
export class CreateApplicationHandler implements ICommandHandler {
  constructor(
    private readonly eventBus: EventBus,
    private readonly applicationRepository: ApplicationRepository,
  ) {}

  async execute(command: CreateApplicationCommand): Promise<ApplicationId> {
    const app = this.applicationRepository.create(command);
    await this.eventBus.publish(new ApplicationCreatedEvent(app));
    return app.id;
  }
}

// Query — чтение
export class GetApplicationQuery implements IQuery {
  constructor(public readonly id: string) {}
}

@QueryHandler(GetApplicationQuery)
export class GetApplicationHandler implements IQueryHandler {
  constructor(
    @InjectRedis() private readonly redis: Redis,
  ) {}

  async execute(query: GetApplicationQuery): Promise<ApplicationReadModel> {
    const cached = await this.redis.get(`app:${query.id}`);
    if (cached) return JSON.parse(cached);
    // fallback to materialized view / replica
    return this.readDb.findOne(query.id);
  }
}
```

### Event Sourcing — жизненный цикл заявки

```
Event Store для Application (таблица application_events):

id            UUID
app_id        UUID
event_type    TEXT       -- ApplicationCreated, Assigned, InProgress, Resolved, Confirmed
event_data    JSONB      -- полные данные на момент события
actor_id      UUID
actor_role    TEXT
timestamp     TIMESTAMPTZ
sequence      INT        -- порядковый номер в рамках app_id
correlation_id UUID     -- для трассировки cross-module
```

Восстановление состояния (Snapshots):

```typescript
async function rebuildFromEvents(appId: string): Promise<ApplicationState> {
  const snapshot = await redis.get(`app:snapshot:${appId}`); // последний снимок
  const events = snapshot
    ? await eventStore.getEventsSince(appId, snapshot.version)
    : await eventStore.getAllEvents(appId);

  return events.reduce((state, event) => {
    return applyEvent(state, event);
  }, snapshot?.state ?? emptyState());
}
```

Snapshots создаются каждые 50 событий (число конфигурируемое).

**Consequences:**
- (+) Полная история статусов заявки: кто, когда, что изменил — immutable.
- (+) Read models в Redis/materialized views дают быстрые ответы без JOIN.
- (+) Возможность восстановить состояние заявки на любой момент времени (для разбирательств).
- (-) Event Store добавляет write amplification: 1 mutation = N событий.
- (-) Read models нужно синхронизировать — возможна eventual consistency (миллисекунды, но не более).
- (-) Для разработчиков сложнее: нужно понимать, когда писать в event store, а когда в обычную таблицу.

---

## ADR-005: Redis Cluster — сессии, кеш, rate limiting, очереди

**Status:** Accepted

**Context:** Redis используется для четырёх разных целей с разными требованиями к надёжности:

| Назначение | Требования к persistence | Consistency |
|-----------|------------------------|-------------|
| Сессии пользователей | RDB snapshots (потеря допустима) | Strong |
| TOTP secrets | Вообще не должны теряться (AOF) | Strong |
| Кеш справочников (15 мин) | Можно потерять | Eventual |
| Rate limiting (Sliding Window) | Потеря ~1–2 секунд допустима | Eventual |
| BullMQ очереди | AOF + replication | At-least-once |

**Decision:** Redis Cluster, минимум 3 master nodes + 3 replicas.

Конфигурация AWS ElastiCache / Valkey:

```
Cluster mode: enabled
Shards: 3
Replicas per shard: 1
Node type: cache.r6g.large (минимум)
Persistence: AOF every 1 sec (для TOTP/BullMQ)
Eviction policy: allkeys-lru (кроме TOTP — noeviction для ключей totp:*)
```

Кеш-стратегия:

```typescript
// Кеш с TTL, инвалидация через события
@Injectable()
export class RatingCacheService {
  constructor(@InjectRedis() private readonly redis: Redis) {}

  async getUkRating(tenantId: string): Promise<RatingDto | null> {
    const cached = await this.redis.get(`rating:uk:${tenantId}`);
    return cached ? JSON.parse(cached) : null;
  }

  async setUkRating(tenantId: string, rating: RatingDto): Promise<void> {
    await this.redis.setex(`rating:uk:${tenantId}`, 900, JSON.stringify(rating));
  }

  // Вызывается из ApplicationResolvedHandler
  async invalidateUkRating(tenantId: string): Promise<void> {
    await this.redis.del(`rating:uk:${tenantId}`);
  }
}
```

Sliding Window Rate Limiting:

```typescript
// Окно 60 секунд, лимит 100 запросов на tenant
async function checkRateLimit(tenantId: string): Promise<boolean> {
  const key = `ratelimit:${tenantId}:${Math.floor(Date.now() / 60000)}`;
  const count = await redis.incr(key);
  await redis.expire(key, 120); // 2x window для перекрытия
  return count <= 100;
}
```

**Consequences:**
- (+) Единый кластер для всех целей — меньше инфраструктуры.
- (+) Sliding Window rate limiting не требует external service.
- (-) BullMQ чувствителен к задержкам Redis — кластер должен быть в той же VPC/регионе.
- (-) При падении мастера: потеря до ~1 секунды данных AOF.

---

## ADR-006: BullMQ — очереди с retry и DLQ

**Status:** Accepted

**Context:** Часть работы не может быть выполнена синхронно: отправка уведомлений, интеграции с ГИС ЖКХ (ответ может идти минуты), расчёт рейтингов (тяжёлые агрегации). Нужен гарантированный processing с retry и dead-letter.

**Decision:** BullMQ (Redis-backed) с пятью очередями.

```typescript
// app.module.ts — регистрация очередей
const queues = [
  'applications',   // обработка заявок (тяжёлая валидация, обогащение)
  'notifications',  // email (nodemailer + SMTP), SMS (СМЭВ), Push (Firebase)
  'integrations',   // СМЭВ, ГИС ЖКХ, внешние API
  'analytics',      // расчёт рейтингов, обновление витрин
  'audit',          // асинхронная запись в Audit Log DB
] as const;

for (const name of queues) {
  BullModule.registerQueue({ name });
}
```

Конфигурация по умолчанию:

```typescript
const defaultJobOptions = {
  attempts: 5,
  backoff: {
    type: 'exponential',
    delay: 2000,      // 2s → 4s → 8s → 16s → 32s
  },
  removeOnComplete: {
    age: 24 * 3600,   // хранить завершённые 24 часа
    count: 100,
  },
  removeOnFail: {
    age: 7 * 24 * 3600, // хранить упавшие 7 дней (для анализа)
  },
};
```

Обработчик с DLQ:

```typescript
@Processor('integrations')
export class IntegrationProcessor {
  @Process('send-to-gis-jkh')
  async handleGisJkh(job: Job<{ applicationId: string }>) {
    try {
      const result = await this.gisJkhClient.send(job.data);
      return result;
    } catch (error) {
      if (job.attemptsMade >= job.opts.attempts!) {
        // Автоматически уходит в DLQ (BullMQ built-in)
        await this.dlqService.record({
          queue: 'integrations',
          jobId: job.id!,
          payload: job.data,
          error: error.message,
          failedAt: new Date(),
        });
        // Уведомить админа
        await this.notificationService.alertAdmins({
          type: 'dlq',
          queue: 'integrations',
          jobId: job.id!,
        });
      }
      throw error; // re-throw для повторной попытки
    }
  }
}
```

**Consequences:**
- (+) Гарантированная обработка с retry — потеря данных исключена.
- (+) DLQ для невозвратных ошибок (невалидные данные, недоступность внешнего API >24ч).
- (+) Event-driven: при создании заявки ставим job в `applications` → он ставит job в `notifications`.
- (-) BullMQ зависит от Redis — если Redis недоступен, очереди не работают.
- (-) Retry с exponential backoff может давать задержки до 32 секунд на 5-й попытке.

---

## ADR-007: MinIO + PostgreSQL metadata для файлов

**Status:** Accepted

**Context:** К заявкам прикладываются фото, PDF, документы. Требования: S3-совместимость, масштабирование, presigned URLs, антивирусная проверка.

**Decision:** MinIO (distributed mode) для хранения, PostgreSQL для метаданных.

Bucket structure:

```
uk-documents/
  tenants/{tenant_id}/
    applications/{application_id}/
      123e4567-e89b-12d3-a456-426614174000.jpg
      report.pdf
  avatars/{citizen_id}/
  temp/   # для файлов до подтверждения заявки
```

Таблица метаданных:

```sql
CREATE TABLE file_attachments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES uk_tenants(id),
    application_id  UUID REFERENCES applications(id),
    original_name   TEXT NOT NULL,
    mime_type       TEXT NOT NULL,
    size_bytes      BIGINT NOT NULL CHECK (size_bytes <= 104857600), -- 100 MB
    bucket          TEXT NOT NULL,
    object_key      TEXT NOT NULL,
    hash_sha256     TEXT NOT NULL,
    virus_scan_status TEXT NOT NULL DEFAULT 'pending'
                       CHECK (virus_scan_status IN ('pending','clean','infected','error')),
    uploaded_by     UUID NOT NULL,
    uploaded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ,  -- soft delete
    UNIQUE (bucket, object_key)
);
```

Presigned URL для скачивания:

```typescript
@Injectable()
export class FileService {
  constructor(
    @InjectMinio() private readonly minio: Minio.Client,
  ) {}

  async getDownloadUrl(fileId: string): Promise<string> {
    const meta = await this.fileRepo.findOneOrFail(fileId);
    if (meta.virus_scan_status !== 'clean') {
      throw new ForbiddenException('File not cleared by antivirus');
    }
    return this.minio.presignedGetObject(
      meta.bucket,
      meta.object_key,
      15 * 60, // 15 минут
    );
  }

  async uploadFile(
    tenantId: string,
    file: Express.Multer.File,
  ): Promise<FileAttachment> {
    const hash = createHash('sha256').update(file.buffer).digest('hex');
    const objectKey = `tenants/${tenantId}/applications/temp/${uuid()}`;

    await this.minio.putObject('uk-documents', objectKey, file.buffer, {
      'Content-Type': file.mimetype,
      'X-Amz-Meta-Sha256': hash,
    });

    const meta = await this.fileRepo.create({
      tenantId,
      originalName: file.originalname,
      mimeType: file.mimetype,
      sizeBytes: file.size,
      bucket: 'uk-documents',
      objectKey,
      hashSha256: hash,
      virusScanStatus: 'pending',
    });

    // Асинхронный scan через ClamAV
    await this.analyticsQueue.add('virus-scan', { attachmentId: meta.id });
    return meta;
  }
}
```

**Consequences:**
- (+) S3-совместимость — vendor lock-free. Можно заменить на S3/Yandex Object Storage при необходимости.
- (+) Файлы не теряются при передеплое — они в MinIO, не в файловой системе.
- (+) Presigned URL с TTL 15 минут не требует аутентификации для скачивания.
- (-) Нужен ClamAV daemon рядом для проверки файлов.
- (-) Дополнительная точка отказа (MinIO) — требуется HA (distributed mode, минимум 4 nodes erasure coding).

---

## ADR-008: Вертикальное масштабирование на старте, горизонтальное по мере роста

**Status:** Accepted

**Context:** На старте ~50 УК, ~10 000 жителей. Через 3–5 лет — все 400 УК + ~200 000 жителей. Начинать с distributed systems overhead для 50 УК нерационально.

**Decision:** Две фазы.

### Фаза 1: Launch (год 1)

```
1 Web instance (NestJS + Next.js SSR)
1 Worker instance (BullMQ + аггрегации)
1 PostgreSQL Main (без реплик)
1 PostgreSQL Audit
1 PostgreSQL Analytics (или 1 инстанс с партициями)
1 Redis (single node, не кластер)
1 MinIO (standalone mode)
Nginx — реверс-прокси + SSL termination
```

### Фаза 2: Growth (год 2+)

```
Nginx / ALB (SSL, WebSocket LB)
  ├── Web: N instances (stateless, сессии в Redis)
  ├── Worker: M instances (по очереди)
  └── Cron: 1–2 dedicated для scheduled tasks

PostgreSQL Main: Patroni (3 nodes) + 2 async read replicas
PostgreSQL Audit: Patroni (3 nodes)
PostgreSQL Analytics: материализованные представления обновляются каждые N минут
Redis: Cluster 3 masters + 3 replicas
MinIO: Distributed mode (4+ nodes, erasure coding)
```

Stateless-дизайн:

```typescript
// session.module.ts — всё в Redis
@Module({
  imports: [
    RedisModule.forRoot({ config: { url: process.env.REDIS_URL } }),
    SessionModule.forRoot({
      store: RedisStore,
      ttl: 24 * 3600,
    }),
  ],
})
export class AppModule {}
```

**Consequences:**
- (+) Минимальные затраты на инфраструктуру в первый год.
- (+) Post-фактум миграция на Patroni и кластер Redis без остановки (rolling upgrade).
- (-) При переходе на горизонтальное масштабирование нужно будет добавить health checks, readiness probes, graceful shutdown (уже предусмотрено в NestJS).

---

## ADR-009: RESTful API + Server Actions — dual interface

**Status:** Accepted

**Context:** У системы два потребителя API: Next.js frontend (Server Actions) и внешние системы (СМЭВ, ГИС ЖКХ). Требования у них разные: Server Actions — минимальный бойлерплейт, REST — строгий контракт.

**Decision:** NestJS предоставляет RESTful API (OpenAPI), Next.js Server Actions вызывают его.

```
Внешние системы (СМЭВ, ГИС ЖКХ)
  │
  ▼
NestJS REST API  ──► Swagger @nestjs/swagger
  │                     OpenAPI 3.1
  │
  ▼
Next.js Server Actions
  │
  ▼
Client (браузер)
```

Server Action (Next.js 15):

```typescript
'use server';

import { apiClient } from '@/lib/api-client';

export async function createApplication(formData: FormData) {
  const session = await getSession();
  if (!session) throw new Error('Unauthorized');

  const result = await apiClient.post('/api/v1/applications', {
    body: formData,
    headers: { Authorization: `Bearer ${session.accessToken}` },
  });

  revalidatePath('/citizen/applications');
  return result;
}
```

Версионирование:

```typescript
// main.ts
const app = await NestFactory.create(AppModule);
app.setGlobalPrefix('api/v1', {
  exclude: ['/health', '/metrics'],
});
```

Swagger:

```typescript
const config = new DocumentBuilder()
  .setTitle('УК Осетия API')
  .setVersion('1.0')
  .addBearerAuth()
  .addApiKey({ type: 'apiKey', name: 'X-API-Key', in: 'header' }, 'smev')
  .build();
```

**Consequences:**
- (+) Чёткий контракт -> OpenAPI spec -> генерация клиентов для интеграторов.
- (+) Server Actions = no CORS, no REST boilerplate для frontend'а.
- (+) Одна source of truth (NestJS) — не нужно дублировать валидацию.
- (-) Server Actions добавляют latency (RTT до NestJS), хотя он в том же регионе.
- (-) Если Server Actions упадёт, пользователь не отправит заявку — нужен fallback (REST напрямую с браузера).

---

## ADR-010: OpenTelemetry + Prometheus + Grafana + VictoriaLogs

**Status:** Accepted

**Context:** Государственная система обязана иметь наблюдаемость: кто, когда, что делал. Нужны трассировка запросов, метрики производительности, централизованные логи.

**Decision:**

| Слой | Инструмент | Назначение |
|------|-----------|------------|
| Tracing | OpenTelemetry (OTEL SDK) + Jaeger/Zipkin | Distributed tracing cross-module |
| Metrics | Prometheus + Grafana | Latency, error rate, throughput, queue depth |
| Logging | NestJS Logger (JSON) → VictoriaLogs | Structured logging, full-text search |
| Alerting | Grafana Alerting | PagerDuty/Telegram/SMS |

OpenTelemetry setup:

```typescript
// otel.ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { ConsoleSpanExporter } from '@opentelemetry/sdk-trace-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-grpc';

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({
    url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT,
  }),
  metricReader: new PeriodicExportingMetricReader({
    exporter: new OTLPMetricExporter(),
    exportIntervalMillis: 30_000,
  }),
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();
```

Структурированное логирование:

```typescript
// logger.ts
const logger = WinstonModule.createLogger({
  transports: [
    new DailyRotateFile({
      filename: 'logs/uk-osetia-%DATE%.json',
      datePattern: 'YYYY-MM-DD',
      format: format.combine(
        format.timestamp(),
        format.json(),
      ),
      maxFiles: '30d',
    }),
  ],
});
```

Prometheus метрики:

```typescript
// metrics.controller.ts
@Controller()
export class MetricsController {
  @Get('/metrics')
  @SkipAuth() // protected by nginx IP whitelist
  getMetrics(@Res() res: Response) {
    res.set('Content-Type', register.contentType);
    res.end(register.metrics());
  }
}
```

**Consequences:**
- (+) OTEL стандарт — vendor-neutral, можно сменить бэкенд (от Jaeger до Datadog).
- (+) VictoriaLogs — дешевле ELK в ~10× по ресурсам, достаточно для JSON logs.
- (+) Метрики Prometheus — source of truth для алертов SLA (например, "время ответа API > 2s — P1").
- (-) OTEL добавляет latency overhead ~3–5% на instrumented endpoints.
- (-) Нужна отдельная инфраструктура: Jaeger, VictoriaLogs, Prometheus, Grafana.

---

## Приложение A: Стек технологий (сводка)

| Компонент | Технология | Версия |
|-----------|-----------|--------|
| Backend | NestJS | 10.x |
| Frontend | Next.js (App Router) | 15.x |
| ORM | TypeORM (с миграциями) | 0.3.x |
| Валидация | class-validator + zod | latest |
| Очереди | BullMQ | 5.x |
| Кеш/сессии | Redis / Valkey | 7.x |
| Объектное хранилище | MinIO | RELEASE.2024 |
| Основная БД | PostgreSQL | 16+ |
| Аудит | PostgreSQL (отдельный инстанс) | 16+ |
| Аналитика | PostgreSQL / ClickHouse | 16+ / 24.x |
| Трассировка | OpenTelemetry + Jaeger | latest |
| Метрики | Prometheus + Grafana | latest |
| Логи | NestJS Logger → VictoriaLogs | latest |
| CI/CD | GitHub Actions | N/A |
| Контейнеризация | Docker + Docker Compose | latest |
| Аутентификация | ЕСИА (OIDC) + TOTP + УКЭП | N/A |

## Приложение B: ERD-схемы (ключевые таблицы)

Будет дополнено на этапе PLAN — см. `docs/database/erd-main.md`.

---

*Документ утверждён архитектурным комитетом. Версия 1.0.*
