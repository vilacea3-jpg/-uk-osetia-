# SECURITY PROTOCOL — Портал «УК Осетия»

> Государственная информационная система Республики Северная Осетия — Алания
> Уровень защищённости: **УЗ-1** (ГИС 1 класса)
> Нормативная база: ФЗ-152, ФЗ-149, Приказ ФСТЭК №17, Методика оценки угроз ФСТЭК, 152-ФЗ о ГИС

---

## Содержание

1. [Интеграция с ЕСИА (Госуслуги)](#1-интеграция-с-есиа-госуслуги)
2. [Row-Level Security (RLS) Policy](#2-row-level-security-rls-policy)
3. [Immutable Audit Log](#3-immutable-audit-log)
4. [Защита ПДн (ФЗ-152)](#4-защита-пдн-фз-152)
5. [2FA для УК](#5-2fa-для-ук)
6. [Session Management](#6-session-management)
7. [Rate Limiting](#7-rate-limiting)
8. [WAF и защита инфраструктуры](#8-waf-и-защита-инфраструктуры)
9. [Управление ключами](#9-управление-ключами)
10. [Security Headers](#10-security-headers)
11. [Приложение A: Полные SQL-скрипты](#приложение-a-полные-sql-скрипты)
12. [Приложение Б: Compliance Matrix](#приложение-б-compliance-matrix)

---

## 1. Интеграция с ЕСИА (Госуслуги)

### 1.1. OIDC Flow: Authorization Code + PKCE

```
Browser                              Next.js (BFF)                     ESIA (Госуслуги)
  │                                      │                                  │
  │  1. GET /api/auth/esia/login         │                                  │
  │ ─────────────────────────────────►   │                                  │
  │                                      │  2. GET /esia/oauth/authorize    │
  │                                      │  ?response_type=code            │
  │                                      │  &client_id={client_id}         │
  │                                      │  &redirect_uri={redirect}       │
  │                                      │  &scope=openid+id_doc+snils     │
  │                                      │  &state={state}                 │
  │                                      │  &code_challenge={S256(SHA256)} │
  │                                      │  &code_challenge_method=S256    │
  │                                      │ ────────────────────────────►   │
  │                                      │                                  │
  │  3. Redirect to ESIA login           │                                  │
  │ ◄─────────────────────────────────   │                                  │
  │                                      │                                  │
  │  ─── User authenticates on ESIA ──►  │                                  │
  │                                      │                                  │
  │  4. Callback: GET /api/auth/esia/callback?code={code}&state={state}     │
  │ ◄─────────────────────────────────── │                                  │
  │                                      │  5. POST /esia/oauth/token      │
  │                                      │  grant_type=authorization_code  │
  │                                      │  code={code}                    │
  │                                      │  code_verifier={verifier}       │
  │                                      │  client_assertion={JWT}         │
  │                                      │ ────────────────────────────►   │
  │                                      │                                  │
  │                                      │  6. {access_token, id_token,    │
  │                                      │     refresh_token}              │
  │                                      │ ◄────────────────────────────   │
  │                                      │                                  │
  │                                      │  7. GET /esia/rs/prns/          │
  │                                      │  Authorization: Bearer {token}  │
  │                                      │ ────────────────────────────►   │
  │                                      │                                  │
  │                                      │  8. UserInfo (СНИЛС, email,     │
  │                                      │     phone, ФИО)                 │
  │                                      │ ◄────────────────────────────   │
  │                                      │                                  │
  │  9. Set session cookie (httpOnly)    │                                  │
  │ ◄─────────────────────────────────   │                                  │
```

### 1.2. PKCE Code Challenge Generation

```typescript
// src/auth/esia/esia-pkce.service.ts
import { randomBytes, createHash } from 'node:crypto';

export class EsiaPkceService {
  generateCodeVerifier(): string {
    return randomBytes(32)
      .toString('base64url');
  }

  generateCodeChallenge(verifier: string): string {
    return createHash('sha256')
      .update(verifier)
      .digest('base64url');
  }

  generateState(): string {
    return randomBytes(16).toString('hex');
  }
}
```

### 1.3. Client Assertion (JWT для ESIA)

```typescript
// src/auth/esia/esia-client-assertion.service.ts
import { sign, type SignOptions } from 'jsonwebtoken';

export class EsiaClientAssertionService {
  private readonly clientId: string;
  private readonly privateKey: string; // RSA key from Vault

  generateAssertion(): string {
    const now = Math.floor(Date.now() / 1000);
    const payload = {
      iss: this.clientId,
      sub: this.clientId,
      aud: 'https://esia.gosuslugi.ru/oauth/',
      iat: now,
      exp: now + 120, // 2 min TTL
      jti: crypto.randomUUID(),
    };
    const options: SignOptions = {
      algorithm: 'PS256', // ESIA requires GOST or PS256
      keyid: 'key-2025-01',
    };
    return sign(payload, this.privateKey, options);
  }
}
```

### 1.4. JWKS Validation

```typescript
// src/auth/esia/esia-jwks.service.ts
import { createRemoteJWKSet, jwtVerify, type JWTPayload } from 'jose';

interface EsiaTokenPayload extends JWTPayload {
  snils?: string;
  email?: string;
  phone?: string;
  name?: string;
  id_doc?: string;
}

export class EsiaJwksService {
  private readonly jwks = createRemoteJWKSet(
    new URL('https://esia.gosuslugi.ru/oauth/jwks'),
  );

  async validateIdToken(token: string): Promise<EsiaTokenPayload> {
    const { payload } = await jwtVerify<EsiaTokenPayload>(token, this.jwks, {
      issuer: 'https://esia.gosuslugi.ru/',
      audience: process.env.ESIA_CLIENT_ID,
      algorithms: ['PS256'],
    });

    if (!payload.snils) {
      throw new Error('ESIA token missing required snils claim');
    }

    return payload;
  }
}
```

### 1.5. Маппинг пользователя ЕСИА

```typescript
// src/auth/esia/esia-user-mapper.service.ts

export interface EsiaUserInfo {
  snils: string;
  email: string;
  phone: string;
  firstName: string;
  lastName: string;
  middleName?: string;
}

export interface CitizenRecord {
  id: string;
  snils_hash: string;      // SHA-256 hash for lookup
  snils_encrypted: string;  // AES-256-GCM for display
  email_encrypted: string;
  phone_encrypted: string;
  full_name: string;
  esia_oid: string;         // ESIA object ID
  esia_last_auth: Date;
}

export class EsiaUserMapper {
  map(userInfo: EsiaUserInfo): Partial<CitizenRecord> {
    return {
      snils_hash: createHash('sha256').update(userInfo.snils).digest('hex'),
      snils_encrypted: encrypt(userInfo.snils),
      email_encrypted: encrypt(userInfo.email),
      phone_encrypted: encrypt(userInfo.phone),
      full_name: `${userInfo.lastName} ${userInfo.firstName} ${userInfo.middleName ?? ''}`.trim(),
      esia_oid: userInfo.snils, // ESIA uses SNILS as OID
      esia_last_auth: new Date(),
    };
  }
}
```

### 1.6. Refresh Token Rotation

```typescript
// src/auth/esia/esia-session.service.ts

export class EsiaSessionService {
  private readonly redis: Redis;
  private readonly SESSION_TTL = 7 * 24 * 60 * 60; // 7 days

  async storeSession(session: EsiaSession): Promise<void> {
    const key = `esia:session:${session.session_id}`;
    await this.redis.set(key, JSON.stringify(session), {
      EX: this.SESSION_TTL,
    });
  }

  async rotateSession(oldSessionId: string): Promise<EsiaSession> {
    const old = await this.redis.getDel(`esia:session:${oldSessionId}`);
    if (!old) throw new Error('Session not found or already rotated');

    const session: EsiaSession = JSON.parse(old);
    session.session_id = crypto.randomUUID();
    session.rotated_at = new Date().toISOString();

    await this.storeSession(session);
    return session;
  }

  async revokeSession(sessionId: string): Promise<void> {
    await this.redis.del(`esia:session:${sessionId}`);
  }
}
```

---

## 2. Row-Level Security (RLS) Policy

### 2.1. Роли

> **Решение:** RLS реализован через функциональный подход — helper-функции `app.is_*()` и `app.current_role()`. Роли не являются PostgreSQL-native ROLE. См. `app.set_session_context()` в DATABASE_SCHEMA.mermaid.

```sql
-- Роли не создаются как PostgreSQL ROLE — используется session context.
-- Значения app.current_role(): 'resident', 'uk_operator', 'uk_admin', 'minzhkh_admin', 'auditor'
```

| Роль | Доступ | Кол-во пользователей |
|------|--------|---------------------|
| `resident_role` | Только свои заявки и данные | ~неограничено |
| `uk_operator_role` | Заявки своей УК, маскированные ПДн | ~2-5 на УК |
| `uk_admin_role` | Полные данные своей УК, управление сотрудниками | ~1 на УК |
| `minzhkh_admin_role` | Все данные (МинЖКХ), без права редактирования ПДн | ~10-20 |
| `auditor_role` | Read-only на всё | ~3-5 |

### 2.2. Контекст сессии

```sql
-- src/infrastructure/database/migrations/002_session_context.sql

CREATE SCHEMA IF NOT EXISTS app;

-- Функция установки контекста сессии
CREATE OR REPLACE FUNCTION app.set_session_context(
  p_tenant_id UUID,
  p_user_id UUID,
  p_role TEXT
) RETURNS VOID AS $$
BEGIN
  PERFORM set_config('app.current_tenant_id', p_tenant_id::TEXT, FALSE);
  PERFORM set_config('app.current_user_id', p_user_id::TEXT, FALSE);
  PERFORM set_config('app.current_role', p_role, FALSE);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Функции для проверки memberships
CREATE OR REPLACE FUNCTION app.is_citizen_of_tenant(
  p_citizen_id UUID,
  p_tenant_id UUID
) RETURNS BOOLEAN AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM citizen_tenant_link
    WHERE citizen_id = p_citizen_id
      AND tenant_id = p_tenant_id
      AND is_active = TRUE
  );
END;
$$ LANGUAGE plpgsql STABLE SECURITY DEFINER;

CREATE OR REPLACE FUNCTION app.is_staff_of_tenant(
  p_user_id UUID,
  p_tenant_id UUID
) RETURNS BOOLEAN AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM uk_staff
    WHERE user_id = p_user_id
      AND tenant_id = p_tenant_id
      AND is_active = TRUE
  );
END;
$$ LANGUAGE plpgsql STABLE SECURITY DEFINER;
```

### 2.3. RLS на критичные таблицы

#### Таблица `applications`

```sql
-- src/infrastructure/database/migrations/010_rls_applications.sql

ALTER TABLE applications ENABLE ROW LEVEL SECURITY;

-- Житель видит только свои заявки
CREATE POLICY applications_resident_select ON applications FOR SELECT
USING (app.current_role() = 'resident' AND citizen_id = app.current_user_id());

CREATE POLICY applications_resident_insert ON applications FOR INSERT
WITH CHECK (app.current_role() = 'resident' AND citizen_id = app.current_user_id());

-- Сотрудник УК видит заявки своей УК
CREATE POLICY applications_uk_select ON applications FOR SELECT
USING (app.is_tenant_staff() AND tenant_id = app.current_tenant_id());

CREATE POLICY applications_uk_insert ON applications FOR INSERT
WITH CHECK (app.is_tenant_staff() AND tenant_id = app.current_tenant_id());

CREATE POLICY applications_uk_update ON applications FOR UPDATE
USING (app.is_tenant_staff() AND tenant_id = app.current_tenant_id())
WITH CHECK (app.is_tenant_staff() AND tenant_id = app.current_tenant_id());

-- МинЖКХ видит всё
CREATE POLICY applications_minzhkh ON applications FOR ALL
USING (app.is_minzhkh_admin());

-- Аудитор только читает
CREATE POLICY applications_auditor ON applications FOR SELECT
USING (app.is_auditor());
```

#### Таблица `citizens`

```sql
-- src/infrastructure/database/migrations/011_rls_citizens.sql

ALTER TABLE citizens ENABLE ROW LEVEL SECURITY;

-- Житель видит только свои данные
CREATE POLICY citizens_resident ON citizens FOR SELECT
USING (app.current_role() = 'resident' AND id = app.current_user_id());

-- УК видит только жителей своей УК (через citizen_tenant_link)
CREATE POLICY citizens_uk_select ON citizens FOR SELECT
USING (
  app.is_tenant_staff() AND EXISTS (
    SELECT 1 FROM citizen_tenant_link ctl
    WHERE ctl.citizen_id = citizens.id
      AND ctl.tenant_id = app.current_tenant_id()
      AND ctl.is_active = TRUE
  )
);

-- Админ УК — полный доступ к жителям своей УК
CREATE POLICY citizens_uk_admin ON citizens FOR ALL
USING (
  app.is_tenant_admin() AND EXISTS (
    SELECT 1 FROM citizen_tenant_link ctl
    WHERE ctl.citizen_id = citizens.id
      AND ctl.tenant_id = app.current_tenant_id()
      AND ctl.is_active = TRUE
  )
);

-- МинЖКХ — полный доступ
CREATE POLICY citizens_minzhkh ON citizens FOR ALL
USING (app.is_minzhkh_admin());

-- Аудитор — read-only
CREATE POLICY citizens_auditor ON citizens FOR SELECT
USING (app.is_auditor());
```

#### Таблица `uk_profiles`

```sql
-- src/infrastructure/database/migrations/012_rls_uk_profiles.sql

ALTER TABLE uk_profiles ENABLE ROW LEVEL SECURITY;

-- Оператор видит только свою УК
CREATE POLICY uk_profiles_operator ON uk_profiles FOR SELECT
USING (app.is_tenant_staff() AND id = app.current_tenant_id());

-- Админ УК — полный доступ к своей УК
CREATE POLICY uk_profiles_admin ON uk_profiles FOR ALL
USING (app.is_tenant_admin() AND id = app.current_tenant_id());

-- МинЖКХ — полный доступ ко всем УК
CREATE POLICY uk_profiles_minzhkh ON uk_profiles FOR ALL
USING (app.is_minzhkh_admin());

-- Аудитор — read-only
CREATE POLICY uk_profiles_auditor ON uk_profiles FOR SELECT
USING (app.is_auditor());
```

### 2.4. NestJS Guard для установки контекста

```typescript
// src/auth/guards/rls-context.guard.ts
import {
  Injectable,
  CanActivate,
  ExecutionContext,
} from '@nestjs/common';
import { InjectDataSource } from '@nestjs/typeorm';
import { DataSource } from 'typeorm';

@Injectable()
export class RlsContextGuard implements CanActivate {
  constructor(
    @InjectDataSource('main')
    private readonly dataSource: DataSource,
  ) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const user = request.user;

    if (!user) return false;

    await this.dataSource.query(
      `SELECT app.set_session_context($1, $2, $3)`,
      [user.tenantId, user.userId, user.role],
    );

    return true;
  }
}
```

---

## 3. Immutable Audit Log

### 3.1. Структура таблицы audit_log

```sql
-- src/infrastructure/database/migrations/020_audit_schema.sql

-- Отдельная БД для аудита (создаётся на уровне кластера)
-- CREATE DATABASE audit_db;

-- В production: отдельный инстанс PostgreSQL для audit_db
-- Репликация: синхронная (synchronous_commit = on)

CREATE SCHEMA IF NOT EXISTS audit;

CREATE TABLE IF NOT EXISTS audit.audit_log (
    id              BIGSERIAL       PRIMARY KEY,
    table_name      VARCHAR(128)    NOT NULL,
    record_id       UUID            NOT NULL,
    operation       CHAR(6)         NOT NULL CHECK (operation IN ('INSERT', 'UPDATE', 'DELETE')),
    old_data        JSONB,
    new_data        JSONB,
    performed_by    UUID            NOT NULL,
    performed_at    TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    client_ip       INET,
    session_id      VARCHAR(64),
    hash            CHAR(64)        NOT NULL,   -- SHA-256 hex
    prev_hash       CHAR(64),                   -- NULL для первой записи

    CONSTRAINT fk_performed_by
        FOREIGN KEY (performed_by)
        REFERENCES main_db.public.citizens(id)
);

CREATE INDEX idx_audit_table_record ON audit.audit_log(table_name, record_id);
CREATE INDEX idx_audit_performed_at ON audit.audit_log(performed_at DESC);
CREATE INDEX idx_audit_performed_by ON audit.audit_log(performed_by);
```

### 3.2. Hash Chain

```sql
-- src/infrastructure/database/migrations/021_audit_hash_chain.sql

CREATE OR REPLACE FUNCTION audit.compute_hash(
    p_prev_hash     CHAR(64),
    p_operation     CHAR(6),
    p_old_data      JSONB,
    p_new_data      JSONB,
    p_performed_by  UUID,
    p_performed_at  TIMESTAMPTZ
) RETURNS CHAR(64) AS $$
DECLARE
    v_input TEXT;
BEGIN
    v_input := COALESCE(p_prev_hash, '') || '||' ||
               p_operation || '||' ||
               COALESCE(p_old_data::TEXT, '') || '||' ||
               COALESCE(p_new_data::TEXT, '') || '||' ||
               p_performed_by::TEXT || '||' ||
               p_performed_at::TEXT;

    RETURN encode(
        sha256(v_input::BYTEA),
        'hex'
    );
END;
$$ LANGUAGE plpgsql IMMUTABLE;

-- Функция получения предыдущего хэша для hash chain
CREATE OR REPLACE FUNCTION audit.get_prev_hash() RETURNS CHAR(64) AS $$
DECLARE
    v_last_hash CHAR(64);
BEGIN
    SELECT hash INTO v_last_hash
    FROM audit.audit_log
    ORDER BY id DESC
    LIMIT 1;

    RETURN v_last_hash;
END;
$$ LANGUAGE plpgsql STABLE;
```

### 3.3. Триггеры на критичные таблицы

```sql
-- src/infrastructure/database/migrations/022_audit_triggers.sql

CREATE OR REPLACE FUNCTION audit.audit_trigger_func() RETURNS TRIGGER AS $$
DECLARE
    v_prev_hash     CHAR(64);
    v_current_hash  CHAR(64);
    v_operation     CHAR(6);
    v_old_data      JSONB;
    v_new_data      JSONB;
    v_client_ip     INET;
    v_session_id    VARCHAR(64);
BEGIN
    IF TG_OP = 'INSERT' THEN
        v_operation := 'INSERT';
        v_old_data := NULL;
        v_new_data := row_to_json(NEW)::JSONB;
    ELSIF TG_OP = 'UPDATE' THEN
        v_operation := 'UPDATE';
        v_old_data := row_to_json(OLD)::JSONB;
        v_new_data := row_to_json(NEW)::JSONB;
    ELSIF TG_OP = 'DELETE' THEN
        v_operation := 'DELETE';
        v_old_data := row_to_json(OLD)::JSONB;
        v_new_data := NULL;
    END IF;

    -- Получаем предыдущий хэш
    v_prev_hash := audit.get_prev_hash();

    -- Получаем контекст из current_setting
    BEGIN
        v_client_ip := current_setting('app.current_client_ip')::INET;
    EXCEPTION WHEN OTHERS THEN
        v_client_ip := NULL;
    END;

    BEGIN
        v_session_id := current_setting('app.current_session_id');
    EXCEPTION WHEN OTHERS THEN
        v_session_id := NULL;
    END;

    -- Вычисляем хэш
    v_current_hash := audit.compute_hash(
        v_prev_hash,
        v_operation,
        v_old_data,
        v_new_data,
        COALESCE(current_setting('app.current_user_id')::UUID, '00000000-0000-0000-0000-000000000000'::UUID),
        NOW()
    );

    INSERT INTO audit.audit_log (
        table_name, record_id, operation, old_data, new_data,
        performed_by, client_ip, session_id, hash, prev_hash
    ) VALUES (
        TG_TABLE_NAME,
        COALESCE(NEW.id, OLD.id),
        v_operation,
        v_old_data,
        v_new_data,
        COALESCE(current_setting('app.current_user_id')::UUID, '00000000-0000-0000-0000-000000000000'::UUID),
        v_client_ip,
        v_session_id,
        v_current_hash,
        v_prev_hash
    );

    RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Применяем триггеры
CREATE TRIGGER trg_applications_audit
    AFTER INSERT OR UPDATE OR DELETE ON main_db.public.applications
    FOR EACH ROW EXECUTE FUNCTION audit.audit_trigger_func();

CREATE TRIGGER trg_citizens_audit
    AFTER INSERT OR UPDATE OR DELETE ON main_db.public.citizens
    FOR EACH ROW EXECUTE FUNCTION audit.audit_trigger_func();

CREATE TRIGGER trg_uk_profiles_audit
    AFTER INSERT OR UPDATE OR DELETE ON main_db.public.uk_profiles
    FOR EACH ROW EXECUTE FUNCTION audit.audit_trigger_func();

CREATE TRIGGER trg_appeals_audit
    AFTER INSERT OR UPDATE OR DELETE ON main_db.public.appeals
    FOR EACH ROW EXECUTE FUNCTION audit.audit_trigger_func();

CREATE TRIGGER trg_payments_audit
    AFTER INSERT OR UPDATE OR DELETE ON main_db.public.payments
    FOR EACH ROW EXECUTE FUNCTION audit.audit_trigger_func();

CREATE TRIGGER trg_data_processing_consents_audit
    AFTER INSERT OR UPDATE OR DELETE ON main_db.public.data_processing_consents
    FOR EACH ROW EXECUTE FUNCTION audit.audit_trigger_func();
```

### 3.4. Защита audit_log от модификации

```sql
-- src/infrastructure/database/migrations/023_audit_protection.sql

-- Блокируем UPDATE и DELETE на audit_log
CREATE OR REPLACE FUNCTION audit.prevent_modification() RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Audit log is immutable. Modifications are prohibited. (table: audit.audit_log, operation: %)', TG_OP;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_log_prevent_update
    BEFORE UPDATE ON audit.audit_log
    FOR EACH ROW EXECUTE FUNCTION audit.prevent_modification();

CREATE TRIGGER trg_audit_log_prevent_delete
    BEFORE DELETE ON audit.audit_log
    FOR EACH ROW EXECUTE FUNCTION audit.prevent_modification();

-- TRUNCATE также блокируем
CREATE OR REPLACE FUNCTION audit.prevent_truncate() RETURNS EVENT_TRIGGER AS $$
BEGIN
    IF TG_TAG = 'TRUNCATE' AND TG_OBJECT_SCHEMA = 'audit' THEN
        RAISE EXCEPTION 'TRUNCATE on audit schema is prohibited';
    END IF;
END;
$$ LANGUAGE plpgsql;
```

### 3.5. Проверка целостности audit log

```sql
-- src/infrastructure/database/migrations/024_audit_verification.sql

-- Функция верификации hash chain
CREATE OR REPLACE FUNCTION audit.verify_chain(
    p_from_id BIGINT DEFAULT NULL,
    p_to_id   BIGINT DEFAULT NULL
) RETURNS TABLE(
    check_id        BIGINT,
    is_valid        BOOLEAN,
    computed_hash   CHAR(64),
    stored_hash     CHAR(64),
    error_message   TEXT
) AS $$
DECLARE
    v_prev_hash CHAR(64) := NULL;
    v_computed  CHAR(64);
    v_row       RECORD;
BEGIN
    FOR v_row IN
        SELECT * FROM audit.audit_log
        WHERE (p_from_id IS NULL OR id >= p_from_id)
          AND (p_to_id IS NULL OR id <= p_to_id)
        ORDER BY id ASC
    LOOP
        v_computed := audit.compute_hash(
            v_prev_hash,
            v_row.operation,
            v_row.old_data,
            v_row.new_data,
            v_row.performed_by,
            v_row.performed_at
        );

        check_id := v_row.id;
        computed_hash := v_computed;
        stored_hash := v_row.hash;

        IF v_computed = v_row.hash THEN
            is_valid := TRUE;
            error_message := NULL;
        ELSE
            is_valid := FALSE;
            error_message := format(
                'Hash mismatch at id=%s: expected=%s, got=%s, prev_hash=%s',
                v_row.id, v_row.hash, v_computed, v_prev_hash
            );
        END IF;

        v_prev_hash := v_row.hash;
        RETURN NEXT;
    END LOOP;
END;
$$ LANGUAGE plpgsql STABLE;

-- Использование: SELECT * FROM audit.verify_chain();
```

### 3.6. NestJS Audit Service

```typescript
// src/audit/audit.service.ts
import { Injectable } from '@nestjs/common';
import { InjectDataSource } from '@nestjs/typeorm';
import { DataSource } from 'typeorm';
import { Request } from 'express';

@Injectable()
export class AuditService {
  constructor(
    @InjectDataSource('audit')
    private readonly auditDataSource: DataSource,
  ) {}

  async write(params: {
    tableName: string;
    recordId: string;
    operation: 'INSERT' | 'UPDATE' | 'DELETE';
    oldData?: Record<string, unknown>;
    newData?: Record<string, unknown>;
    performedBy: string;
    request?: Request;
  }): Promise<void> {
    // Для случаев, когда триггер не сработал (например, внешний сервис)
    await this.auditDataSource.query(
      `SELECT audit.write_audit_log($1, $2, $3, $4, $5, $6, $7, $8)`,
      [
        params.tableName,
        params.recordId,
        params.operation,
        params.oldData ? JSON.stringify(params.oldData) : null,
        params.newData ? JSON.stringify(params.newData) : null,
        params.performedBy,
        params.request?.ip ?? null,
        params.request?.headers['x-session-id'] ?? null,
      ],
    );
  }

  async verifyIntegrity(fromId?: number, toId?: number): Promise<VerificationResult[]> {
    return this.auditDataSource.query(
      `SELECT * FROM audit.verify_chain($1, $2)`,
      [fromId ?? null, toId ?? null],
    );
  }
}
```

---

## 4. Защита ПДн (ФЗ-152)

### 4.1. Шифрование ПДн (AES-256-GCM на уровне приложения)

```typescript
// src/encryption/encryption.service.ts
import { Injectable } from '@nestjs/common';
import {
  createCipheriv,
  createDecipheriv,
  randomBytes,
  createHash,
} from 'node:crypto';

@Injectable()
export class EncryptionService {
  private readonly ALGORITHM = 'aes-256-gcm';
  private readonly KEY_ENCODED: Buffer;

  constructor() {
    // Ключ из Vault (Hashicorp Vault / AWS Secrets Manager)
    const rawKey = process.env.PDN_ENCRYPTION_KEY!;
    this.KEY_ENCODED = Buffer.from(rawKey, 'hex');

    if (this.KEY_ENCODED.length !== 32) {
      throw new Error('PDN_ENCRYPTION_KEY must be 32 bytes (64 hex chars)');
    }
  }

  encrypt(plaintext: string): string {
    const iv = randomBytes(16);
    const cipher = createCipheriv(this.ALGORITHM, this.KEY_ENCODED, iv);

    let encrypted = cipher.update(plaintext, 'utf8', 'hex');
    encrypted += cipher.final('hex');

    const authTag = cipher.getAuthTag().toString('hex');

    // Формат: iv:authTag:ciphertext (все hex)
    return `${iv.toString('hex')}:${authTag}:${encrypted}`;
  }

  decrypt(encryptedString: string): string {
    const [ivHex, authTagHex, ciphertext] = encryptedString.split(':');

    const iv = Buffer.from(ivHex, 'hex');
    const authTag = Buffer.from(authTagHex, 'hex');

    const decipher = createDecipheriv(this.ALGORITHM, this.KEY_ENCODED, iv);
    decipher.setAuthTag(authTag);

    let decrypted = decipher.update(ciphertext, 'hex', 'utf8');
    decrypted += decipher.final('utf8');

    return decrypted;
  }

  hash(value: string): string {
    return createHash('sha256').update(value).digest('hex');
  }
}
```

### 4.2. Динамическое маскирование ПДн

```typescript
// src/encryption/data-masking.service.ts

export type MaskingLevel = 'full' | 'masked' | 'hash';

export interface MaskedPhone {
  original?: string;  // only for uk_admin
  masked: string;     // +7-***-**-**-00
}

export interface MaskedEmail {
  original?: string;
  masked: string;     // u***@example.com
}

export interface MaskedSnils {
  original?: string;
  masked: string;     // ***-***-*** 00
}

export class DataMaskingService {
  maskPhone(phone: string, level: MaskingLevel): MaskedPhone {
    if (level === 'full') {
      return { original: phone, masked: phone };
    }

    // +7-XXX-XX-XX-00
    const lastTwo = phone.slice(-2);
    return { masked: `+7-***-**-**-${lastTwo}` };
  }

  maskEmail(email: string, level: MaskingLevel): MaskedEmail {
    if (level === 'full') {
      return { original: email, masked: email };
    }

    const [local, domain] = email.split('@');
    return {
      masked: `${local[0]}***@${domain}`,
    };
  }

  maskSnils(snils: string, level: MaskingLevel): MaskedSnils {
    if (level === 'full') {
      return { original: snils, masked: snils };
    }

    // ***-***-*** 00
    const lastTwo = snils.slice(-2);
    return { masked: `***-***-*** ${lastTwo}` };
  }

  getMaskingLevel(role: string): MaskingLevel {
    switch (role) {
      case 'uk_admin_role':
        return 'full';
      case 'uk_operator_role':
        return 'masked';
      case 'minzhkh_admin_role':
        return 'masked';
      case 'auditor_role':
        return 'hash';
      default:
        return 'full'; // resident sees own data fully
    }
  }
}
```

### 4.3. Шифрование на уровне БД (pgcrypto)

```sql
-- src/infrastructure/database/migrations/030_pgd_encryption.sql

CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- PG Crypto ключ хранится в Vault, передаётся через GUC
-- SET app.pgd_encryption_key = '...';

-- Функция шифрования на стороне PG (резервный вариант)
CREATE OR REPLACE FUNCTION app.encrypt_pdn(p_plaintext TEXT) RETURNS BYTEA AS $$
BEGIN
    RETURN pgp_sym_encrypt(
        p_plaintext,
        current_setting('app.pgd_encryption_key'),
        'compress-algo=2, cipher-algo=aes256, s2k-mode=3'
    );
END;
$$ LANGUAGE plpgsql STABLE SECURITY DEFINER;

CREATE OR REPLACE FUNCTION app.decrypt_pdn(p_ciphertext BYTEA) RETURNS TEXT AS $$
BEGIN
    RETURN pgp_sym_decrypt(
        p_ciphertext,
        current_setting('app.pgd_encryption_key')
    );
END;
$$ LANGUAGE plpgsql STABLE SECURITY DEFINER;
```

### 4.4. Consent Management

```sql
-- src/infrastructure/database/migrations/031_consent_management.sql

CREATE TABLE IF NOT EXISTS data_processing_consents (
    id                  UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    citizen_id          UUID            NOT NULL REFERENCES citizens(id),
    consent_version     VARCHAR(16)     NOT NULL,   -- "2.1" — версия пользовательского соглашения
    ip_address          INET            NOT NULL,
    user_agent          TEXT,
    is_granted          BOOLEAN         NOT NULL DEFAULT TRUE,
    granted_at          TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    revoked_at          TIMESTAMPTZ,                -- NULL — активно
    expires_at          TIMESTAMPTZ     NOT NULL DEFAULT NOW() + INTERVAL '1 year',

    CONSTRAINT chk_revocations
        CHECK (NOT is_granted OR (is_granted AND revoked_at IS NULL))
);

-- Только последнее активное согласие имеет значение
CREATE UNIQUE INDEX idx_active_consent
    ON data_processing_consents(citizen_id)
    WHERE revoked_at IS NULL AND is_granted = TRUE;

CREATE INDEX idx_consent_citizen ON data_processing_consents(citizen_id, granted_at DESC);

-- Функция проверки активного согласия
CREATE OR REPLACE FUNCTION app.has_active_consent(p_citizen_id UUID) RETURNS BOOLEAN AS $$
BEGIN
    RETURN EXISTS (
        SELECT 1 FROM data_processing_consents
        WHERE citizen_id = p_citizen_id
          AND is_granted = TRUE
          AND revoked_at IS NULL
          AND expires_at > NOW()
    );
END;
$$ LANGUAGE plpgsql STABLE SECURITY DEFINER;
```

### 4.5. Обезличивание для аналитики

```sql
-- src/infrastructure/database/migrations/032_deidentification.sql

-- Функция обезличивания данных перед передачей в Analytics DB
CREATE OR REPLACE FUNCTION app.deidentify_citizen(p_citizen_id UUID)
RETURNS TABLE(
    analytics_id        UUID,
    age_group           TEXT,
    district_id         UUID,
    has_uk_relation     BOOLEAN,
    registration_year   INTEGER
) AS $$
BEGIN
    RETURN QUERY
    SELECT
        encode(sha256(c.id::TEXT::BYTEA), 'hex')::UUID AS analytics_id,
        CASE
            WHEN date_part('year', age(c.birth_date)) BETWEEN 0 AND 17 THEN '0-17'
            WHEN date_part('year', age(c.birth_date)) BETWEEN 18 AND 30 THEN '18-30'
            WHEN date_part('year', age(c.birth_date)) BETWEEN 31 AND 45 THEN '31-45'
            WHEN date_part('year', age(c.birth_date)) BETWEEN 46 AND 60 THEN '46-60'
            ELSE '60+'
        END AS age_group,
        c.district_id,
        EXISTS(SELECT 1 FROM citizen_tenant_link ctl WHERE ctl.citizen_id = c.id) AS has_uk_relation,
        date_part('year', c.created_at)::INTEGER AS registration_year
    FROM citizens c
    WHERE c.id = p_citizen_id;
END;
$$ LANGUAGE plpgsql STABLE SECURITY DEFINER;
```

### 4.6. Compliance с ФЗ-152

| Требование ФЗ-152 | Реализация |
|---|---|
| Ст. 18.1 — Назначение ответственного за ПДн | Отдельный сотрудник, доступ auditor_role |
| Ст. 19 — Технические меры защиты | Шифрование AES-256-GCM, RLS, audit log |
| Ст. 19.1 — Оценка вреда | Annual DPIA (Data Protection Impact Assessment) |
| Ст. 21 — Контроль и надзор | Audit log review, penetration testing |
| Ст. 22 — Уведомление РКН | Уведомление об обработке ПДн подано |
| Ст. 22.1 — Уничтожение ПДн | Physical deletion + audit trail |
| Приказ ФСТЭК №17 — ИСПДн | УЗ-1, СКЗИ класса КС1/КС2 |

---

## 5. 2FA для УК

### 5.1. TOTP Flow (RFC 6238)

```
User                    Frontend                  Backend                  Redis
 │                        │                         │                       │
 │ Enable 2FA             │                         │                       │
 ├───────────────────────►│                         │                       │
 │                        │ POST /api/auth/2fa/setup │                       │
 │                        ├────────────────────────►│                       │
 │                        │                         │ Generate secret       │
 │                        │                         │ Store temp_secret     │
 │                        │                         ├──────────────────────►│
 │                        │                         │ TTL: 300s             │
 │                        │  {secret, qr_code_url}  │                       │
 │                        │◄────────────────────────┤                       │
 │  QR Code + secret      │                         │                       │
 │◄───────────────────────│                         │                       │
 │                        │                         │                       │
 │ User scans QR          │                         │                       │
 │ Enters TOTP code: 123456│                        │                       │
 ├───────────────────────►│ POST /api/auth/2fa/verify│                       │
 │                        │ {code: "123456"}        │                       │
 │                        ├────────────────────────►│                       │
 │                        │                         │ Validate TOTP         │
 │                        │                         │ Get temp_secret       │
 │                        │                         ◄──────────────────────┤
 │                        │                         │                       │
 │                        │                         │ if valid:             │
 │                        │                         │   Store permanent     │
 │                        │                         │   Generate backup     │
 │                        │                         │   codes (8)           │
 │                        │                         │   Store in DB         │
 │                        │                         │   Delete temp_secret  │
 │                        │                         ├──────────────────────►│
 │                        │  {backup_codes: [...],  │                       │
 │                        │   enabled: true}        │                       │
 │                        │◄────────────────────────┤                       │
```

### 5.2. Backend Implementation

```typescript
// src/auth/two-factor/two-factor.service.ts
import { Injectable } from '@nestjs/common';
import { authenticator } from 'speakeasy';
import { toDataURL } from 'qrcode';
import { InjectRedis } from '@nestjs/bullmq';
import Redis from 'ioredis';

interface TwoFactorSetup {
  secret: string;
  qrCodeUrl: string;
}

interface BackupCodes {
  codes: string[];
  hashed: string[];
}

@Injectable()
export class TwoFactorService {
  private readonly ISSUER = 'УК Осетия';
  private readonly TOTP_TEMP_TTL = 300; // 5 min
  private readonly BACKUP_CODES_COUNT = 8;

  constructor(
    @InjectRedis() private readonly redis: Redis,
  ) {}

  async generateSetup(userId: string, email: string): Promise<TwoFactorSetup> {
    const secret = authenticator.generateSecret({
      length: 20,
      name: `${this.ISSUER}:${email}`,
      issuer: this.ISSUER,
    });

    // Store temp secret in Redis
    await this.redis.set(
      `2fa:temp:${userId}`,
      secret.base32,
      'EX',
      this.TOTP_TEMP_TTL,
    );

    const qrCodeUrl = await toDataURL(secret.otpauth_url!, {
      width: 300,
      margin: 2,
    });

    return {
      secret: secret.base32,
      qrCodeUrl,
    };
  }

  async verifyTemp(userId: string, token: string): Promise<boolean> {
    const secretBase32 = await this.redis.get(`2fa:temp:${userId}`);
    if (!secretBase32) return false;

    return authenticator.totp.verify({
      secret: secretBase32,
      encoding: 'base32',
      token,
      window: 1, // ±30s tolerance
    });
  }

  async enable(userId: string): Promise<BackupCodes> {
    const secretBase32 = await this.redis.get(`2fa:temp:${userId}`);
    if (!secretBase32) {
      throw new Error('2FA setup expired. Please restart the process.');
    }

    // Generate backup codes
    const codes = this.generateBackupCodes();

    // Store permanent 2FA settings
    await this.store2faSettings(userId, {
      secret: secretBase32,
      backupCodes: codes.hashed,
      enabledAt: new Date().toISOString(),
    });

    // Cleanup temp
    await this.redis.del(`2fa:temp:${userId}`);

    return codes;
  }

  async verifyLogin(userId: string, token: string): Promise<boolean> {
    const settings = await this.get2faSettings(userId);
    if (!settings) return false;

    // Try TOTP
    const isValidTotp = authenticator.totp.verify({
      secret: settings.secret,
      encoding: 'base32',
      token,
      window: 1,
    });

    if (isValidTotp) return true;

    // Try backup code
    return this.verifyBackupCode(userId, token, settings);
  }

  private generateBackupCodes(): BackupCodes {
    const codes: string[] = [];
    const hashed: string[] = [];

    for (let i = 0; i < this.BACKUP_CODES_COUNT; i++) {
      const code = crypto.randomBytes(4).toString('hex').toUpperCase();
      codes.push(code);
      hashed.push(createHash('sha256').update(code).digest('hex'));
    }

    return { codes, hashed };
  }

  private async verifyBackupCode(
    userId: string,
    code: string,
    settings: TwoFactorSettings,
  ): Promise<boolean> {
    const hashedInput = createHash('sha256').update(code).digest('hex');

    if (settings.backupCodes.includes(hashedInput)) {
      // Remove used backup code
      await this.removeBackupCode(userId, hashedInput);
      return true;
    }

    return false;
  }
}
```

### 5.3. Login Guard с 2FA

```typescript
// src/auth/guards/two-factor.guard.ts
import {
  Injectable,
  CanActivate,
  ExecutionContext,
  UnauthorizedException,
} from '@nestjs/common';
import { TwoFactorService } from '../two-factor/two-factor.service';

@Injectable()
export class TwoFactorGuard implements CanActivate {
  constructor(private readonly twoFactorService: TwoFactorService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const user = request.user;

    // 2FA only required for УК roles
    if (!user.isUkRole) return true;

    // Check if user has 2FA enabled
    const has2fa = await this.twoFactorService.isEnabled(user.userId);
    if (!has2fa) return true;

    // Check if 2FA token was provided
    const totpToken = request.headers['x-2fa-token'] as string;
    if (!totpToken) {
      throw new UnauthorizedException('2FA token required');
    }

    // Store for validation in auth controller
    request['2faToken'] = totpToken;
    return true;
  }
}
```

---

## 6. Session Management

### 6.1. Server-side Sessions в Redis

```typescript
// src/auth/session/session.service.ts
import { Injectable } from '@nestjs/common';
import { InjectRedis } from '@nestjs/bullmq';
import Redis from 'ioredis';
import { Request } from 'express';
import * as geoip from 'geoip-lite';

export interface SessionData {
  sessionId: string;
  userId: string;
  tenantId?: string;
  role: string;
  esiaSessionId?: string;
  createdAt: string;
  lastActivity: string;
  deviceInfo: DeviceFingerprint;
  ipAddress: string;
  geoLocation?: GeoLocation;
}

interface DeviceFingerprint {
  userAgent: string;
  acceptLanguage: string;
  screenResolution?: string;
  timezone?: string;
  platform?: string;
  vendor?: string;
}

interface GeoLocation {
  country: string;
  city: string;
  lat: number;
  lon: number;
}

@Injectable()
export class SessionService {
  private readonly ACCESS_TOKEN_TTL = 15 * 60; // 15 min
  private readonly REFRESH_TOKEN_TTL = 7 * 24 * 60 * 60; // 7 days
  private readonly SESSION_PREFIX = 'session:';
  private readonly REFRESH_PREFIX = 'refresh:';

  constructor(
    @InjectRedis() private readonly redis: Redis,
  ) {}

  async createSession(
    userId: string,
    role: string,
    tenantId: string | undefined,
    request: Request,
  ): Promise<{ accessToken: string; refreshToken: string; session: SessionData }> {
    const sessionId = crypto.randomUUID();
    const fingerprint = this.extractFingerprint(request);
    const ipAddress = request.ip!;
    const geo = geoip.lookup(ipAddress);

    const session: SessionData = {
      sessionId,
      userId,
      tenantId,
      role,
      createdAt: new Date().toISOString(),
      lastActivity: new Date().toISOString(),
      deviceInfo: fingerprint,
      ipAddress,
      geoLocation: geo
        ? { country: geo.country, city: geo.city, lat: geo.ll[0], lon: geo.ll[1] }
        : undefined,
    };

    // Store session in Redis
    await this.redis.set(
      `${this.SESSION_PREFIX}${sessionId}`,
      JSON.stringify(session),
      'EX',
      this.REFRESH_TOKEN_TTL,
    );

    // Generate tokens
    const accessToken = await this.generateAccessToken(session);
    const refreshToken = crypto.randomUUID();

    // Store refresh token
    await this.redis.set(
      `${this.REFRESH_PREFIX}${refreshToken}`,
      JSON.stringify({ sessionId, userId }),
      'EX',
      this.REFRESH_TOKEN_TTL,
    );

    return { accessToken, refreshToken, session };
  }

  async refreshSession(refreshToken: string): Promise<{
    accessToken: string;
    newRefreshToken: string;
    session: SessionData;
  }> {
    // Get refresh token data (auto-delete on read = rotation)
    const data = await this.redis.getdel(`${this.REFRESH_PREFIX}${refreshToken}`);
    if (!data) {
      throw new Error('Refresh token invalid or already used');
    }

    const { sessionId } = JSON.parse(data);

    // Get session
    const sessionData = await this.redis.get(`${this.SESSION_PREFIX}${sessionId}`);
    if (!sessionData) {
      throw new Error('Session expired');
    }

    const session: SessionData = JSON.parse(sessionData);
    session.lastActivity = new Date().toISOString();

    // Update session
    await this.redis.set(
      `${this.SESSION_PREFIX}${sessionId}`,
      JSON.stringify(session),
      'EX',
      this.REFRESH_TOKEN_TTL,
    );

    // Generate new tokens
    const accessToken = await this.generateAccessToken(session);
    const newRefreshToken = crypto.randomUUID();

    await this.redis.set(
      `${this.REFRESH_PREFIX}${newRefreshToken}`,
      JSON.stringify({ sessionId, userId: session.userId }),
      'EX',
      this.REFRESH_TOKEN_TTL,
    );

    return { accessToken, newRefreshToken, session };
  }

  async revokeSession(sessionId: string): Promise<void> {
    await this.redis.del(`${this.SESSION_PREFIX}${sessionId}`);
  }

  async revokeAllUserSessions(userId: string, exceptSessionId?: string): Promise<void> {
    const keys = await this.redis.keys(`${this.SESSION_PREFIX}*`);
    for (const key of keys) {
      const data = await this.redis.get(key);
      if (!data) continue;

      const session: SessionData = JSON.parse(data);
      if (session.userId === userId && session.sessionId !== exceptSessionId) {
        await this.redis.del(key);
      }
    }
  }

  async detectSuspiciousActivity(
    session: SessionData,
    request: Request,
  ): Promise<SuspiciousActivity | null> {
    const fingerprint = this.extractFingerprint(request);
    const ipAddress = request.ip!;
    const geo = geoip.lookup(ipAddress);

    // Check device change
    if (fingerprint.userAgent !== session.deviceInfo.userAgent) {
      return {
        type: 'device_change',
        severity: 'high',
        message: 'New device detected',
      };
    }

    // Check geo change (impossible travel)
    if (geo && session.geoLocation) {
      const distance = this.haversineDistance(
        session.geoLocation.lat, session.geoLocation.lon,
        geo.ll[0], geo.ll[1],
      );

      const timeDiff = (
        new Date().getTime() - new Date(session.lastActivity).getTime()
      ) / (1000 * 60 * 60); // hours

      // > 500 km in < 1 hour = impossible
      if (distance > 500 && timeDiff < 1) {
        return {
          type: 'impossible_travel',
          severity: 'critical',
          message: `Impossible travel: ${session.geoLocation.city} → ${geo.city} in ${timeDiff.toFixed(1)}h`,
        };
      }
    }

    return null;
  }

  private async generateAccessToken(session: SessionData): Promise<string> {
    const payload = {
      sub: session.userId,
      session_id: session.sessionId,
      role: session.role,
      tid: session.tenantId,
      iat: Math.floor(Date.now() / 1000),
      exp: Math.floor(Date.now() / 1000) + this.ACCESS_TOKEN_TTL,
    };

    return sign(payload, process.env.JWT_ACCESS_SECRET!, {
      algorithm: 'RS256',
    });
  }

  private extractFingerprint(request: Request): DeviceFingerprint {
    return {
      userAgent: request.headers['user-agent'] ?? '',
      acceptLanguage: request.headers['accept-language'] ?? '',
      screenResolution: request.headers['x-screen-resolution'] as string,
      timezone: request.headers['x-timezone'] as string,
      platform: request.headers['x-platform'] as string,
      vendor: request.headers['x-vendor'] as string,
    };
  }

  private haversineDistance(lat1: number, lon1: number, lat2: number, lon2: number): number {
    const R = 6371; // km
    const dLat = this.toRad(lat2 - lat1);
    const dLon = this.toRad(lon2 - lon1);
    const a = Math.sin(dLat / 2) ** 2 +
              Math.cos(this.toRad(lat1)) * Math.cos(this.toRad(lat2)) *
              Math.sin(dLon / 2) ** 2;
    return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  }

  private toRad(deg: number): number {
    return deg * (Math.PI / 180);
  }
}
```

### 6.2. Cookie Configuration

```typescript
// src/auth/session/cookie.config.ts
import { type CookieOptions } from 'express';

export const SESSION_COOKIE_CONFIG: CookieOptions = {
  name: 'uk_ossetia_sid',
  httpOnly: true,         // Not accessible via JS
  secure: true,           // HTTPS only
  sameSite: 'strict',     // CSRF protection
  path: '/',
  maxAge: 7 * 24 * 60 * 60 * 1000, // 7 days
  domain: process.env.COOKIE_DOMAIN, // .uk-ossetia.ru
};

export const REFRESH_COOKIE_CONFIG: CookieOptions = {
  name: 'uk_ossetia_refresh',
  httpOnly: true,
  secure: true,
  sameSite: 'strict',
  path: '/api/auth/refresh', // Only sent to refresh endpoint
  maxAge: 7 * 24 * 60 * 60 * 1000,
  domain: process.env.COOKIE_DOMAIN,
};
```

---

## 7. Rate Limiting

### 7.1. NestJS @nestjs/throttler Configuration

```typescript
// src/app.module.ts (relevant section)
import { ThrottlerModule, ThrottlerGuard } from '@nestjs/throttler';
import { ThrottlerStorageRedisService } from 'nestjs-throttler-storage-redis';

@Module({
  imports: [
    ThrottlerModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        throttlers: [
          {
            name: 'anonymous',
            ttl: 60000, // 1 min
            limit: 10,
          },
          {
            name: 'resident',
            ttl: 60000,
            limit: 100,
          },
          {
            name: 'uk',
            ttl: 60000,
            limit: 500,
          },
          {
            name: 'minzhkh',
            ttl: 60000,
            limit: 1000,
          },
        ],
        storage: new ThrottlerStorageRedisService(config.get('REDIS_URL')),
      }),
    }),
  ],
})
export class AppModule {}
```

### 7.2. Custom Rate Limiter by Role

```typescript
// src/auth/guards/rate-limit.guard.ts
import {
  Injectable,
  CanActivate,
  ExecutionContext,
  HttpException,
  HttpStatus,
} from '@nestjs/common';
import { ThrottlerGuard } from '@nestjs/throttler';
import { Reflector } from '@nestjs/core';

@Injectable()
export class RoleAwareThrottlerGuard extends ThrottlerGuard {
  protected async getTracker(req: Record<string, unknown>): Promise<string> {
    // Use combination of IP + role for rate limiting
    const user = req['user'] as { role?: string } | undefined;
    const ip = req['ip'] as string;
    const role = user?.role ?? 'anonymous';

    return `${role}:${ip}`;
  }

  protected getLimitAndTtl(
    context: ExecutionContext,
    options: { name?: string; ttl: number; limit: number },
  ): { ttl: number; limit: number } {
    const request = context.switchToHttp().getRequest();
    const user = request.user as { role?: string } | undefined;

    switch (user?.role) {
      case 'resident_role':
        return { ttl: 60000, limit: 100 };
      case 'uk_operator_role':
      case 'uk_admin_role':
        return { ttl: 60000, limit: 500 };
      case 'minzhkh_admin_role':
        return { ttl: 60000, limit: 1000 };
      default:
        return { ttl: 60000, limit: 10 }; // anonymous
    }
  }
}
```

### 7.3. Auth-Specific Rate Limits

```typescript
// src/auth/auth.controller.ts
import { Controller, Post, UseGuards } from '@nestjs/common';
import { Throttle } from '@nestjs/throttler';

@Controller('auth')
export class AuthController {
  @Post('login')
  @Throttle({ default: { ttl: 60000, limit: 5 } }) // 5 attempts/min
  async login() {
    // ...
  }

  @Post('login/2fa')
  @Throttle({ default: { ttl: 60000, limit: 10 } })
  async verify2fa() {
    // ...
  }

  @Post('password/reset')
  @Throttle({ default: { ttl: 60000, limit: 3 } }) // 3 attempts/min
  async requestPasswordReset() {
    // ...
  }

  @Post('register')
  @Throttle({ default: { ttl: 3600000, limit: 2 } }) // 2 registrations/hour
  async register() {
    // ...
  }
}
```

### 7.4. Redis Sliding Window Implementation

```typescript
// src/auth/rate-limit/sliding-window.service.ts
import { Injectable } from '@nestjs/common';
import { InjectRedis } from '@nestjs/bullmq';
import Redis from 'ioredis';

@Injectable()
export class SlidingWindowRateLimiter {
  private readonly WINDOW_SIZE = 60; // seconds
  private readonly PRECISION = 6; // 10-second buckets

  constructor(@InjectRedis() private readonly redis: Redis) {}

  async isAllowed(
    key: string,
    limit: number,
    windowSize: number = this.WINDOW_SIZE,
  ): Promise<boolean> {
    const now = Math.floor(Date.now() / 1000);
    const bucketKey = `rl:${key}`;
    const windowStart = now - windowSize;

    // Remove expired entries
    await this.redis.zremrangebyscore(bucketKey, '-inf', windowStart);

    // Count requests in current window
    const count = await this.redis.zcard(bucketKey);

    if (count >= limit) {
      return false;
    }

    // Add current request
    await this.redis.zadd(bucketKey, now, `${now}:${crypto.randomUUID()}`);
    await this.redis.expire(bucketKey, windowSize * 2);

    return true;
  }
}
```

---

## 8. WAF и защита инфраструктуры

### 8.1. Nginx + ModSecurity

```nginx
# /etc/nginx/conf.d/uk-ossetia.conf

upstream backend {
    least_conn;
    server 10.0.1.10:3000 max_fails=3 fail_timeout=30s;  # NestJS
    server 10.0.1.11:3000 max_fails=3 fail_timeout=30s;
}

upstream frontend {
    least_conn;
    server 10.0.2.10:3001 max_fails=3 fail_timeout=30s;  # Next.js
    server 10.0.2.11:3001 max_fails=3 fail_timeout=30s;
}

limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;
limit_req_zone $binary_remote_addr zone=api:10m rate=200r/s;
limit_conn_zone $binary_remote_addr zone=conn:10m;

server {
    listen 443 ssl http2;
    server_name api.uk-ossetia.ru;

    # TLS — VipNet or certified TLS
    ssl_certificate     /etc/ssl/certs/uk-ossetia.crt;
    ssl_certificate_key /etc/ssl/private/uk-ossetia.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers on;
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 10m;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    # ModSecurity
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsec/main.conf;

    # Rate limiting
    location /api/auth/ {
        limit_req zone=login burst=2 nodelay;
        limit_conn conn 5;

        # Additional auth-specific WAF rules
        modsecurity_rules '
            SecRule REQUEST_HEADERS:Content-Type "!@rx ^application/json" \
                "id:1001,phase:1,deny,status:400,msg:Auth endpoints require JSON"
            SecRule ARGS "@detectSQLi" \
                "id:1002,phase:2,deny,status:403,msg:SQL Injection blocked"
        ';

        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/ {
        limit_req zone=api burst=50;
        limit_conn conn 20;

        # Size limits
        client_max_body_size 10M;
        client_body_buffer_size 128k;

        # CORS
        if ($request_method = 'OPTIONS') {
            add_header Access-Control-Allow-Origin $http_origin;
            add_header Access-Control-Allow-Methods 'GET, POST, PUT, PATCH, DELETE';
            add_header Access-Control-Allow-Headers 'Content-Type, Authorization, X-2FA-Token, X-Session-Id';
            add_header Access-Control-Allow-Credentials 'true';
            add_header Access-Control-Max-Age 86400;
            return 204;
        }

        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
    }

    location / {
        # Frontend static files
        proxy_pass http://frontend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Block access to internal paths
    location ~ /\.(env|git|svn|htaccess) {
        deny all;
        return 404;
    }

    # Block common scanning patterns
    location ~* (wp-admin|phpmyadmin|mysql|adminer|\.php$) {
        deny all;
        return 403;
    }

    access_log /var/log/nginx/uk-ossetia-access.log combined buffer=512k flush=5s;
    error_log  /var/log/nginx/uk-ossetia-error.log warn;
}
```

### 8.2. ModSecurity Core Rule Set

```nginx
# /etc/nginx/modsec/main.conf
Include /etc/nginx/modsec/owasp-crs/crs-setup.conf.example
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-901-INITIALIZATION.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-905-COMMON-EXCEPTIONS.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-910-IP-REPUTATION.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-911-METHOD-ENFORCEMENT.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-912-DOS-PROTECTION.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-913-SCANNER-DETECTION.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-920-PROTOCOL-ENFORCEMENT.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-921-PROTOCOL-ATTACK.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-930-APPLICATION-ATTACK-LFI.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-931-APPLICATION-ATTACK-RFI.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-932-APPLICATION-ATTACK-RCE.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-933-APPLICATION-ATTACK-PHP.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-934-APPLICATION-ATTACK-NODEJS.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-941-APPLICATION-ATTACK-XSS.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-942-APPLICATION-ATTACK-SQLI.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-943-APPLICATION-ATTACK-SESSION-FIXATION.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-944-APPLICATION-ATTACK-JAVA.conf
Include /etc/nginx/modsec/owasp-crs/rules/REQUEST-949-BLOCKING-EVALUATION.conf
Include /etc/nginx/modsec/owasp-crs/rules/RESPONSE-950-DATA-LEAKAGES.conf
Include /etc/nginx/modsec/owasp-crs/rules/RESPONSE-951-DATA-LEAKAGES-SQL.conf
Include /etc/nginx/modsec/owasp-crs/rules/RESPONSE-952-DATA-LEAKAGES-JAVA.conf
Include /etc/nginx/modsec/owasp-crs/rules/RESPONSE-953-DATA-LEAKAGES-PHP.conf
Include /etc/nginx/modsec/owasp-crs/rules/RESPONSE-954-DATA-LEAKAGES-IIS.conf
Include /etc/nginx/modsec/owasp-crs/rules/RESPONSE-959-BLOCKING-EVALUATION.conf
Include /etc/nginx/modsec/owasp-crs/rules/RESPONSE-980-CORRELATION.conf

# Custom rules for GIS
SecRule REQUEST_COOKIES|REQUEST_COOKIES_NAMES|ARGS|ARGS_NAMES "@detectSQLi" \
    "id:2000,phase:2,deny,status:403,msg:'SQL Injection Attempt Blocked'"

SecRule REQUEST_HEADERS:User-Agent "@pmFromFile /etc/nginx/modsec/blocked-user-agents.txt" \
    "id:2001,phase:1,deny,status:403,msg:'Blocked User-Agent'"

# Prevent data leakage
SecResponseBodyMimeType application/json text/html text/plain
SecResponseBodyLimit 1048576
```

### 8.3. CSP (Content Security Policy)

```typescript
// src/common/middleware/security-headers.middleware.ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class SecurityHeadersMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction): void {
    // CSP
    res.setHeader(
      'Content-Security-Policy',
      [
        "default-src 'self'",
        "script-src 'self' 'nonce-{cspNonce}' https://esia.gosuslugi.ru",
        "style-src 'self' 'unsafe-inline'",
        "img-src 'self' data: https://esia.gosuslugi.ru",
        "font-src 'self' data:",
        "connect-src 'self' https://api.uk-ossetia.ru https://esia.gosuslugi.ru",
        "frame-src 'none'",
        "object-src 'none'",
        "base-uri 'self'",
        "form-action 'self'",
        "frame-ancestors 'none'",
        "block-all-mixed-content",
        "upgrade-insecure-requests",
      ].join('; '),
    );

    // Other headers
    res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains; preload');
    res.setHeader('X-Content-Type-Options', 'nosniff');
    res.setHeader('X-Frame-Options', 'DENY');
    res.setHeader('X-XSS-Protection', '1; mode=block');
    res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
    res.setHeader('Permissions-Policy', 'camera=(), microphone=(), geolocation=(self)');
    res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
    res.setHeader('Cross-Origin-Opener-Policy', 'same-origin');
    res.setHeader('Cross-Origin-Resource-Policy', 'same-origin');

    next();
  }
}
```

### 8.4. CSRF Protection

```typescript
// src/auth/guards/csrf.guard.ts
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { InjectRedis } from '@nestjs/bullmq';
import Redis from 'ioredis';
import { createHash, timingSafeEqual } from 'node:crypto';

@Injectable()
export class CsrfGuard implements CanActivate {
  constructor(@InjectRedis() private readonly redis: Redis) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const response = context.switchToHttp().getResponse();

    if (request.method === 'GET' || request.method === 'HEAD' || request.method === 'OPTIONS') {
      // Generate CSRF token for GET requests
      const csrfToken = crypto.randomUUID();
      const hashedToken = createHash('sha256').update(csrfToken).digest('hex');

      await this.redis.set(
        `csrf:${request.session.id}`,
        hashedToken,
        'EX',
        3600,
      );

      response.setHeader('X-CSRF-Token', csrfToken);
      return true;
    }

    // Validate CSRF token for mutations
    const headerToken = request.headers['x-csrf-token'] as string;
    if (!headerToken) return false;

    const storedHash = await this.redis.get(`csrf:${request.session.id}`);
    if (!storedHash) return false;

    const hashedInput = createHash('sha256').update(headerToken).digest('hex');
    return timingSafeEqual(Buffer.from(hashedInput), Buffer.from(storedHash));
  }
}
```

---

## 9. Управление ключами

### 9.1. Hashicorp Vault Configuration

```hcl
# vault/policies/uk-ossetia.hcl

path "transit/encrypt/pdn-key" {
  capabilities = ["create", "update"]
}

path "transit/decrypt/pdn-key" {
  capabilities = ["create", "update"]
}

path "secret/data/pdn-key" {
  capabilities = ["read"]
}

path "secret/data/jwt-*" {
  capabilities = ["read"]
}

path "secret/data/db-*" {
  capabilities = ["read"]
}

path "secret/data/esia-*" {
  capabilities = ["read"]
}

path "identity/*" {
  capabilities = ["read", "list"]
}
```

### 9.2. NestJS Vault Integration

```typescript
// src/secrets/secrets.service.ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import * as vault from 'node-vault';

export interface Secrets {
  pdnEncryptionKey: string;
  jwtAccessSecret: string;
  jwtRefreshSecret: string;
  esiaClientId: string;
  esiaClientSecret: string;
  esiaPrivateKey: string;
  dbMainPassword: string;
  dbAuditPassword: string;
  redisPassword: string;
  minioAccessKey: string;
  minioSecretKey: string;
}

@Injectable()
export class SecretsService implements OnModuleInit {
  private client: vault.client;
  private secrets!: Secrets;
  private lastRotation!: Date;

  constructor() {
    this.client = vault({
      apiVersion: 'v1',
      endpoint: process.env.VAULT_ADDR ?? 'https://vault.uk-ossetia.ru:8200',
      token: process.env.VAULT_TOKEN,
    });
  }

  async onModuleInit(): Promise<void> {
    await this.loadSecrets();
    this.scheduleRotationCheck();
  }

  private async loadSecrets(): Promise<void> {
    const [
      pdnKey,
      jwtAccess,
      jwtRefresh,
      esia,
      dbMain,
      dbAudit,
      redis,
      minio,
    ] = await Promise.all([
      this.client.read('secret/data/pdn-key'),
      this.client.read('secret/data/jwt-access'),
      this.client.read('secret/data/jwt-refresh'),
      this.client.read('secret/data/esia'),
      this.client.read('secret/data/db-main'),
      this.client.read('secret/data/db-audit'),
      this.client.read('secret/data/redis'),
      this.client.read('secret/data/minio'),
    ]);

    this.secrets = {
      pdnEncryptionKey: pdnKey.data.data.key,
      jwtAccessSecret: jwtAccess.data.data.secret,
      jwtRefreshSecret: jwtRefresh.data.data.secret,
      esiaClientId: esia.data.data.client_id,
      esiaClientSecret: esia.data.data.client_secret,
      esiaPrivateKey: esia.data.data.private_key,
      dbMainPassword: dbMain.data.data.password,
      dbAuditPassword: dbAudit.data.data.password,
      redisPassword: redis.data.data.password,
      minioAccessKey: minio.data.data.access_key,
      minioSecretKey: minio.data.data.secret_key,
    };

    this.lastRotation = new Date();
  }

  async rotatePdnKey(): Promise<void> {
    // Generate new key
    const newKey = crypto.randomBytes(32).toString('hex');

    // 1. Write new key version
    await this.client.write('secret/data/pdn-key', {
      data: { key: newKey },
      options: { version: Date.now() },
    });

    // 2. Re-encrypt all PII with new key (background job)
    // This is handled by a separate worker

    // 3. Audit log
    await this.auditKeyRotation('pdn-key');
  }

  private getPdnEncryptionKey(): string {
    return this.secrets.pdnEncryptionKey;
  }

  private async scheduleRotationCheck(): Promise<void> {
    setInterval(async () => {
      const daysSinceRotation = Math.floor(
        (Date.now() - this.lastRotation.getTime()) / (1000 * 60 * 60 * 24),
      );

      if (daysSinceRotation >= 90) {
        await this.rotatePdnKey();
      }
    }, 86_400_000); // Check daily
  }

  private async auditKeyRotation(keyName: string): Promise<void> {
    await this.client.write('audit/secret/rotate', {
      key_name: keyName,
      rotated_at: new Date().toISOString(),
      rotated_by: 'system',
    });
  }

  getSecret<K extends keyof Secrets>(key: K): Secrets[K] {
    return this.secrets[key];
  }
}
```

### 9.3. Key Rotation Policy

```
┌─────────────────────────────────────────────────────┐
│                KEY ROTATION SCHEDULE                  │
├─────────────────────┬──────────┬──────────────────────┤
│ Key                 │ Interval │ Rotation Trigger      │
├─────────────────────┼──────────┼──────────────────────┤
│ PDN Encryption Key  │   90     │ Scheduled + Incident  │
│ JWT Access Secret   │   30     │ On any compromise     │
│ JWT Refresh Secret  │   30     │ On any compromise     │
│ ESIA Client Secret  │  365     │ Manual only           │
│ ESIA Private Key    │  365     │ Certificate expiry    │
│ DB Passwords        │   90     │ Staff change          │
│ Redis Password      │   90     │ Staff change          │
│ MinIO Keys          │   90     │ Staff change          │
├─────────────────────┴──────────┴──────────────────────┤
│ All rotations are logged to audit.audit_log            │
└───────────────────────────────────────────────────────┘
```

---

## 10. Security Headers

### 10.1. Полный перечень

| Header | Значение | Описание |
|--------|----------|----------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` | Принудительный HTTPS для всех поддоменов |
| `Content-Security-Policy` | См. [раздел 8.3](#83-csp-content-security-policy) | Защита от XSS, data injection |
| `X-Content-Type-Options` | `nosniff` | Запрет MIME-sniffing |
| `X-Frame-Options` | `DENY` | Защита от clickjacking |
| `X-XSS-Protection` | `1; mode=block` | Legacy XSS filter (legacy browsers) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Контроль Referer header |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=(self)` | Ограничение доступа к API браузера |
| `Cross-Origin-Embedder-Policy` | `require-corp` | Spectre/Meltdown mitigation |
| `Cross-Origin-Opener-Policy` | `same-origin` | Изоляция cross-origin окон |
| `Cross-Origin-Resource-Policy` | `same-origin` | Ограничение загрузки ресурсов |
| `Cache-Control` | `no-store, no-cache, must-revalidate` | Запрет кеширования sensitive данных |
| `Pragma` | `no-cache` | Legacy no-cache |
| `Set-Cookie` | `HttpOnly; Secure; SameSite=Strict; Path=/` | Secure cookies |

### 10.2. Next.js Headers Configuration

```typescript
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=31536000; includeSubDomains; preload',
          },
          {
            key: 'Content-Security-Policy',
            value: [
              "default-src 'self'",
              "script-src 'self' 'nonce-{cspNonce}' https://esia.gosuslugi.ru",
              "style-src 'self' 'unsafe-inline'",
              "img-src 'self' data: https://esia.gosuslugi.ru",
              "font-src 'self' data:",
              "connect-src 'self' https://api.uk-ossetia.ru https://esia.gosuslugi.ru",
              "frame-src 'none'",
              "object-src 'none'",
              "base-uri 'self'",
              "form-action 'self'",
              "frame-ancestors 'none'",
              "block-all-mixed-content",
              "upgrade-insecure-requests",
            ].join('; '),
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'X-Frame-Options',
            value: 'DENY',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
          {
            key: 'Permissions-Policy',
            value: 'camera=(), microphone=(), geolocation=(self)',
          },
        ],
      },
      {
        source: '/api/(.*)',
        headers: [
          {
            key: 'Cache-Control',
            value: 'no-store, no-cache, must-revalidate',
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

---

## Приложение A: Полные SQL-скрипты

### A.1. Полная схема Main DB

<details>
<summary>Развернуть полный SQL</summary>

```sql
-- src/infrastructure/database/migrations/000_full_schema.sql

-- =============================================
-- 1. EXTENSIONS
-- =============================================
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "pg_stat_statements";

-- =============================================
-- 2. ROLES — см. функциональный подход в секции 2.1
-- =============================================
-- Роли не создаются как PostgreSQL ROLE — используется session context.
-- Значения app.current_role(): 'resident', 'uk_operator', 'uk_admin', 'minzhkh_admin', 'auditor'

-- =============================================
-- 3. APP SCHEMA (session context)
-- =============================================
CREATE SCHEMA IF NOT EXISTS app;

CREATE OR REPLACE FUNCTION app.set_session_context(
  p_tenant_id UUID,
  p_user_id UUID,
  p_role TEXT
) RETURNS VOID AS $$
BEGIN
  PERFORM set_config('app.current_tenant_id', COALESCE(p_tenant_id::TEXT, ''), FALSE);
  PERFORM set_config('app.current_user_id', p_user_id::TEXT, FALSE);
  PERFORM set_config('app.current_role', p_role, FALSE);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- =============================================
-- 4. TABLES
-- =============================================
CREATE TABLE IF NOT EXISTS citizens (
    id                      UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    snils_hash              VARCHAR(64)     NOT NULL UNIQUE,
    snils_encrypted         TEXT            NOT NULL,
    email_encrypted         TEXT,
    phone_encrypted         TEXT,
    full_name               TEXT            NOT NULL,
    birth_date              DATE,
    district_id             UUID,
    esia_oid                VARCHAR(64)     UNIQUE,
    esia_last_auth          TIMESTAMPTZ,
    is_verified             BOOLEAN         NOT NULL DEFAULT FALSE,
    created_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS uk_profiles (
    id              UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255)    NOT NULL,
    inn             VARCHAR(12)     NOT NULL UNIQUE,
    ogrn            VARCHAR(15)     NOT NULL UNIQUE,
    address         TEXT            NOT NULL,
    phone           VARCHAR(20),
    email           VARCHAR(255),
    website         VARCHAR(255),
    is_active       BOOLEAN         NOT NULL DEFAULT TRUE,
    rating          DECIMAL(3, 2)   DEFAULT 0.00,
    created_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS uk_staff (
    id              UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID            NOT NULL REFERENCES uk_profiles(id),
    citizen_id      UUID            NOT NULL REFERENCES citizens(id),
    role            VARCHAR(20)     NOT NULL CHECK (role IN ('operator', 'admin')),
    is_active       BOOLEAN         NOT NULL DEFAULT TRUE,
    two_factor_enabled      BOOLEAN NOT NULL DEFAULT FALSE,
    two_factor_secret       TEXT,
    backup_codes            TEXT[],
    created_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    UNIQUE(tenant_id, citizen_id)
);

CREATE TABLE IF NOT EXISTS citizen_tenant_link (
    id              UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    citizen_id      UUID            NOT NULL REFERENCES citizens(id),
    tenant_id       UUID            NOT NULL REFERENCES uk_profiles(id),
    apartment_id    VARCHAR(50),
    is_active       BOOLEAN         NOT NULL DEFAULT TRUE,
    verified_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    UNIQUE(citizen_id, tenant_id)
);

CREATE TABLE IF NOT EXISTS applications (
    id              UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    citizen_id      UUID            NOT NULL REFERENCES citizens(id),
    tenant_id       UUID            NOT NULL REFERENCES uk_profiles(id),
    category        VARCHAR(100)    NOT NULL,
    description     TEXT            NOT NULL,
    status          VARCHAR(30)     NOT NULL DEFAULT 'new'
                    CHECK (status IN ('new', 'in_progress', 'completed', 'cancelled', 'rejected')),
    priority        VARCHAR(10)     NOT NULL DEFAULT 'normal'
                    CHECK (priority IN ('low', 'normal', 'high', 'emergency')),
    assigned_to     UUID            REFERENCES citizens(id),
    photos          TEXT[],
    created_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    completed_at    TIMESTAMPTZ
);

-- =============================================
-- 5. RLS POLICIES (функциональный подход)
-- =============================================
ALTER TABLE citizens ENABLE ROW LEVEL SECURITY;
ALTER TABLE uk_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE uk_staff ENABLE ROW LEVEL SECURITY;
ALTER TABLE citizen_tenant_link ENABLE ROW LEVEL SECURITY;
ALTER TABLE applications ENABLE ROW LEVEL SECURITY;

-- Citizens
CREATE POLICY citizens_self ON citizens FOR ALL
USING (app.current_role() = 'resident' AND id = app.current_user_id());

CREATE POLICY citizens_uk_select ON citizens FOR SELECT
USING (app.is_tenant_staff() AND EXISTS (
    SELECT 1 FROM citizen_tenant_link ctl
    WHERE ctl.citizen_id = citizens.id
      AND ctl.tenant_id = app.current_tenant_id()
      AND ctl.is_active = TRUE
));

CREATE POLICY citizens_uk_admin ON citizens FOR ALL
USING (app.is_tenant_admin() AND EXISTS (
    SELECT 1 FROM citizen_tenant_link ctl
    WHERE ctl.citizen_id = citizens.id
      AND ctl.tenant_id = app.current_tenant_id()
      AND ctl.is_active = TRUE
));

CREATE POLICY citizens_minzhkh ON citizens FOR ALL
USING (app.is_minzhkh_admin());

CREATE POLICY citizens_auditor ON citizens FOR SELECT
USING (app.is_auditor());

-- UK Profiles
CREATE POLICY uk_self ON uk_profiles FOR SELECT
USING (app.is_tenant_staff() AND id = app.current_tenant_id());

CREATE POLICY uk_admin ON uk_profiles FOR ALL
USING (app.is_tenant_admin() AND id = app.current_tenant_id());

CREATE POLICY uk_minzhkh ON uk_profiles FOR ALL
USING (app.is_minzhkh_admin());

CREATE POLICY uk_auditor ON uk_profiles FOR SELECT
USING (app.is_auditor());

-- Applications
CREATE POLICY app_resident ON applications FOR ALL
USING (app.current_role() = 'resident' AND citizen_id = app.current_user_id());

CREATE POLICY app_uk ON applications FOR ALL
USING (app.is_tenant_staff() AND tenant_id = app.current_tenant_id());

CREATE POLICY app_minzhkh ON applications FOR ALL
USING (app.is_minzhkh_admin());

CREATE POLICY app_auditor ON applications FOR SELECT
USING (app.is_auditor());

-- =============================================
-- 6. AUDIT TRIGGERS (cross-database via dblink)
-- =============================================
-- Note: For cross-DB audit, use dblink or foreign data wrapper
-- CREATE EXTENSION IF NOT EXISTS dblink;
```
</details>

### A.2. Audit DB Schema

<details>
<summary>Развернуть полный SQL</summary>

```sql
-- audit_db schema
-- Run against the audit_db database

CREATE SCHEMA IF NOT EXISTS audit;

CREATE TABLE IF NOT EXISTS audit.audit_log (
    id              BIGSERIAL       PRIMARY KEY,
    table_name      VARCHAR(128)    NOT NULL,
    record_id       UUID            NOT NULL,
    operation       CHAR(6)         NOT NULL CHECK (operation IN ('INSERT', 'UPDATE', 'DELETE')),
    old_data        JSONB,
    new_data        JSONB,
    performed_by    UUID            NOT NULL,
    performed_at    TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    client_ip       INET,
    session_id      VARCHAR(64),
    hash            CHAR(64)        NOT NULL,
    prev_hash       CHAR(64)
);

CREATE INDEX idx_audit_table_record ON audit.audit_log(table_name, record_id);
CREATE INDEX idx_audit_performed_at ON audit.audit_log(performed_at DESC);
CREATE INDEX idx_audit_operation ON audit.audit_log(operation);

-- Immutable protection
CREATE OR REPLACE FUNCTION audit.prevent_modification() RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Audit log is immutable (table: audit.audit_log, op: %)', TG_OP;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_immutable_update
    BEFORE UPDATE ON audit.audit_log
    FOR EACH ROW EXECUTE FUNCTION audit.prevent_modification();

CREATE TRIGGER trg_audit_immutable_delete
    BEFORE DELETE ON audit.audit_log
    FOR EACH ROW EXECUTE FUNCTION audit.prevent_modification();

-- Hash chain
CREATE OR REPLACE FUNCTION audit.compute_hash(
    p_prev_hash     CHAR(64),
    p_operation     CHAR(6),
    p_old_data      JSONB,
    p_new_data      JSONB,
    p_performed_by  UUID,
    p_performed_at  TIMESTAMPTZ
) RETURNS CHAR(64) AS $$
BEGIN
    RETURN encode(
        sha256(
            COALESCE(p_prev_hash, '') || '||' ||
            p_operation || '||' ||
            COALESCE(p_old_data::TEXT, '') || '||' ||
            COALESCE(p_new_data::TEXT, '') || '||' ||
            p_performed_by::TEXT || '||' ||
            p_performed_at::TEXT
        ),
        'hex'
    );
END;
$$ LANGUAGE plpgsql IMMUTABLE;

-- Verification function
CREATE OR REPLACE FUNCTION audit.verify_chain(
    p_from_id BIGINT DEFAULT NULL,
    p_to_id   BIGINT DEFAULT NULL
) RETURNS TABLE(
    id          BIGINT,
    is_valid    BOOLEAN,
    stored_hash CHAR(64),
    computed    CHAR(64)
) AS $$
DECLARE
    v_prev CHAR(64) := NULL;
    v_comp CHAR(64);
    r      RECORD;
BEGIN
    FOR r IN
        SELECT * FROM audit.audit_log
        WHERE (p_from_id IS NULL OR id >= p_from_id)
          AND (p_to_id IS NULL OR id <= p_to_id)
        ORDER BY id ASC
    LOOP
        v_comp := audit.compute_hash(v_prev, r.operation, r.old_data, r.new_data, r.performed_by, r.performed_at);
        id := r.id;
        stored_hash := r.hash;
        computed := v_comp;
        is_valid := (v_comp = r.hash);
        v_prev := r.hash;
        RETURN NEXT;
    END LOOP;
END;
$$ LANGUAGE plpgsql STABLE;
```
</details>

---

## Приложение Б: Compliance Matrix

### Б.1. ФЗ-152 «О персональных данных»

| Статья | Требование | Реализация | Статус |
|--------|-----------|------------|--------|
| 6.1 | Согласие на обработку ПДн | `data_processing_consents` таблица | ✅ |
| 7 | Конфиденциальность ПДн | AES-256-GCM + RLS | ✅ |
| 18.1 | Назначение ответственного | auditor_role, отдельный приказ | ✅ |
| 19 | Технические меры защиты | Весь документ | ✅ |
| 19.1 | Оценка вреда | Annual DPIA | 🔄 |
| 21 | Контроль обработки | Audit log, review | ✅ |
| 22 | Уведомление РКН | Подано при регистрации ГИС | ✅ |
| 22.1 | Уничтожение ПДн | Physical + audit | ✅ |

### Б.2. Приказ ФСТЭК №17 (ГИС)

| Требование | Уровень | Реализация |
|-----------|---------|------------|
| Идентификация и аутентификация | УЗ-1 | ESIA + 2FA |
| Управление доступом | УЗ-1 | RLS, RBAC (5 ролей) |
| Ограничение программной среды | УЗ-1 | Docker, minimal base image |
| Защита машинных носителей | УЗ-1 | Encrypted disks (LUKS) |
| Аудит безопасности | УЗ-1 | Immutable audit log |
| Антивирусная защита | УЗ-1 | ClamAV +定期 scanning |
| Контроль целостности | УЗ-1 | Hash chain, file integrity |
| Защита среды виртуализации | УЗ-1 | Kubernetes Pod Security |
| Защита каналов передачи | УЗ-1 | TLS 1.2/1.3, VipNet |
| Обнаружение вторжений | УЗ-1 | ModSecurity, WAF |

### Б.3. Методика оценки угроз ФСТЭК

| Угроза | Источник | Вероятность | Ущерб | Меры |
|--------|----------|------------|-------|------|
| Утечка ПДн | Внешний нарушитель | Высокая | Критический | Шифрование, RLS, audit |
| Несанкционированный доступ | Внутренний нарушитель | Средняя | Высокий | RLS, 2FA, RBAC |
| SQL-инъекция | Внешний | Средняя | Критический | ORM, WAF, ModSecurity |
| XSS-атака | Внешний | Средняя | Средний | CSP, sanitize |
| DoS/DDoS | Внешний | Высокая | Средний | Rate limiting, WAF |
| Компрометация сессии | Внешний | Средняя | Высокий | httpOnly, SameSite |
| Отказ в доступе | Внутренний | Низкая | Высокий | HA, backup |

---

## Инцидент-реагирование (Incident Response)

### IR-1: Обнаружение
- ModSecurity alerts → SIEM (Wazuh/ELK)
- Anomalous rate limit triggers → alert
- Audit chain validation failure → CRITICAL alert

### IR-2: Эскалация
```
Уровень 1 (оператор):  ModSecurity блок, rate limit, 4xx/5xx spikes
  → Ответ: 15 мин, аналитик дежурный

Уровень 2 (инженер):   SQL injection attempt, XSS, auth brute force
  → Ответ: 10 мин, senior engineer

Уровень 3 (архитектор): Audit chain breach, key compromise, PDn leak
  → Ответ: немедленно, CISO + Security Architect
```

### IR-3: Восстановление
1. Изоляция compromised сессий (`session.revokeAll()`)
2. Ротация ключей (`secrets.rotatePdnKey()`)
3. Проверка audit chain (`audit.verifyChain()`)
4. Формирование акта
5. Уведомление РКН (в течение 24ч при утечке ПДн)

---

> **Версия:** 1.0.0
> **Дата:** 2026-05-17
> **Ответственный:** Security Architect
> **Согласовано:** CISO, Технический директор
