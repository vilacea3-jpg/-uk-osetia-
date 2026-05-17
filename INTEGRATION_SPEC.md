# INTEGRATION SPEC — Портал «УК Осетия»

> Государственная информационная система Республики Северная Осетия — Алания
> Интеграционный слой: ГИС ЖКХ, СМЭВ, ФИАС, ЕГРН
> Версия документа: 1.0

---

## Содержание

1. [Интеграция с ГИС ЖКХ](#1-интеграция-с-гис-жкх)
2. [Интеграция через СМЭВ](#2-интеграция-через-смэв)
3. [Синхронизация справочников](#3-синхронизация-справочников)
4. [Webhook'и и callback'и](#4-webhookи-и-callbackи)
5. [Таблица: Сценарий → Система → Протокол → Периодичность](#5-таблица-сценарий--система--протокол--периодичность)
6. [Sequence-диаграммы](#6-sequence-диаграммы)
7. [Приложение A: Классы ошибок](#приложение-a-классы-ошибок)
8. [Приложение Б: Настройка окружения](#приложение-б-настройка-окружения)

---

## 1. Интеграция с ГИС ЖКХ

### 1.1 Общие положения

ГИС ЖКХ (`dom.gosuslugi.ru`) — центральная государственная информационная система жилищно-коммунального хозяйства, обязательная для всех управляющих организаций согласно ФЗ-209 и ФЗ-263.

Портал «УК Осетия» выступает в двух ролях:
- **Поставщик данных** — передаёт информацию о домах, заявках, лицевых счетах.
- **Потребитель справочников** — загружает классификаторы услуг, типы помещений, реестр лицензий.

Базовая архитектура интеграции:

```
┌─────────────────────┐      SOAP/XML (mTLS)      ┌─────────────────────┐
│                     │ ◄────────────────────────► │                     │
│  Портал УК Осетия   │                            │   ГИС ЖКХ           │
│  (NestJS + BullMQ)  │                            │   api.dom.gosuslugi │
│                     │                            │                     │
└─────────┬───────────┘                            └─────────────────────┘
          │
          ▼
┌─────────────────────┐
│  Файловое хранилище  │
│  (подписанные XML)   │
└─────────────────────┘
```

### 1.2 Перечень интеграционных сценариев

| № | Сценарий | Направление | Периодичность | Приоритет |
|---|----------|-------------|---------------|-----------|
| 1 | Выгрузка реестра домов в управлении УК | → ГИС ЖКХ | Ежедневно (04:00) | High |
| 2 | Выгрузка информации по лицевым счетам | → ГИС ЖКХ | Ежедневно (06:00) | High |
| 3 | Выгрузка поданных заявок/жалоб | → ГИС ЖКХ | Real-time (при создании/изменении) | High |
| 4 | Загрузка справочников (классификаторы) | ГИС ЖКХ → | Ежедневно (03:00) | Medium |
| 5 | Синхронизация статусов лицензий УК | ГИС ЖКХ → | Ежедневно (03:30) | Medium |
| 6 | Загрузка нормативов и тарифов | ГИС ЖКХ → | Еженедельно | Low |

### 1.3 API ГИС ЖКХ

**Протокол:** SOAP 1.2 (XML) поверх HTTPS с mutual TLS (клиентский сертификат УК).

**WSDL-схемы (базовые):**
```
https://api.dom.gosuslugi.ru/eps-hcs-common/hcs-common-ws.wsdl
https://api.dom.gosuslugi.ru/eps-hcs-house-management/hcs-house-management-ws.wsdl
https://api.dom.gosuslugi.ru/eps-hcs-application/hcs-application-ws.wsdl
```

**Аутентификация:**
- Сертификат УК (КЭП — квалифицированная электронная подпись) для mTLS.
- Авторизация через ЕСИА (см. [SECURITY_PROTOCOL.md](./SECURITY_PROTOCOL.md#1-интеграция-с-есиа-госуслуги) — раздел 1).

**Версионирование:** Каждый метод имеет номер версии в namespace:
```xml
<soap:Envelope
    xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:hcs="http://dom.gosuslugi.ru/hcs-application/1.0.0">
```

### 1.4 Форматы данных

#### 1.4.1 Выгрузка реестра домов

```xml
<soap:Envelope
    xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:ns="http://dom.gosuslugi.ru/hcs-house-management/1.0.0">
  <soap:Header>
    <ns:authHeader>
      <ns:orgOgrn>1021100000001</ns:orgOgrn>
      <ns:orgInn>1513000001</ns:orgInn>
    </ns:authHeader>
  </soap:Header>
  <soap:Body>
    <ns:exportHousesRequest>
      <ns:Houses>
        <ns:House>
          <ns:HouseUniqueNumber>HOUSE-2026-001</ns:HouseUniqueNumber>
          <ns:FIASHouseGuid>a1b2c3d4-e5f6-7890-abcd-ef1234567890</ns:FIASHouseGuid>
          <ns:Status>ACTIVE</ns:Status>
          <ns:ManagementType>MANAGEMENT_ORGANIZATION</ns:ManagementType>
          <ns:StartDate>2024-01-01</ns:StartDate>
        </ns:House>
      </ns:Houses>
    </ns:exportHousesRequest>
  </soap:Body>
</soap:Envelope>
```

#### 1.4.2 Выгрузка заявки/жалобы

```xml
<soap:Envelope
    xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:ns="http://dom.gosuslugi.ru/hcs-application/1.0.0">
  <soap:Body>
    <ns:exportApplicationRequest>
      <ns:Application>
        <ns:ApplicationNumber>UKO-2026-00001</ns:ApplicationNumber>
        <ns:CreationDate>2026-05-17T10:30:00+03:00</ns:CreationDate>
        <ns:CategoryCode>AVARIA</ns:CategoryCode>
        <ns:SubCategoryCode>HOT_WATER_LEAK</ns:SubCategoryCode>
        <ns:Status>IN_WORK</ns:Status>
        <ns:Description>Течь трубы горячего водоснабжения в подвале, корпус 2, подъезд 3</ns:Description>
        <ns:Address>
          <ns:FIASHouseGuid>a1b2c3d4-e5f6-7890-abcd-ef1234567890</ns:FIASHouseGuid>
          <ns:ApartmentNumber>45</ns:ApartmentNumber>
        </ns:Address>
        <ns:ApplicantInfo>
          <ns:LastName>Иванов</ns:LastName>
          <ns:FirstName>Иван</ns:FirstName>
          <ns:MiddleName>Иванович</ns:MiddleName>
          <ns:Phone>+79281234567</ns:Phone>
        </ns:ApplicantInfo>
        <ns:PlannedCompletion>2026-05-18T18:00:00+03:00</ns:PlannedCompletion>
      </ns:Application>
    </ns:exportApplicationRequest>
  </soap:Body>
</soap:Envelope>
```

#### 1.4.3 Ответ от ГИС ЖКХ

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ns:exportApplicationResponse xmlns:ns="http://dom.gosuslugi.ru/hcs-application/1.0.0">
      <ns:Result>
        <ns:Status>ACCEPTED</ns:Status>
        <ns:MessageId>GUID-FROM-GIS-12345</ns:MessageId>
        <ns:Timestamp>2026-05-17T10:30:15+03:00</ns:Timestamp>
      </ns:Result>
      <ns:Errors/>
    </ns:exportApplicationResponse>
  </soap:Body>
</soap:Envelope>
```

### 1.5 SOAP-клиент в NestJS

```typescript
// src/modules/integration/gis-jkh/gis-jkh.client.ts
import { Injectable, Logger } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import * as soap from 'soap';
import { readFileSync } from 'node:fs';

interface GisJkhConfig {
  wsdlUrl: string;
  certPath: string;
  keyPath: string;
  caPath: string;
  orgOgrn: string;
  orgInn: string;
}

@Injectable()
export class GisJkhSoapClient {
  private readonly logger = new Logger(GisJkhSoapClient.name);
  private client: soap.Client | null = null;

  constructor(private readonly config: ConfigService) {}

  async onModuleInit(): Promise<void> {
    const cfg = this.getConfig();
    this.client = await soap.createClientAsync(cfg.wsdlUrl, {
      wsdl_options: {
        cert: readFileSync(cfg.certPath),
        key: readFileSync(cfg.keyPath),
        ca: readFileSync(cfg.caPath),
        rejectUnauthorized: true,
      },
    });
    this.client.on('soapError', (err: Error) => {
      this.logger.error({ msg: 'SOAP error from GIS JKH', err: err.message });
    });
  }

  async sendApplication(payload: Record<string, unknown>): Promise<unknown> {
    if (!this.client) throw new Error('SOAP client not initialized');
    return this.client.exportApplicationAsync(payload);
  }

  private getConfig(): GisJkhConfig {
    return {
      wsdlUrl: this.config.getOrThrow('GIS_JKH_WSDL_URL'),
      certPath: this.config.getOrThrow('GIS_JKH_CERT_PATH'),
      keyPath: this.config.getOrThrow('GIS_JKH_KEY_PATH'),
      caPath: this.config.getOrThrow('GIS_JKH_CA_PATH'),
      orgOgrn: this.config.getOrThrow('GIS_JKH_ORG_OGRN'),
      orgInn: this.config.getOrThrow('GIS_JKH_ORG_INN'),
    };
  }
}
```

### 1.6 Обработка ошибок и retry

```
┌──────────┐     Network error      ┌────────────┐
│  Попытка 1│ ──────────────────►   │  Wait 30s  │
│           │                       │            │
│  Попытка 2│ ◄──────────────────  │  Backoff   │
│           │      Wait 2min       │            │
│  Попытка 3│ ◄──────────────────  │  Backoff   │
│           │      Wait 5min       │            │
│  DLQ      │ ◄──────────────────  │  Fail      │
└──────────┘                       └────────────┘
```

**Набор ошибок:**

| Код SOAP | Тип | Действие |
|----------|-----|----------|
| `TransportError` / timeout | Сетевая ошибка | Retry (3× exponential) |
| `SOAP Fault: 400` | Ошибка валидации | Не retry, уведомить админа |
| `SOAP Fault: 422` | Невалидные данные | Не retry, логировать, audit |
| `SOAP Fault: 500` | Ошибка ГИС ЖКХ | Retry (3×), DLQ после |

**Реализация retry-декоратора:**

```typescript
// src/modules/integration/gis-jkh/gis-jkh.processor.ts
import { Processor, Process, OnWorkerEvent } from '@nestjs/bullmq';
import { Job } from 'bullmq';

@Processor('integrations')
export class GisJkhProcessor {
  @Process('send-to-gis-jkh')
  async handleExport(job: Job<{ applicationId: string }>): Promise<void> {
    try {
      const application = await this.appRepo.findOne(job.data.applicationId);
      const payload = this.transformer.toGisJkhFormat(application);
      const result = await this.gisJkhClient.sendApplication(payload);

      await this.auditService.record({
        type: 'integration.gis_jkh.export',
        applicationId: application.id,
        status: 'success',
        response: result,
      });
    } catch (error) {
      if (this.isValidationError(error)) {
        await this.dlqService.record({
          queue: 'integrations',
          jobId: job.id!,
          payload: job.data,
          error: error.message,
          type: 'validation',
        });
        await this.notificationService.alertAdmins({
          type: 'integration_error',
          system: 'gis_jkh',
          message: `Validation error: ${error.message}`,
        });
        return; // не retry
      }
      throw error; // retry by BullMQ
    }
  }

  private isValidationError(error: Error): boolean {
    return /400|422|SOAP Fault/.test(error.message) &&
           !/TransportError|timeout/.test(error.message);
  }

  @OnWorkerEvent('failed')
  onFailed(job: Job): void {
    this.logger.warn({
      msg: 'Job failed after all retries, moving to DLQ',
      jobId: job.id,
      attempts: job.attemptsMade,
    });
  }
}
```

**Конфигурация очереди:**

```typescript
// В модуле интеграции
BullModule.registerQueue({
  name: 'integrations',
  defaultJobOptions: {
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 30_000, // 30s → 2min → 5min (настраивается per job)
    },
    removeOnComplete: { age: 24 * 3600, count: 100 },
    removeOnFail: { age: 7 * 24 * 3600 },
  },
});
```

---

## 2. Интеграция через СМЭВ

### 2.1 Протокол и общие положения

СМЭВ 3.x — Система межведомственного электронного взаимодействия. Обеспечивает обмен данными между ГИС и ведомствами (ФНС, Росреестр, ПФР, МВД).

**Протокол:** REST + JSON (рекомендуемый) или SOAP 1.2.
**Транспорт:** HTTPS с mutual TLS (сертификат оператора ГИС — МинЖКХ РСО-А).
**Формат обмена:** Асинхронный (request → очередь СМЭВ → callback).

```
┌──────────────┐    1. SendRequest     ┌──────────────┐    2. Forward     ┌──────────┐
│              │ ────────────────────► │              │ ───────────────► │          │
│  УК Осетия   │                       │    СМЭВ 3.x   │                  │ Ведомство │
│  (NestJS)    │ ◄──────────────────── │              │ ◄─────────────── │  (ФНС)   │
│              │    4. Callback        └──────────────┘    3. Response    └──────────┘
└──────────────┘
```

### 2.2 Виды запросов

| ID сценария | Поставщик | Запрос | Ответ |
|-------------|-----------|--------|-------|
| `SMEV_UK_INFO` | ФНС | ИНН/ОГРН УК | Реквизиты, статус, ЕГРЮЛ |
| `SMEV_PROPERTY` | Росреестр | Кадастровый номер | Площадь, этаж, собственники |
| `SMEV_CITIZEN_VERIFY` | ПФР/ФНС | СНИЛС + ФИО | Верификация + страховой номер |
| `SMEV_LICENSE` | Минстрой | ОГРН УК | Статус лицензии |

### 2.3 Формат запроса/ответа СМЭВ 3.x (REST)

**Запрос:**

```json
POST /api/v1/smev/send HTTP/1.1
Content-Type: application/json
X-SMEV-Method: SMEV_UK_INFO
X-SMEV-MessageId: 550e8400-e29b-41d4-a716-446655440000

{
  "sender": {
    "mnemonic": "UK_OSETIA",
    "inn": "1515000001",
    "ogrn": "1021100000001"
  },
  "recipient": {
    "mnemonic": "FNS"
  },
  "request": {
    "type": "EGRUL_INFO",
    "params": {
      "inn": "1513000001",
      "ogrn": "1021100000001",
      "requestReason": "VERIFICATION_OF_MANAGEMENT_ORGANIZATION"
    }
  },
  "replyTo": "https://uk-osetia.ru/api/v1/integrations/smev/callback"
}
```

**Ответ (callback):**

```json
POST /api/v1/integrations/smev/callback HTTP/1.1
Content-Type: application/json
X-SMEV-MessageId: 550e8400-e29b-41d4-a716-446655440000
X-SMEV-Timestamp: 2026-05-17T10:31:00+03:00

{
  "sender": {
    "mnemonic": "FNS"
  },
  "recipient": {
    "mnemonic": "UK_OSETIA"
  },
  "response": {
    "status": "SUCCESS",
    "data": {
      "ogrn": "1021100000001",
      "inn": "1513000001",
      "fullName": "ООО УК «Дом Комфорт»",
      "legalAddress": "г. Владикавказ, ул. Ленина, д. 10",
      "status": "ACTIVE",
      "registrationDate": "2018-03-15",
      "headPosition": "Генеральный директор",
      "headName": "Петров Пётр Петрович"
    }
  },
  "signature": "base64-encoded-signature-value"
}
```

### 2.4 Архитектура модуля интеграции в NestJS

```
src/modules/integration/
├── integration.module.ts
├── smev/
│   ├── smev.service.ts              # Формирование и отправка запросов
│   ├── smev.http-client.ts          # HTTP-клиент с mutual TLS
│   ├── smev.transformer.ts          # Преобразование ответов → DTO
│   ├── smev.callback.controller.ts  # Приём callback'ов от СМЭВ
│   ├── smev.signature.service.ts    # Подписание/верификация ЭП
│   └── dto/
│       ├── smev-request.dto.ts
│       └── smev-response.dto.ts
├── gis-jkh/
│   ├── gis-jkh.client.ts
│   ├── gis-jkh.processor.ts
│   ├── gis-jkh.transformer.ts
│   └── gis-jkh.scheduler.ts
├── fias/
│   ├── fias.service.ts
│   ├── fias.sync.processor.ts
│   └── fias.parser.ts
└── webhook/
    ├── webhook.controller.ts
    └── webhook.service.ts
```

```typescript
// src/modules/integration/integration.module.ts
import { Module } from '@nestjs/common';
import { BullModule } from '@nestjs/bullmq';
import { HttpModule } from '@nestjs/axios';
import { SmevService } from './smev/smev.service';
import { SmevHttpClient } from './smev/smev-http.client';
import { SmevTransformer } from './smev/smev.transformer';
import { SmevCallbackController } from './smev/smev-callback.controller';
import { GisJkhSoapClient } from './gis-jkh/gis-jkh.client';
import { GisJkhProcessor } from './gis-jkh/gis-jkh.processor';
import { FiasService } from './fias/fias.service';
import { FiasSyncProcessor } from './fias/fias-sync.processor';

@Module({
  imports: [
    BullModule.registerQueue({ name: 'integrations' }),
    HttpModule.register({
      timeout: 30_000,
      maxRedirects: 3,
    }),
  ],
  controllers: [SmevCallbackController],
  providers: [
    SmevService,
    SmevHttpClient,
    SmevTransformer,
    GisJkhSoapClient,
    GisJkhProcessor,
    FiasService,
    FiasSyncProcessor,
  ],
  exports: [SmevService, FiasService],
})
export class IntegrationModule {}
```

### 2.5 SmevService — отправка запроса

```typescript
// src/modules/integration/smev/smev.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { InjectQueue } from '@nestjs/bullmq';
import { Queue } from 'bullmq';
import { v4 as uuid } from 'uuid';

interface SmevRequest {
  method: string;
  recipientMnemonic: string;
  payload: Record<string, unknown>;
  callbackUrl: string;
}

interface SmevPendingRequest {
  messageId: string;
  method: string;
  status: 'pending' | 'processing' | 'completed' | 'failed';
  createdAt: Date;
  completedAt?: Date;
  response?: unknown;
}

@Injectable()
export class SmevService {
  private readonly logger = new Logger(SmevService.name);

  constructor(
    @InjectQueue('integrations') private readonly queue: Queue,
    private readonly httpClient: SmevHttpClient,
    private readonly transformer: SmevTransformer,
    @InjectRedis() private readonly redis: Redis,
  ) {}

  async sendRequest(request: SmevRequest): Promise<string> {
    const messageId = uuid();
    const envelope = {
      messageId,
      sender: {
        mnemonic: 'UK_OSETIA',
        inn: process.env.SMEV_SENDER_INN,
        ogrn: process.env.SMEV_SENDER_OGRN,
      },
      recipient: { mnemonic: request.recipientMnemonic },
      request: request.payload,
      replyTo: request.callbackUrl,
    };

    // Сохраняем pending-запрос
    await this.redis.set(
      `smev:pending:${messageId}`,
      JSON.stringify({
        messageId,
        method: request.method,
        status: 'pending',
        createdAt: new Date(),
      } satisfies SmevPendingRequest),
      'EX',
      86_400, // TTL 24 часа
    );

    // Отправляем в СМЭВ
    await this.httpClient.post('/api/v1/smev/send', envelope);

    this.logger.log({
      msg: 'SMEV request sent',
      messageId,
      method: request.method,
      recipient: request.recipientMnemonic,
    });

    return messageId;
  }

  async processCallback(
    messageId: string,
    response: Record<string, unknown>,
  ): Promise<void> {
    const raw = await this.redis.get(`smev:pending:${messageId}`);
    if (!raw) {
      this.logger.warn({ msg: 'Unknown SMEV callback', messageId });
      return;
    }

    const pending = JSON.parse(raw) as SmevPendingRequest;
    pending.status = 'completed';
    pending.completedAt = new Date();
    pending.response = response;

    await this.redis.set(
      `smev:completed:${messageId}`,
      JSON.stringify(pending),
      'EX',
      7 * 86_400, // хранить 7 дней
    );
    await this.redis.del(`smev:pending:${messageId}`);

    // Трансформируем и публикуем событие
    const dto = this.transformer.toDomain(response);
    await this.queue.add('process_smev_callback', {
      messageId,
      method: pending.method,
      data: dto,
    });
  }
}
```

### 2.6 SmevHttpClient — mutual TLS

```typescript
// src/modules/integration/smev/smev-http.client.ts
import { Injectable } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { ConfigService } from '@nestjs/config';
import { readFileSync } from 'node:fs';
import { Agent } from 'node:https';
import { lastValueFrom } from 'rxjs';

@Injectable()
export class SmevHttpClient {
  private readonly agent: Agent;

  constructor(
    private readonly http: HttpService,
    config: ConfigService,
  ) {
    this.agent = new Agent({
      cert: readFileSync(config.getOrThrow('SMEV_CERT_PATH')),
      key: readFileSync(config.getOrThrow('SMEV_KEY_PATH')),
      ca: readFileSync(config.getOrThrow('SMEV_CA_PATH')),
      rejectUnauthorized: true,
      keepAlive: true,
    });
  }

  async post(path: string, body: unknown): Promise<unknown> {
    const url = `${this.baseUrl}${path}`;
    const { data } = await lastValueFrom(
      this.http.post(url, body, {
        httpsAgent: this.agent,
        headers: {
          'Content-Type': 'application/json',
          'X-SMEV-MessageId': (body as any).messageId,
        },
      }),
    );
    return data;
  }

  private get baseUrl(): string {
    return process.env.SMEV_BASE_URL;
  }
}
```

### 2.7 SmevCallbackController

```typescript
// src/modules/integration/smev/smev-callback.controller.ts
import { Controller, Post, Body, Headers, HttpCode } from '@nestjs/common';
import { ApiTags, ApiOperation } from '@nestjs/swagger';
import { SmevService } from './smev.service';
import { Public } from '../../auth/decorators/public.decorator';

@ApiTags('Интеграции / СМЭВ')
@Controller('api/v1/integrations/smev')
export class SmevCallbackController {
  constructor(private readonly smevService: SmevService) {}

  @Public() // аутентификация через client certificate (mTLS)
  @Post('callback')
  @HttpCode(200)
  @ApiOperation({ summary: 'Приём callback от СМЭВ' })
  async handleCallback(
    @Body() body: Record<string, unknown>,
    @Headers('X-SMEV-MessageId') messageId: string,
  ): Promise<{ status: string }> {
    await this.smevService.processCallback(messageId, body);
    return { status: 'accepted' };
  }
}
```

### 2.8 Retry-политика для СМЭВ

| Параметр | Значение |
|----------|----------|
| Timeout синхронного вызова | 30 секунд |
| Timeout ожидания callback | 24 часа (храним pending в Redis) |
| Retry при network error | 3 попытки (5s, 30s, 2min) |
| Dead letter queue | После 3 ошибок, уведомление админу |
| Обработка дубликатов callback | Идемпотентность по `X-SMEV-MessageId` |

---

## 3. Синхронизация справочников

### 3.1 ФИАС (адресный классификатор)

ФИАС — Федеральная информационная адресная система. Поставляется в формате ГАР (Государственный адресный реестр).

#### 3.1.1 Первоначальная загрузка (initial load)

**Источник:** `https://fias.nalog.ru/opendata/GAR_XML.zip`

**Процесс:**
1. Скачать полный дамп (XML-архив ~3 ГБ).
2. Распарсить иерархические элементы (регионы → районы → города → улицы → дома).
3. Записать в таблицу `fias_entries` batch-insert (по 1000 записей).
4. Построить индексы.

**Схема таблицы:**

```sql
-- Таблица адресных объектов ФИАС (ГАР)
CREATE TABLE fias_entries (
    aoguid          UUID PRIMARY KEY,          -- Глобальный уникальный ID адресного объекта
    aolevel         INTEGER NOT NULL,           -- Уровень: 1=регион, 3=район, 4=город, 6=улица, 7=дом, 8=квартира
    formalname      VARCHAR(255) NOT NULL,      -- Официальное наименование
    shortname       VARCHAR(50) NOT NULL,       -- Сокращение (г, р-н, ул, пр-кт, д)
    parentguid      UUID REFERENCES fias_entries(aoguid),  -- Родительский объект
    postalcode      VARCHAR(20),                -- Почтовый индекс
    okato           VARCHAR(20),                -- Код ОКАТО
    oktmo           VARCHAR(20),                -- Код ОКТМО
    ifnsfl          VARCHAR(10),                -- Код ИФНС для ФЛ
    ifnsul          VARCHAR(10),                -- Код ИФНС для ЮЛ
    region_code     INTEGER NOT NULL DEFAULT 15, -- Код региона (15 = РСО-Алания)
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE
);

-- Индекс для полнотекстового поиска (русский язык)
CREATE INDEX idx_fias_search
    ON fias_entries
    USING GIN (to_tsvector('russian', formalname));

-- Индекс для поиска по уровню + региону
CREATE INDEX idx_fias_level_region
    ON fias_entries (region_code, aolevel);

-- Индекс для иерархического поиска (родитель → дети)
CREATE INDEX idx_fias_parent
    ON fias_entries (parentguid)
    WHERE parentguid IS NOT NULL;
```

**Search-запрос (автодополнение адреса):**

```typescript
async function searchAddress(query: string, level?: number): Promise<FiasEntry[]> {
  const qb = this.fiasRepo.createQueryBuilder('f')
    .where(`to_tsvector('russian', f.formalname) @@ plainto_tsquery('russian', :query)`)
    .andWhere('f.is_active = true')
    .setParameter('query', query);

  if (level !== undefined) {
    qb.andWhere('f.aolevel = :level', { level });
  }

  return qb
    .orderBy('f.aolevel')
    .addOrderBy('f.formalname')
    .limit(20)
    .getMany();
}
```

#### 3.1.2 Ежедневная синхронизация (daily diff)

**Источник:** `https://fias.nalog.ru/opendata/GAR_DIFF_XML_{YYYYMMDD}.zip`

**Логика:**
1. Загрузить diff-пакет за текущую дату.
2. Применить изменения (INSERT/UPSERT для новых, DELETE для устаревших).

```typescript
// src/modules/integration/fias/fias-sync.processor.ts
@Processor('integrations')
export class FiasSyncProcessor {
  @Process('sync_fias')
  async handleFiasSync(job: Job): Promise<void> {
    this.logger.log('Starting FIAS daily sync');

    const diffUrl = this.buildDiffUrl();
    const archive = await this.http.downloadFile(diffUrl);
    const entries = await this.fiasParser.parseDiffArchive(archive);

    const batchSize = 1000;
    for (let i = 0; i < entries.length; i += batchSize) {
      const batch = entries.slice(i, i + batchSize);
      await this.fiasRepo.upsert(batch, ['aoguid']);
    }

    this.logger.log({
      msg: 'FIAS daily sync completed',
      inserted: entries.filter(e => e.operation === 'INSERT').length,
      updated: entries.filter(e => e.operation === 'UPDATE').length,
      deleted: entries.filter(e => e.operation === 'DELETE').length,
    });
  }

  private buildDiffUrl(): string {
    const today = new Date().toISOString().slice(0, 10).replace(/-/g, '');
    return `https://fias.nalog.ru/opendata/GAR_DIFF_XML_${today}.zip`;
  }
}
```

#### 3.1.3 Расписание синхронизации

```typescript
// src/modules/integration/gis-jkh/gis-jkh.scheduler.ts
import { Injectable } from '@nestjs/common';
import { Cron, CronExpression } from '@nestjs/schedule';
import { InjectQueue } from '@nestjs/bullmq';
import { Queue } from 'bullmq';

@Injectable()
export class IntegrationScheduler {
  constructor(
    @InjectQueue('integrations') private readonly queue: Queue,
  ) {}

  @Cron('0 3 * * *') // каждый день в 03:00
  async syncFias(): Promise<void> {
    await this.queue.add('sync_fias', {}, {
      priority: 5,
      removeOnComplete: { age: 7 * 24 * 3600 },
    });
  }

  @Cron('0 4 * * *') // каждый день в 04:00
  async syncGisHousing(): Promise<void> {
    await this.queue.add('sync_gis_housing', {}, {
      priority: 5,
    });
  }

  @Cron('30 3 * * *') // каждый день в 03:30
  async syncUkRegistry(): Promise<void> {
    await this.queue.add('sync_uk_registry', {}, {
      priority: 10,
    });
  }
}
```

### 3.2 ЕГРН (кадастровый учёт)

Запросы в ЕГРН выполняются **исключительно через СМЭВ** (сервис Росреестра). Прямого API у ЕГРН нет.

**Сценарий:** При добавлении нового помещения в лицевой счёт.

**Запрос через СМЭВ:**

```json
{
  "request": {
    "type": "EGRN_PROPERTY_INFO",
    "params": {
      "cadastralNumber": "15:01:0102001:1234",
      "requestReason": "REGISTRATION_OF_PREMISE_IN_HOUSING_SYSTEM",
      "extractType": "BASIC_INFO"
    }
  }
}
```

**Ответ (заполнение данных помещения):**

```typescript
// После получения callback от СМЭВ
async function enrichPremiseFromEgcn(
  premiseId: string,
  egcnData: EgcnResponse,
): Promise<void> {
  await this.premiseRepo.update(premiseId, {
    cadastralNumber: egcnData.cadastralNumber,
    totalArea: egcnData.totalArea,
    floor: egcnData.floor,
    purpose: egcnData.purpose,           // жилое/нежилое
    cadastralValue: egcnData.cadastralValue,
    ownershipForm: egcnData.ownershipForm,
    egcnVerifiedAt: new Date(),
  });

  await this.auditService.record({
    type: 'integration.egrn.enrich',
    premiseId,
    cadastralNumber: egcnData.cadastralNumber,
  });
}
```

### 3.3 Реестр УК (Минстрой / ГИС ЖКХ)

**Ежедневная синхронизация** списка лицензированных УК с ГИС ЖКХ.

```typescript
// src/modules/integration/gis-jkh/gis-jkh.processor.ts
@Process('sync_uk_registry')
async handleUkRegistrySync(job: Job): Promise<void> {
  const licenses = await this.gisJkhClient.getLicenseRegistry();

  for (const license of licenses) {
    const tenant = await this.tenantRepo.findOneBy({ ogrn: license.orgOgrn });

    if (!tenant) {
      // Новая УК — создаём запись, но не активируем (нужна ручная верификация)
      await this.tenantRepo.createPending({
        ogrn: license.orgOgrn,
        inn: license.orgInn,
        fullName: license.orgFullName,
        licenseNumber: license.licenseNumber,
        licenseStatus: license.status,
        licenseExpiry: license.expiryDate,
      });
      continue;
    }

    // Обновляем статус лицензии
    await this.tenantRepo.update(tenant.id, {
      licenseNumber: license.licenseNumber,
      licenseStatus: license.status,
      licenseExpiry: license.expiryDate,
    });

    // Автоматическая деактивация при отзыве/истечении лицензии
    if (license.status === 'REVOKED' || license.status === 'EXPIRED') {
      await this.tenantRepo.update(tenant.id, {
        status: 'suspended',
        suspendedAt: new Date(),
        suspensionReason: `License ${license.status}: ${license.licenseNumber}`,
      });

      await this.notificationService.alertTenantAdmins(tenant.id, {
        type: 'license_revoked',
        message: `Лицензия ${license.licenseNumber} ${license.status === 'REVOKED' ? 'отозвана' : 'истекла'}. Доступ к порталу приостановлен.`,
      });
    }
  }
}
```

---

## 4. Webhook'и и callback'и

### 4.1 Внешние системы → «УК Осетия»

| Входящий webhook | Маршрут | Аутентификация |
|-----------------|---------|---------------|
| СМЭВ callback | `POST /api/v1/integrations/smev/callback` | mTLS (сертификат) |
| ГИС ЖКХ уведомление | `POST /api/v1/integrations/gis-jkh/notification` | Подпись (КЭП) |
| Платёжная система | `POST /api/v1/integrations/payment/callback` | API Key + HMAC |

#### 4.1.1 Webhook-контроллер

```typescript
// src/modules/integration/webhook/webhook.controller.ts
import { Controller, Post, Body, Headers, HttpCode, UnauthorizedException } from '@nestjs/common';
import { ApiTags, ApiOperation } from '@nestjs/swagger';

@ApiTags('Интеграции / Webhook')
@Controller('api/v1/integrations')
export class WebhookController {
  constructor(
    private readonly smevService: SmevService,
    private readonly gisJkhService: GisJkhNotificationService,
    private readonly paymentService: PaymentCallbackService,
    private readonly signatureService: SignatureVerificationService,
  ) {}

  @Post('smev/callback')
  @HttpCode(200)
  @ApiOperation({ summary: 'Callback от СМЭВ' })
  async smevCallback(
    @Body() body: Record<string, unknown>,
    @Headers('X-SMEV-MessageId') messageId: string,
  ): Promise<{ status: string }> {
    await this.smevService.processCallback(messageId, body);
    return { status: 'accepted' };
  }

  @Post('gis-jkh/notification')
  @HttpCode(200)
  @ApiOperation({ summary: 'Уведомление от ГИС ЖКХ' })
  async gisJkhNotification(
    @Body() body: Record<string, unknown>,
    @Headers('X-GIS-Signature') signature: string,
  ): Promise<{ status: string }> {
    const isValid = await this.signatureService.verifyGisJkh(body, signature);
    if (!isValid) throw new UnauthorizedException('Invalid signature');
    await this.gisJkhService.handleNotification(body);
    return { status: 'accepted' };
  }

  @Post('payment/callback')
  @HttpCode(200)
  @ApiOperation({ summary: 'Callback от платёжной системы' })
  async paymentCallback(
    @Body() body: Record<string, unknown>,
    @Headers('X-Payment-Signature') signature: string,
  ): Promise<{ status: string }> {
    const isValid = this.verifyHmac(body, signature, process.env.PAYMENT_WEBHOOK_SECRET!);
    if (!isValid) throw new UnauthorizedException('Invalid signature');
    await this.paymentService.handleCallback(body);
    return { status: 'accepted' };
  }

  private verifyHmac(body: unknown, signature: string, secret: string): boolean {
    const computed = crypto
      .createHmac('sha256', secret)
      .update(JSON.stringify(body))
      .digest('hex');
    return crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(computed));
  }
}
```

### 4.2 «УК Осетия» → Внешние системы

| Исходящий webhook | Триггер | Потребитель |
|------------------|---------|-------------|
| Смена статуса заявки | Статус заявки изменился | Внешний портал / ГИС ЖКХ |
| Уведомление жителя | Событие по заявке | СМЭВ (СМС-провайдер) / Email |

#### 4.2.1 Webhook-отправка

```typescript
// src/modules/integration/webhook/webhook.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { lastValueFrom } from 'rxjs';
import { v4 as uuid } from 'uuid';
import * as crypto from 'node:crypto';

interface OutgoingWebhook {
  url: string;
  secret: string;
  event: string;
  payload: Record<string, unknown>;
}

@Injectable()
export class WebhookOutgoingService {
  private readonly logger = new Logger(WebhookOutgoingService.name);

  constructor(
    private readonly http: HttpService,
    private readonly webhookRepo: WebhookSubscriptionRepo,
  ) {}

  async dispatch(event: string, payload: Record<string, unknown>): Promise<void> {
    const subscriptions = await this.webhookRepo.findActiveByEvent(event);

    for (const sub of subscriptions) {
      const body = {
        id: uuid(),
        event,
        timestamp: new Date().toISOString(),
        data: payload,
      };

      const signature = crypto
        .createHmac('sha256', sub.secret)
        .update(JSON.stringify(body))
        .digest('hex');

      try {
        await lastValueFrom(
          this.http.post(sub.callbackUrl, body, {
            headers: {
              'Content-Type': 'application/json',
              'X-Webhook-Signature': signature,
              'X-Webhook-Event': event,
            },
            timeout: 10_000,
          }),
        );

        await this.webhookRepo.recordDelivery(sub.id, { status: 'success' });
      } catch (error) {
        this.logger.error({
          msg: 'Webhook delivery failed',
          subscriptionId: sub.id,
          url: sub.callbackUrl,
          error: error.message,
        });

        await this.webhookRepo.recordDelivery(sub.id, {
          status: 'failed',
          error: error.message,
        });
      }
    }
  }
}
```

### 4.3 Очередь событий интеграций

BullMQ очередь `integrations`:

| Job | Описание | Приоритет | Retry | Периодичность |
|-----|----------|-----------|-------|---------------|
| `sync_gis_housing` | Выгрузка реестра домов и заявок в ГИС ЖКХ | 10 (low) | 3 | Daily (04:00) |
| `sync_fias` | Синхронизация адресного классификатора ФИАС | 5 (low) | 3 | Daily (03:00) |
| `send_smev_request` | Запрос данных через СМЭВ | 15 (medium) | 3 | По требованию |
| `process_smev_callback` | Обработка ответа от СМЭВ | 25 (high) | 1 | По событию |
| `sync_uk_registry` | Синхронизация реестра лицензий УК | 10 (low) | 3 | Daily (03:30) |
| `check_license_status` | Проверка истекающих лицензий | 10 (low) | 2 | Daily (05:00) |
| `send_webhook` | Отправка исходящего webhook'а | 20 (medium) | 5 | По событию |

**Конфигурация:**

```typescript
// queue.config.ts
export const INTEGRATION_QUEUE_OPTIONS = {
  name: 'integrations' as const,
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: 'exponential', delay: 5_000 },
    removeOnComplete: { age: 24 * 3600 },
    removeOnFail: { age: 7 * 24 * 3600 },
  },
};

export const INTEGRATION_JOBS = {
  SYNC_GIS_HOUSING: 'sync_gis_housing',
  SYNC_FIAS: 'sync_fias',
  SEND_SMEV_REQUEST: 'send_smev_request',
  PROCESS_SMEV_CALLBACK: 'process_smev_callback',
  SYNC_UK_REGISTRY: 'sync_uk_registry',
  CHECK_LICENSE_STATUS: 'check_license_status',
  SEND_WEBHOOK: 'send_webhook',
} as const;
```

---

## 5. Таблица: Сценарий → Система → Протокол → Периодичность

| Сценарий | Система-источник | Система-приёмник | Протокол | Периодичность | Приоритет |
|----------|-----------------|------------------|----------|---------------|-----------|
| Выгрузка реестра домов | Портал | ГИС ЖКХ | SOAP/XML (mTLS) | Ежедневно | High |
| Выгрузка заявок/жалоб | Портал | ГИС ЖКХ | SOAP/XML (mTLS) | Real-time | High |
| Выгрузка лицевых счетов | Портал | ГИС ЖКХ | SOAP/XML (mTLS) | Ежедневно | High |
| Синхронизация лицензий УК | ГИС ЖКХ | Портал | SOAP/XML (mTLS) | Ежедневно | Medium |
| Загрузка классификаторов | ГИС ЖКХ | Портал | SOAP/XML (mTLS) | Ежедневно | Medium |
| Запрос сведений об УК | ФНС (через СМЭВ) | Портал | REST/JSON (mTLS) | По запросу | Medium |
| Запрос сведений о помещении | Росреестр (СМЭВ) | Портал | REST/JSON (mTLS) | По запросу | Low |
| Верификация жителя | ПФР/ФНС (СМЭВ) | Портал | REST/JSON (mTLS) | По запросу | Medium |
| Синхронизация ФИАС (адреса) | ФИАС (ГАР) | Портал | XML (zip) | Ежедневно | High |
| Обогащение из ЕГРН | Росреестр (СМЭВ) | Портал | REST/JSON | По запросу | Low |
| Отправка уведомлений | Портал | СМС/Email | HTTP/API | Real-time | Medium |
| Уведомление о смене статуса | Портал | Webhook внешней системы | HTTP/JSON | Real-time | Low |

---

## 6. Sequence-диаграммы

### 6.1 Выгрузка заявки в ГИС ЖКХ (real-time)

```mermaid
sequenceDiagram
    participant Житель
    participant Портал as Портал УК Осетия
    participant Queue as BullMQ (integrations)
    participant ГИС as ГИС ЖКХ

    Житель->>Портал: POST /api/v1/applications
    Портал->>Portfolio: Создать заявку (ApplicationCreated event)
    Портал->>Queue: add('send-to-gis-jkh', { applicationId })

    Queue->>Портал: Process job
    Портал->>ГИС: SOAP/XML: exportApplicationRequest
    alt Успех
        ГИС-->>Портал: 200 OK (MessageId, Status=ACCEPTED)
        Портал->>Портал: Запись в audit_log
        Портал->>Queue: Job complete
    else Ошибка валидации (400/422)
        ГИС-->>Портал: SOAP Fault
        Портал->>Портал: Логирование + уведомление админу
        Портал->>Queue: Job complete (no retry)
    else Network error / timeout
        ГИС--xПортал: TransportError
        Портал->>Queue: Retry (exponential backoff)
        Note over Queue,ГИС: Попытка 2 (30s), Попытка 3 (2min)
        Queue->>Queue: После 3 ошибок → DLQ
        Queue->>Портал: Уведомление админу
    end
```

### 6.2 Запрос через СМЭВ (асинхронный с callback)

```mermaid
sequenceDiagram
    participant Модератор as Модератор МинЖКХ
    participant Портал as Портал УК Осетия
    participant Queue as BullMQ
    participant Redis as Redis (pending)
    participant СМЭВ as СМЭВ 3.x
    participant Ведомство as ФНС / Росреестр

    Модератор->>Портал: Запрос данных об УК (ИНН)
    Портал->>Портал: Формирование SMEV-envelope
    Портал->>Redis: SET smev:pending:{messageId}
    Портал->>СМЭВ: POST /api/v1/smev/send (request + replyTo)

    СМЭВ->>Ведомство: Forward request
    Note over Ведомство: Обработка запроса...
    Ведомство-->>СМЭВ: Response data

    СМЭВ->>Портал: POST /api/v1/integrations/smev/callback
    Портал->>Redis: GET smev:pending:{messageId}
    Портал->>Redis: DEL pending + SET completed
    Портал->>Queue: add('process_smev_callback', { method, data })

    Queue->>Портал: Transform SMEV → Domain DTO
    Портал->>Портал: Обновление данных УК
    Портал-->>Модератор: Response (реквизиты УК)
```

### 6.3 Синхронизация ФИАС (initial load)

```mermaid
sequenceDiagram
    participant Scheduler as Cron (03:00)
    participant Queue as BullMQ
    participant Портал as Портал УК Осетия
    participant FIAS as ФИАС (nalog.ru)
    participant DB as PostgreSQL (fias_entries)

    Scheduler->>Queue: add('sync_fias')

    Queue->>Портал: Process job
    Портал->>Портал: Проверка: initial load или daily diff?

    alt Initial load (первый запуск)
        Портал->>FIAS: GET GAR_XML.zip (полный дамп ~3GB)
        FIAS-->>Портал: ZIP-архив
        Портал->>Портал: Распаковка, парсинг XML
        loop Batch insert (1000 записей)
            Портал->>DB: INSERT INTO fias_entries (batch)
        end
        Портал->>DB: CREATE INDEX idx_fias_search (GIN)
        Портал->>DB: CREATE INDEX idx_fias_parent
        Портал->>Queue: Job complete
    else Daily diff
        Портал->>FIAS: GET GAR_DIFF_XML_{YYYYMMDD}.zip
        FIAS-->>Портал: ZIP-архив (diff)
        Портал->>Портал: Парсинг (INSERT/UPDATE/DELETE)
        loop Batch upsert (1000 записей)
            Портал->>DB: UPSERT INTO fias_entries
        end
        Портал->>DB: DELETE expired entries
        Портал->>Queue: Job complete
    end
```

---

## Приложение A: Классы ошибок

```typescript
// src/modules/integration/common/errors.ts

export class IntegrationError extends Error {
  constructor(
    message: string,
    public readonly system: IntegrationSystem,
    public readonly retryable: boolean,
    public readonly code: string,
    public readonly details?: Record<string, unknown>,
  ) {
    super(message);
    this.name = 'IntegrationError';
  }
}

export enum IntegrationSystem {
  GIS_JKH = 'GIS_JKH',
  SMEV = 'SMEV',
  FIAS = 'FIAS',
  EGRN = 'EGRN',
  PAYMENT = 'PAYMENT',
}

export class NetworkError extends IntegrationError {
  constructor(system: IntegrationSystem, message: string) {
    super(message, system, true, 'NETWORK_ERROR');
    this.name = 'NetworkError';
  }
}

export class ValidationError extends IntegrationError {
  constructor(system: IntegrationSystem, message: string, details?: Record<string, unknown>) {
    super(message, system, false, 'VALIDATION_ERROR', details);
    this.name = 'ValidationError';
  }
}

export class TimeoutError extends IntegrationError {
  constructor(system: IntegrationSystem, timeoutMs: number) {
    super(`Timeout after ${timeoutMs}ms`, system, true, 'TIMEOUT');
    this.name = 'TimeoutError';
  }
}

export class AuthenticationError extends IntegrationError {
  constructor(system: IntegrationSystem, message: string) {
    super(message, system, false, 'AUTH_ERROR');
    this.name = 'AuthenticationError';
  }
}
```

## Приложение Б: Настройка окружения

```bash
# .env.integration

# === ГИС ЖКХ ===
GIS_JKH_WSDL_URL=https://api.dom.gosuslugi.ru/eps-hcs-application/hcs-application-ws.wsdl
GIS_JKH_CERT_PATH=/etc/certs/gis-jkh/client.crt
GIS_JKH_KEY_PATH=/etc/certs/gis-jkh/client.key
GIS_JKH_CA_PATH=/etc/certs/gis-jkh/ca.crt
GIS_JKH_ORG_OGRN=1021100000001
GIS_JKH_ORG_INN=1515000001

# === СМЭВ ===
SMEV_BASE_URL=https://smev3.gosuslugi.ru
SMEV_CERT_PATH=/etc/certs/smev/client.crt
SMEV_KEY_PATH=/etc/certs/smev/client.key
SMEV_CA_PATH=/etc/certs/smev/ca.crt
SMEV_SENDER_INN=1515000001
SMEV_SENDER_OGRN=1021100000001
SMEV_CALLBACK_BASE=https://uk-osetia.ru/api/v1/integrations/smev/callback

# === Webhook ===
PAYMENT_WEBHOOK_SECRET=s3cr3t-p4yment-w3bh00k-s3cr3t

# === FIAS ===
FIAS_DIFF_URL_TEMPLATE=https://fias.nalog.ru/opendata/GAR_DIFF_XML_
FIAS_FULL_URL=https://fias.nalog.ru/opendata/GAR_XML.zip
```

## Приложение В: Аудит интеграций

Все интеграционные операции обязаны записываться в `audit_log` (см. [SECURITY_PROTOCOL.md](./SECURITY_PROTOCOL.md#3-immutable-audit-log):

```sql
-- Пример записи аудита интеграции
INSERT INTO audit_log (table_name, operation, new_data, performed_by, hash, prev_hash)
VALUES (
    'integration_log',
    'I',
    jsonb_build_object(
        'type', 'integration.gis_jkh.export',
        'application_id', '550e8400-e29b-41d4-a716-446655440000',
        'system', 'GIS_JKH',
        'request', '<soap:Envelope>...</soap:Envelope>'::text,
        'response_status', 'ACCEPTED',
        'message_id', 'GUID-FROM-GIS-12345'
    ),
    '00000000-0000-0000-0000-000000000000'::uuid,  -- system user
    'generated_hash',
    'prev_hash_value'
);
```

## Приложение Г: ЕСИА — short reference

Аутентификация через ЕСИА (Госуслуги) полностью покрыта в [SECURITY_PROTOCOL.md §1](./SECURITY_PROTOCOL.md#1-интеграция-с-есиа-госуслуги).

**Ключевые точки соприкосновения с интеграциями:**
- Авторизация SOAP-запросов в ГИС ЖКХ использует ЕСИА-токен в заголовке.
- СМЭВ-запросы аутентифицируются через сертификат оператора, но содержат ЕСИА-oid пользователя, инициировавшего запрос.
- Webhook'и внешних систем могут содержать ЕСИА-идентификаторы жителей для верификации.

---

*Документ утверждён архитектурным комитетом. Версия 1.0.*
