# USER JOURNEY MAP — Портал «УК Осетия»

> Государственная информационная система РСО-Алания  
> Версия документа: 1.0  
> Audience: Product, Dev, QA, Интеграторы

---

## Содержание

1. [User Journey: Житель](#1-user-journey-житель)
2. [User Journey: Оператор/Администратор УК](#2-user-journey-операторадминистратор-ук)
3. [User Journey: Администратор МинЖКХ](#3-user-journey-администратор-минжкх)
4. [Матрица состояний заявки](#4-матрица-состояний-заявки)
5. [API-спецификация (сводная)](#5-api-спецификация-сводная)
6. [Sequence-диаграммы](#6-sequence-диаграммы)

---

## 1. User Journey: Житель

### 1.1 Подача заявки/жалобы

#### Шаги пользователя

| # | Экран | Действие | Комментарий |
|---|-------|----------|-------------|
| 1 | Главная страница | Нажимает кнопку «Подать заявку» | Если не авторизован — редирект на ЕСИА |
| 2 | ЕСИА | Проходит аутентификацию (логин/пароль + подтверждение СМС) | OIDC Authorization Code + PKCE |
| 3 | Redirect `/esia/callback` | Система создаёт/обновляет профиль гражданина | Маппинг ESIA → citizens |
| 4 | Форма заявки | Выбирает категорию: аварийная / плановая / жалоба | `type: emergency|planned|complaint` |
| 5 | Форма заявки | Заполняет описание, выбирает адрес из лицевых счетов | `GET /api/v1/personal-accounts` |
| 6 | Форма заявки | Прикрепляет файлы (фото, документы) | Upload в MinIO, presigned, virus scan async |
| 7 | Предпросмотр | Проверяет введённые данные | |
| 8 | Подтверждение | Нажимает «Отправить» | |
| 9 | Успех | Видит сообщение: заявка №A-20260517-0001 создана | Статус `draft` → `received` |

#### API-вызовы

```
POST   /api/v1/applications                          — создание заявки
POST   /api/v1/files/upload                           — загрузка файла (presigned URL)
DELETE /api/v1/files/upload/:id                       — отмена загрузки файла
GET    /api/v1/citizens/me/personal-accounts          — список лицевых счетов
GET    /api/v1/citizens/me/tenants                    — список УК (связанных через ЛС)
```

#### Изменения в БД

```sql
-- 1. INSERT в applications (status = 'draft')
INSERT INTO applications (id, application_number, citizen_id, tenant_id, building_id,
                          premise_id, personal_account_id, type, priority, description, status, created_at)
VALUES (gen_random_uuid(), 'A-20260517-0001', $citizenId, $tenantId, $buildingId,
        $premiseId, $accountId, 'complaint', 'high', 'Течёт крыша...', 'draft', NOW());

-- 2. UPDATE applications SET status = 'received' (автоматически)
UPDATE applications SET status = 'received', updated_at = NOW() WHERE id = $appId;

-- 3. INSERT в application_statuses (draft → received)
INSERT INTO application_statuses (id, application_id, status, changed_by, changed_by_role, changed_at)
VALUES (gen_random_uuid(), $appId, 'received', $citizenId, 'resident', NOW());

-- 4. INSERT в application_statuses (начальное состояние draft)
INSERT INTO application_statuses (id, application_id, status, changed_by, changed_by_role, changed_at)
VALUES (gen_random_uuid(), $appId, 'draft', $citizenId, 'resident', NOW());

-- 5. INSERT в file_attachments (для каждого файла)
INSERT INTO file_attachments (id, application_id, citizen_id, original_name, mime_type,
                              file_size, s3_key, hash)
VALUES (gen_random_uuid(), $appId, $citizenId, 'photo.jpg', 'image/jpeg',
        2048576, 'tenants/{id}/applications/{appId}/file-uuid.jpg', 'sha256hex...');

-- 6. Событие: публикация ApplicationCreated → BullMQ
--    → NotificationModule.SendEmail (подтверждение жителю)
--    → NotificationModule.SendTelegram (операторам УК)
```

#### UI State Machine

```
[Главная] → (не авторизован) → [ЕСИА] → [Форма]
[Главная] → (авторизован) → [Форма]
[Форма] → [Предпросмотр] → [Успех / Ошибка]
```

---

### 1.2 Отслеживание статуса заявки

#### Шаги пользователя

| # | Экран | Действие |
|---|-------|----------|
| 1 | ЛК → «Мои заявки» | Видит список заявок с фильтрами по статусу |
| 2 | Список | Меняет фильтр / ищет по номеру |
| 3 | Карточка заявки | Видит текущий статус, историю статусов, ответы УК |
| 4 | Карточка заявки | Добавляет комментарий |
| 5 | Карточка заявки | Прикрепляет доп. файлы |
| 6 | Карточка заявки | Подтверждает закрытие (`closed`) или переоткрывает (`reopened`) |

#### API-вызовы

```
GET    /api/v1/applications?citizen_id=me&status=in_progress&page=1&limit=20
GET    /api/v1/applications/:id
GET    /api/v1/applications/:id/statuses              — история статусов
GET    /api/v1/applications/:id/comments              — комментарии
POST   /api/v1/applications/:id/comments              — добавить комментарий
POST   /api/v1/applications/:id/files                 — прикрепить файл
PATCH  /api/v1/applications/:id/status                — изменить статус (close/reopen)
```

#### Изменения в БД

```sql
-- Комментарий
INSERT INTO application_comments (id, application_id, author_id, author_role, content, created_at)
VALUES (gen_random_uuid(), $appId, $citizenId, 'resident', 'Спасибо, всё работает', NOW());

-- Подтверждение закрытия
UPDATE applications SET status = 'closed', updated_at = NOW() WHERE id = $appId;
INSERT INTO application_statuses (id, application_id, status, changed_by, changed_by_role, changed_at)
VALUES (gen_random_uuid(), $appId, 'closed', $citizenId, 'resident', NOW());

-- Переоткрытие
UPDATE applications SET status = 'reopened', updated_at = NOW() WHERE id = $appId;
INSERT INTO application_statuses (id, application_id, status, changed_by, changed_by_role, changed_at)
VALUES (gen_random_uuid(), $appId, 'reopened', $citizenId, 'resident', NOW());
```

---

### 1.3 Личный кабинет

| Раздел | Источник данных | Редактирование |
|--------|----------------|----------------|
| ФИО, контакты | ЕСИА (read-only) | Через ЕСИА |
| Телефон, email | ЕСИА | Через ЕСИА |
| Лицевые счета | `personal_accounts WHERE citizen_id = me` | Нет (из ГИС ЖКХ) |
| Мои УК | `citizen_tenant_links → uk_tenants` | Нет (автоматически по ЛС) |
| Согласия ПДн | `data_processing_consents` | Вкл/Выкл чекбоксы |
| История действий | `audit.audit_log WHERE performed_by = me` | Read-only |

#### API-вызовы

```
GET    /api/v1/citizens/me
GET    /api/v1/citizens/me/personal-accounts
GET    /api/v1/citizens/me/tenants
GET    /api/v1/citizens/me/consents
PATCH  /api/v1/citizens/me/consents/:type
GET    /api/v1/citizens/me/activity-log?page=1&limit=50
```

---

### 1.4 Просмотр рейтинга УК

#### Шаги пользователя

| # | Экран | Действие |
|---|-------|----------|
| 1 | Публичная страница «Рейтинг УК» | Видит список всех УК с рейтингами |
| 2 | Список | Сортирует по рейтингу / городу / району |
| 3 | Карточка УК | Видит статистику: ср. время ответа, % решённых, оценки |
| 4 | Карточка УК | Смотрит контакты, лицензию, отзывы |
| 5 | Карточка УК | Оставляет свою оценку (если есть завершённая заявка) |

#### API-вызовы

```
GET    /api/v1/ratings/public?city=vladikavkaz&sort=rating_desc&page=1
GET    /api/v1/ratings/public/:tenantId
GET    /api/v1/tenants/:id/public
POST   /api/v1/ratings                         — оставить оценку (1–5)
```

**Кеширование:** `GET /api/v1/ratings/public` — кеш 15 минут (Redis, `rating:public:list`).

#### Изменения в БД

```sql
INSERT INTO rating_scores (id, tenant_id, citizen_id, response_speed_score,
                           quality_score, communication_score, overall_score, comment, created_at)
VALUES (gen_random_uuid(), $tenantId, $citizenId, 4, 5, 4, 5, 'Быстро и качественно', NOW());

-- Инвалидация кеша рейтинга (ч/з событие)
-- → RatingCacheService.invalidateUkRating(tenantId)
```

---

## 2. User Journey: Оператор/Администратор УК

### 2.1 Вход в систему

#### Шаги пользователя

| # | Экран | Действие | Комментарий |
|---|-------|----------|-------------|
| 1 | `/login` | Вводит email + пароль | Учётная запись УК (не ЕСИА) |
| 2 | Проверка 2FA | Если 2FA включена → ввод TOTP-кода | При первом входе — предложение настроить |
| 3 | Дашборд УК | Видит сводку: новые / в работе / просроченные | |

#### API-вызовы

```
POST   /api/v1/auth/login                       — { email, password }
POST   /api/v1/auth/verify-2fa                  — { sessionId, totpCode }
POST   /api/v1/auth/2fa/setup                   — генерация TOTP secret + QR
POST   /api/v1/auth/2fa/verify                  — подтверждение настройки 2FA
POST   /api/v1/auth/logout
```

#### Изменения в БД

```sql
-- Audit: вход в систему
INSERT INTO audit.audit_log (...) VALUES ('uk_staff', $staffId, 'LOGIN', ...);
UPDATE uk_staff SET last_login_at = NOW() WHERE id = $staffId;
```

---

### 2.2 Приём и обработка заявок

#### Шаги оператора

| # | Экран | Действие | Статус |
|---|-------|----------|--------|
| 1 | Дашборд → «Новые заявки» | Смотрит список. Аварийные — сверху. | `received` |
| 2 | Карточка заявки | Изучает описание, файлы (ПДн жителя скрыты) | `received` |
| 3 | Действие: «Взять в работу» | Назначает себя ответственным | `received` → `in_progress` |
| 4 | Действие: «Запросить документы» | Пишет комментарий | `in_progress` → `waiting_documents` |
| 5 | Действие: «Отклонить» | Указывает причину (обязательно) | `received` → `rejected` |
| 6 | После выполнения работ | Нажимает «Заявка выполнена» | `in_progress` → `resolved` |

#### Детальная карточка заявки

```
┌──────────────────────────────────────────────────┐
│ Заявка № A-20260517-0001                          │
│ Статус: ● В работе          Приоритет: ⚠ Авария  │
│━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│ Житель: Иванов *** *** (скрыто)                   │
│ Адрес:  г. Владикавказ, ул. Пушкина, д. 10, кв. 5│
│ Описание: Течёт крыша, затопило 3-й этаж          │
│ Файлы:  [photo1.jpg] [photo2.jpg] [акт.pdf]       │
│━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│ История статусов:                                  │
│   17.05 10:00 — Создана (житель)                   │
│   17.05 10:05 — В работе (Петров А.А.)             │
│━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│ Комментарии:                                       │
│   Петров А.А.: Выехали на место, нужен доступ     │
│   Иванов: Ключи у соседки, позвоню                 │
│━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│ [Взять в работу] [Запросить документы] [Отклонить] │
│ [Выполнено]                                        │
└──────────────────────────────────────────────────┘
```

#### API-вызовы

```
GET    /api/v1/applications?tenant_id=current&status=received&priority=emergency
GET    /api/v1/applications/:id
PATCH  /api/v1/applications/:id/status          — { status: 'in_progress', comment?: string }
POST   /api/v1/applications/:id/assign          — { assignedTo: staffId }
POST   /api/v1/applications/:id/comments        — { content, isInternal?: boolean }
POST   /api/v1/applications/:id/files           — multipart upload
POST   /api/v1/applications/batch/status        — массовое изменение статуса
GET    /api/v1/applications/:id/act-pdf         — скачать PDF акта выполненных работ
```

#### Изменения в БД

```sql
-- Взять в работу
UPDATE applications SET status = 'in_progress', assigned_to = $staffId, updated_at = NOW()
WHERE id = $appId AND tenant_id = $tenantId;

INSERT INTO application_statuses (application_id, status, changed_by, changed_by_role, comment, changed_at)
VALUES ($appId, 'in_progress', $staffId, 'uk_operator', 'Принято в работу', NOW());

-- Запросить документы
UPDATE applications SET status = 'waiting_documents', updated_at = NOW()
WHERE id = $appId;

INSERT INTO application_statuses (application_id, status, changed_by, changed_by_role, comment, changed_at)
VALUES ($appId, 'waiting_documents', $staffId, 'uk_operator', 'Просим предоставить фото дефекта', NOW());

-- Отклонить
UPDATE applications SET status = 'rejected', updated_at = NOW()
WHERE id = $appId;

INSERT INTO application_statuses (application_id, status, changed_by, changed_by_role, comment, changed_at)
VALUES ($appId, 'rejected', $staffId, 'uk_operator', 'Не относится к компетенции УК', NOW());

-- Выполнено
UPDATE applications SET status = 'resolved', resolved_at = NOW(), updated_at = NOW()
WHERE id = $appId;

INSERT INTO application_statuses (application_id, status, changed_by, changed_by_role, changed_at)
VALUES ($appId, 'resolved', $staffId, 'uk_operator', NOW());
```

---

### 2.3 Работа с заявками (операционные сценарии)

#### Комментирование

```sql
-- Внутренний комментарий (виден только сотрудникам УК)
INSERT INTO application_comments (application_id, author_id, author_role, content, is_internal, created_at)
VALUES ($appId, $staffId, 'uk_operator', 'Подозреваем скрытый дефект', true, NOW());
```

#### Переадресация

```sql
UPDATE applications SET assigned_to = $newStaffId, updated_at = NOW()
WHERE id = $appId;
-- Событие: уведомление новому оператору
```

#### Массовые операции

```sql
-- PATCH /api/v1/applications/batch/status
-- Body: { ids: [...], status: 'in_progress', comment: 'Массовое назначение' }
UPDATE applications SET status = 'in_progress', assigned_to = $staffId, updated_at = NOW()
WHERE id = ANY($ids::uuid[]) AND tenant_id = $tenantId;

-- INSERT в application_statuses для каждого id
```

#### Печать акта PDF

```
GET /api/v1/applications/:id/act-pdf
→ Генерация PDF (PDFKit/Puppeteer) с:
  - Номер заявки, дата
  - Адрес, описание работ
  - ФИО жителя (маскированное)
  - Перечень выполненных работ
  - Подпись оператора УК (УКЭП)
  - QR-код со ссылкой на подтверждение жителем
```

---

### 2.4 Отчётность УК

#### Дашборд

```
┌─────────────────────────────────────────────────────┐
│  За сегодня: 12   За неделю: 45   За месяц: 189     │
│  Среднее время реакции: 1.2ч    Среднее решение: 3.5д│
│  Просроченных: 8   Открыто: 23   Закрыто: 145       │
│━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━│
│  График: заявки по дням  [████░░░░░░░░]              │
│  График: по статусам    [█▓▒░]                        │
│  Топ-3 причин: 1. Отопление  2. Вода  3. Кровля     │
│ [Экспорт в Excel] [Экспорт в PDF]                    │
└─────────────────────────────────────────────────────┘
```

#### API-вызовы

```
GET    /api/v1/analytics/uk/dashboard?period=month    — сводка
GET    /api/v1/analytics/uk/timeline?from=&to=        — заявки по дням
GET    /api/v1/analytics/uk/by-status                 — распределение по статусам
GET    /api/v1/analytics/uk/response-time             — среднее время реакции/решения
GET    /api/v1/analytics/uk/export?format=xlsx        — экспорт в Excel
```

#### Изменения в БД (analytics DB)

```sql
-- Материализованные представления (обновление cron каждый час)
REFRESH MATERIALIZED VIEW CONCURRENTLY analytics.uk_dashboard_mv;
REFRESH MATERIALIZED VIEW CONCURRENTLY analytics.uk_timeline_mv;
```

---

## 3. User Journey: Администратор МинЖКХ

### 3.1 Вход с УКЭП

#### Шаги пользователя

| # | Экран | Действие | Комментарий |
|---|-------|----------|-------------|
| 1 | `/login` | Система проверяет наличие УКЭП-токена | JaCarta / Rutoken |
| 2 | Выбор сертификата | Выбирает сертификат из списка установленных | Через CryptoPro CSP |
| 3 | Подпись challenge | Браузер подписывает случайную строку УКЭП | `window.crypto.subtle.sign` |
| 4 | Верификация | Сервер проверяет подпись через КриптоПро CSP | `POST /api/v1/auth/ca-login` |
| 5 | Дашборд МинЖКХ | Сводка по всем УК республики | |

#### API-вызовы

```
POST   /api/v1/auth/ca-login                  — { certificate, signedChallenge, challenge }
                                                → проверка подписи, создание сессии
POST   /api/v1/auth/ca-challenge              — получение challenge для подписи
POST   /api/v1/auth/logout
```

#### Проверка подписи (backend)

```typescript
async function verifyCaSignature(certPem: string, challenge: string, signature: string) {
  const cert = new crypto.X509Certificate(certPem);
  // 1. Проверить срок действия сертификата
  // 2. Проверить, что сертификат выпущен доверенным УЦ
  // 3. Проверить, что сертификат принадлежит сотруднику МинЖКХ (по email/ИНН)
  // 4. Верифицировать подпись challenge
  return crypto.verify(
    'SHA256',
    Buffer.from(challenge),
    cert.publicKey,
    Buffer.from(signature, 'hex'),
  );
}
```

---

### 3.2 Контроль УК

#### Шаги администратора

| # | Экран | Действие |
|---|-------|----------|
| 1 | Реестр УК | Видит таблицу всех УК (название, ИНН, рейтинг, статус) |
| 2 | Фильтры | Фильтрует по статусу лицензии / городу / рейтингу |
| 3 | Карточка УК | Смотрит реквизиты, лицензию, контакты |
| 4 | Статистика | Графики: заявки по дням/статусам, среднее время решения |
| 5 | Рейтинг | Динамика рейтинга, компоненты (скорость, качество, просрочки) |
| 6 | Сотрудники УК | Список, роли, статус 2FA |
| 7 | Действия | Приостановить / Заблокировать / Отозвать лицензию |

#### API-вызовы

```
GET    /api/v1/admin/tenants?status=active&page=1&limit=50
GET    /api/v1/admin/tenants/:id
GET    /api/v1/admin/tenants/:id/staff
GET    /api/v1/admin/tenants/:id/statistics?period=month
GET    /api/v1/admin/tenants/:id/rating-history
PATCH  /api/v1/admin/tenants/:id/status              — { status: 'suspended' | 'blocked' | 'active' }
PATCH  /api/v1/admin/tenants/:id/license             — { licenseStatus: 'revoked' }
```

#### Изменения в БД

```sql
-- Блокировка УК
UPDATE uk_tenants SET status = 'blocked', is_active = false, updated_at = NOW()
WHERE id = $tenantId;

INSERT INTO audit.audit_log (...) VALUES ('uk_tenants', $tenantId, 'UPDATE',
  '{"status": "active"}', '{"status": "blocked", "reason": "..."}', $adminId, NOW());

-- Событие: уведомление директора УК + жителей (через BullMQ)
-- → NotificationModule.UkBlocked
-- → NotificationModule.BroadcastToCitizens(tenantId, 'Ваша УК заблокирована')
```

---

### 3.3 Аналитика и рейтинги

#### Формула расчёта рейтинга

```
ИТОГОВЫЙ РЕЙТИНГ (0.00 – 5.00) =

  R1 × 0.30  (Среднее время ответа)
+ R2 × 0.25  (% решённых заявок)
+ R3 × 0.25  (Средняя оценка жителей)
+ R4 × 0.20  (Штраф за просрочки)

где:
  R1 = преобразование времени ответа в шкалу 0–5
       (< 1ч = 5.0, < 4ч = 4.0, < 24ч = 3.0, < 72ч = 2.0, >= 72ч = 0.0)
  R2 = resolved_percent / 20 (напр. 85% → 4.25)
  R3 = AVG(overall_score) из rating_scores
  R4 = MAX(0, 5.0 - (overdue_count / total_count) × 5.0)
```

#### API-вызовы

```
GET    /api/v1/admin/analytics/dashboard
GET    /api/v1/admin/analytics/top10?period=month
GET    /api/v1/admin/analytics/antitop10?period=month
GET    /api/v1/admin/analytics/export?format=pdf&period=quarter
GET    /api/v1/admin/analytics/geo?city=&district=
```

#### Гео-аналитика

```
GET /api/v1/admin/analytics/geo
→ Response: GeoJSON FeatureCollection
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [44.68, 43.03] },
      "properties": {
        "city": "Владикавказ",
        "total_applications": 1250,
        "resolved_percent": 78.5,
        "top_reason": "Отопление"
      }
    }
  ]
}
```

---

### 3.4 Модерация и контроль

#### Эскалированные жалобы

```sql
-- Выборка заявок, не решённых в нормативный срок
-- (аварийные — 24ч, плановые — 7 дней, жалобы — 14 дней)
SELECT a.*, u.name AS uk_name,
       EXTRACT(EPOCH FROM (NOW() - a.created_at))/3600 AS hours_passed
FROM applications a
JOIN uk_tenants u ON u.id = a.tenant_id
WHERE a.status IN ('received', 'in_progress', 'waiting_documents')
  AND CASE
    WHEN a.priority = 'emergency' AND a.created_at < NOW() - INTERVAL '24 hours' THEN true
    WHEN a.type = 'planned' AND a.created_at < NOW() - INTERVAL '7 days' THEN true
    WHEN a.type = 'complaint' AND a.created_at < NOW() - INTERVAL '14 days' THEN true
    ELSE false
  END;
```

#### Принудительное перераспределение

```
POST /api/v1/admin/applications/:id/force-reassign
Body: { newTenantId: uuid, reason: string }
→ Система перепривязывает заявку к другой УК
→ Уведомление: старой УК (изъятие) + новой УК (назначение)
```

#### Блокировка УК (workflow)

```
Админ → PATCH /admin/tenants/:id/status { status: 'blocked', reason: 'Нарушение лицензии' }
  → uk_tenants.status = 'blocked'
  → is_active = false
  → Все активные заявки — freeze (нельзя менять статус)
  → Уведомление директора УК (email + SMS)
  → Уведомление жителей (push/email: "Ваша УК заблокирована")
  → Запись в аудит с причиной
  → Событие для ГИС ЖКХ (интеграция)
```

---

## 4. Матрица состояний заявки

### Диаграмма переходов (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> draft: Создание
    draft --> received: Автоматически (система)
    draft --> deleted: Житель (до перехода в received)

    received --> in_progress: Оператор взял в работу
    received --> rejected: Оператор отклонил

    in_progress --> waiting_documents: Оператор запросил документы
    waiting_documents --> in_progress: Документы предоставлены

    in_progress --> resolved: Оператор выполнил работы

    resolved --> closed: Житель подтвердил
    resolved --> reopened: Житель не согласен

    reopened --> in_progress: Оператор повторно в работу

    rejected --> [*]: Конечный
    closed --> [*]: Конечный
    deleted --> [*]: Конечный
```

### Таблица-справочник

| Статус | Описание | Кто меняет | Допустимые переходы | Триггер |
|--------|----------|------------|---------------------|---------|
| `draft` | Черновик (создан, но не отправлен) | Житель | `received`, `deleted` | POST /applications |
| `received` | Принята, ожидает назначения | Система (авто) | `in_progress`, `rejected` | Автоматически после draft |
| `in_progress` | В работе, назначен оператор | Оператор УК | `waiting_documents`, `resolved` | PATCH /:id/status |
| `waiting_documents` | Запрошены доп. документы | Оператор УК | `in_progress` | PATCH /:id/status |
| `resolved` | Выполнена, ожидает подтверждения | Оператор УК | `closed`, `reopened` | PATCH /:id/status |
| `rejected` | Отклонена (с причиной) | Оператор УК | _(конечный)_ | PATCH /:id/status |
| `closed` | Закрыта (житель подтвердил) | Житель | _(конечный)_ | PATCH /:id/status |
| `reopened` | Переоткрыта жителем | Житель | `in_progress` | PATCH /:id/status |
| `deleted` | Удалена жителем (только из draft) | Житель | _(конечный)_ | DELETE /:id |

### SLA по типам заявок

| Тип заявки | Макс. время реакции | Макс. время решения |
|------------|--------------------|--------------------|
| Аварийная (`emergency`) | 30 минут | 24 часа |
| Высокий приоритет (`high`) | 2 часа | 3 дня |
| Плановая (`planned`) | 8 часов | 7 дней |
| Жалоба (`complaint`) | 24 часа | 14 дней |

### Бизнес-правила (валидации переходов)

```typescript
const STATUS_TRANSITIONS: Record<string, string[]> = {
  'draft':             ['received', 'deleted'],
  'received':          ['in_progress', 'rejected'],
  'in_progress':       ['waiting_documents', 'resolved'],
  'waiting_documents': ['in_progress'],
  'resolved':          ['closed', 'reopened'],
  'rejected':          [],           // конечный
  'closed':            [],           // конечный
  'reopened':          ['in_progress'],
  'deleted':           [],           // конечный
};

function validateTransition(app: Application, newStatus: string): boolean {
  if (!STATUS_TRANSITIONS[app.status]?.includes(newStatus)) {
    throw new BadRequestException(
      `Недопустимый переход: ${app.status} → ${newStatus}`
    );
  }
  return true;
}
```

---

## 5. API-спецификация (сводная)

### 5.1 Аутентификация и сессии

| Метод | Путь | Роль | Описание |
|-------|------|------|----------|
| GET | `/api/v1/auth/esia/login` | Житель | Редирект на ЕСИА (OIDC) |
| GET | `/api/v1/auth/esia/callback` | Житель | Callback от ЕСИА |
| POST | `/api/v1/auth/login` | УК / МинЖКХ | Вход по email + пароль |
| POST | `/api/v1/auth/verify-2fa` | УК | Подтверждение TOTP |
| POST | `/api/v1/auth/ca-challenge` | МинЖКХ | Получить challenge для УКЭП |
| POST | `/api/v1/auth/ca-login` | МинЖКХ | Вход с УКЭП (проверка подписи) |
| POST | `/api/v1/auth/2fa/setup` | УК | Настройка TOTP (QR) |
| POST | `/api/v1/auth/2fa/verify` | УК | Подтверждение настройки |
| POST | `/api/v1/auth/logout` | Все | Завершение сессии |
| POST | `/api/v1/auth/refresh` | Все | Обновление access token |

### 5.2 Житель (citizen)

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/api/v1/citizens/me` | Профиль текущего жителя |
| GET | `/api/v1/citizens/me/personal-accounts` | Лицевые счета |
| GET | `/api/v1/citizens/me/tenants` | Связанные УК |
| GET | `/api/v1/citizens/me/consents` | Согласия на обработку ПДн |
| PATCH | `/api/v1/citizens/me/consents/:type` | Изменить согласие |
| GET | `/api/v1/citizens/me/activity-log` | История действий |

### 5.3 Заявки (applications)

| Метод | Путь | Роль | Описание |
|-------|------|------|----------|
| POST | `/api/v1/applications` | Житель | Создать заявку |
| GET | `/api/v1/applications` | Житель / УК | Список заявок (с фильтрами) |
| GET | `/api/v1/applications/:id` | Житель / УК | Детали заявки |
| PATCH | `/api/v1/applications/:id/status` | Житель / УК | Изменить статус |
| POST | `/api/v1/applications/:id/assign` | УК | Назначить ответственного |
| POST | `/api/v1/applications/:id/comments` | Житель / УК | Добавить комментарий |
| GET | `/api/v1/applications/:id/comments` | Житель / УК | Список комментариев |
| GET | `/api/v1/applications/:id/statuses` | Житель / УК | История статусов |
| POST | `/api/v1/applications/:id/files` | Житель / УК | Прикрепить файл |
| GET | `/api/v1/applications/:id/act-pdf` | УК | Скачать PDF акта |
| POST | `/api/v1/applications/batch/status` | УК | Массовое изменение статуса |

### 5.4 Файлы (files)

| Метод | Путь | Роль | Описание |
|-------|------|------|----------|
| POST | `/api/v1/files/upload` | Все | Загрузить файл (presigned) |
| GET | `/api/v1/files/:id/download` | Все | Скачать файл (presigned URL) |
| DELETE | `/api/v1/files/:id` | Все | Удалить файл |

### 5.5 Рейтинги (ratings)

| Метод | Путь | Роль | Описание |
|-------|------|------|----------|
| GET | `/api/v1/ratings/public` | Все | Публичный рейтинг УК (кеш 15м) |
| GET | `/api/v1/ratings/public/:tenantId` | Все | Детальная карточка УК |
| POST | `/api/v1/ratings` | Житель | Оставить оценку |

### 5.6 Аналитика (analytics)

| Метод | Путь | Роль | Описание |
|-------|------|------|----------|
| GET | `/api/v1/analytics/uk/dashboard` | УК | Сводка по заявкам |
| GET | `/api/v1/analytics/uk/timeline` | УК | Заявки по дням |
| GET | `/api/v1/analytics/uk/by-status` | УК | Распределение по статусам |
| GET | `/api/v1/analytics/uk/response-time` | УК | Среднее время реакции |
| GET | `/api/v1/analytics/uk/export` | УК | Экспорт в Excel/PDF |

### 5.7 Администрирование (admin)

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/api/v1/admin/tenants` | Реестр УК |
| GET | `/api/v1/admin/tenants/:id` | Детали УК |
| PATCH | `/api/v1/admin/tenants/:id/status` | Изменить статус УК |
| PATCH | `/api/v1/admin/tenants/:id/license` | Изменить статус лицензии |
| GET | `/api/v1/admin/tenants/:id/staff` | Сотрудники УК |
| GET | `/api/v1/admin/tenants/:id/statistics` | Статистика по УК |
| GET | `/api/v1/admin/tenants/:id/rating-history` | История рейтинга |
| GET | `/api/v1/admin/analytics/dashboard` | Сводка по всем УК |
| GET | `/api/v1/admin/analytics/top10` | Топ-10 УК |
| GET | `/api/v1/admin/analytics/antitop10` | Анти-топ-10 |
| GET | `/api/v1/admin/analytics/geo` | Гео-аналитика |
| GET | `/api/v1/admin/analytics/export` | Экспорт отчёта |
| POST | `/api/v1/admin/applications/:id/force-reassign` | Принудительное перераспределение |

### 5.8 Управляющие компании (tenants)

| Метод | Путь | Роль | Описание |
|-------|------|------|----------|
| GET | `/api/v1/tenants/:id/public` | Все | Публичная карточка УК |

---

## 6. Sequence-диаграммы

### 6.1 Подача заявки жителем

```mermaid
sequenceDiagram
    actor Житель
    participant Next as Next.js (Frontend)
    participant Nest as NestJS (Backend)
    participant DB as PostgreSQL (Main)
    participant MinIO as MinIO (S3)
    participant Redis as Redis Cluster
    participant Bull as BullMQ (Queue)
    participant ESIA as ЕСИА (Госуслуги)

    Note over Житель,ESIA: Шаг 1-3: Аутентификация (если не авторизован)
    Житель->>Next: Нажимает «Подать заявку»
    Next->>Nest: GET /auth/esia/login
    Nest->>ESIA: Редирект на авторизацию (PKCE)
    ESIA-->>Житель: Форма входа
    Житель->>ESIA: Ввод логина/пароля
    ESIA-->>Nest: Callback (code)
    Nest->>ESIA: POST /oauth/token (code + verifier)
    ESIA-->>Nest: access_token, id_token
    Nest->>ESIA: GET /rs/prns (UserInfo)
    ESIA-->>Nest: СНИЛС, email, ФИО
    Nest->>DB: UPSERT citizens (esia_oid)
    Nest-->>Next: Set session cookie (httpOnly)
    Next-->>Житель: Перенаправление на главную

    Note over Житель,ESIA: Шаг 4-9: Заполнение и отправка заявки
    Житель->>Next: Заполняет форму
    Next->>Nest: GET /citizens/me/personal-accounts
    Nest->>DB: SELECT * FROM personal_accounts WHERE citizen_id = $me
    DB-->>Nest: [{ account_number, address, ... }]
    Nest-->>Next: [{ id, address, ... }]
    Next-->>Житель: Выбор адреса из списка ЛС

    Житель->>Next: Прикрепляет фото
    Next->>Nest: POST /files/upload (multipart)
    Nest->>MinIO: putObject (temp bucket)
    MinIO-->>Nest: object_key
    Nest->>DB: INSERT file_attachments (status='pending')
    Nest->>Bull: add('virus-scan', { attachmentId })
    Nest-->>Next: { fileId, presignedUrl }

    Житель->>Next: Нажимает «Отправить»
    Next->>Nest: POST /applications (JSON + fileIds)
    Nest->>DB: BEGIN
    Nest->>DB: INSERT applications (status='draft')
    Nest->>DB: UPDATE applications SET status='received'
    Nest->>DB: INSERT application_statuses (draft → received)
    Nest->>DB: UPDATE file_attachments SET application_id = $id
    Nest->>Redis: SET app:{id} (read model, TTL 1h)
    Nest->>DB: COMMIT
    Nest->>Bull: add('notifications', { type: 'app_created', appId })

    Note over Bull: Асинхронно: email жителю + push операторам УК

    DB-->>Nest: application_id, number
    Nest-->>Next: { id, number: 'A-20260517-0001', status: 'received' }
    Next-->>Житель: Успех! Заявка №A-20260517-0001

    Note over Bull: Фоном через очередь
    Bull->>Bull: Job 'virus-scan': проверка файлов через ClamAV
    Bull->>DB: UPDATE file_attachments SET virus_scan_status = 'clean'
    Bull->>Bull: Job 'notifications': email жителю
    Bull->>Bull: Job 'notifications': Telegram/Push операторам УК
    Bull->>Bull: Job 'integrations': отправка в ГИС ЖКХ (если требуется)
```

### 6.2 Обработка заявки оператором УК

```mermaid
sequenceDiagram
    actor Оператор
    participant Next as Next.js
    participant Nest as NestJS
    participant DB as PostgreSQL (Main)
    participant Audit as PostgreSQL (Audit)
    participant Redis as Redis Cluster
    participant Bull as BullMQ
    participant Житель

    Note over Оператор,Житель: Вход (упрощённо)
    Оператор->>Next: Ввод email + пароль
    Next->>Nest: POST /auth/login
    Nest->>DB: Проверка uk_staff (email, password_hash)
    DB-->>Nest: staff record
    Nest->>Nest: Проверка 2FA (TOTP) — если включена
    Nest->>Redis: SET session:{id} (TTL 7d)
    Nest-->>Next: session cookie
    Next-->>Оператор: Дашборд УК

    Note over Оператор,Житель: Обработка заявки
    Оператор->>Next: Открывает «Новые заявки»
    Next->>Nest: GET /applications?tenant_id=current&status=received&priority=emergency
    Nest->>DB: SELECT ... WHERE tenant_id = $tid AND status = 'received' ORDER BY priority DESC, created_at
    DB-->>Nest: [{ id, type, priority, description, ... }]
    Nest-->>Next: Список (ПДн скрыты: маскирование)
    Next-->>Оператор: Список заявок

    Оператор->>Next: Клик по заявке
    Next->>Nest: GET /applications/:id
    Nest->>Redis: GET app:{id} (read model)
    Redis-->>Nest: cached или null
    alt Кеш промах
        Nest->>DB: SELECT a.*, s.status_history, c.comments FROM applications ...
        DB-->>Nest: full data
        Nest->>Redis: SETEX app:{id} (TTL 1h)
    end
    Nest-->>Next: { id, description, files, statuses, comments, ... }
    Next-->>Оператор: Детальная карточка

    Note over Оператор: Вариант A: Взять в работу
    Оператор->>Next: Нажимает «Взять в работу»
    Next->>Nest: PATCH /applications/:id/status { status: 'in_progress' }
    Nest->>Nest: validateTransition('received', 'in_progress')
    Nest->>DB: BEGIN
    Nest->>DB: UPDATE applications SET status='in_progress', assigned_to=$op, updated_at=NOW()
    Nest->>DB: INSERT application_statuses (received → in_progress)
    Nest->>Audit: INSERT audit_log (applications, 'UPDATE')
    Nest->>Redis: DEL app:{id} (инвалидация кеша)
    Nest->>DB: COMMIT
    Nest->>Bull: add('notifications', { type: 'status_changed', appId, newStatus: 'in_progress' })
    Nest-->>Next: { status: 'in_progress', assignedTo: { id, name } }
    Next-->>Оператор: Статус обновлён

    Note over Оператор: Вариант B: Отклонить
    Оператор->>Next: Нажимает «Отклонить» + причина
    Next->>Nest: PATCH /applications/:id/status { status: 'rejected', comment: '...' }
    Nest->>Nest: validateTransition('received', 'rejected')
    Nest->>DB: ... (аналогично, но status='rejected')
    Nest->>Bull: add('notifications', { type: 'app_rejected', appId, reason })
    Nest-->>Next: { status: 'rejected' }
    Next-->>Оператор: Заявка отклонена

    Note over Оператор: Вариант C: Выполнено (после in_progress)
    Оператор->>Next: Нажимает «Выполнено»
    Next->>Nest: PATCH /applications/:id/status { status: 'resolved' }
    Nest->>Nest: validateTransition('in_progress', 'resolved')
    Nest->>DB: UPDATE ... SET status='resolved', resolved_at=NOW()
    Nest->>Bull: add('notifications', { type: 'app_resolved', appId })
    Nest-->>Next: { status: 'resolved', resolvedAt: '...' }
    Next-->>Оператор: Заявка выполнена, ожидает подтверждения

    Note over Житель: Далее: житель подтверждает или переоткрывает
    Житель->>Next: «Подтвердить закрытие»
    Next->>Nest: PATCH /applications/:id/status { status: 'closed' }
    Nest->>DB: UPDATE ... SET status='closed'
    Nest-->>Next: ✓
```

### 6.3 Вход с ЕСИА (OIDC + PKCE)

```mermaid
sequenceDiagram
    actor Browser
    participant Next as BFF (Next.js)
    participant Nest as NestJS Auth
    participant ESIA as ЕСИА (Госуслуги)
    participant DB as PostgreSQL
    participant Redis as Redis

    Browser->>Next: GET /api/auth/esia/login
    Next->>Nest: generatePkceParams()
    Nest-->>Next: { codeVerifier, codeChallenge, state }
    Next->>Redis: STORE pkce:{state} = { verifier, redirect } TTL: 600s
    Next->>Browser: 302 Redirect to ESIA
    Browser->>ESIA: GET /esia/oauth/authorize?response_type=code&client_id=...&code_challenge=...&state=...

    Note over Browser: Пользователь вводит логин/пароль на портале Госуслуг

    ESIA->>Browser: 302 Redirect to /api/auth/esia/callback?code=...&state=...
    Browser->>Next: GET /api/auth/esia/callback?code=...&state=...
    Next->>Redis: GET pkce:{state} → { verifier }
    Next->>Nest: exchangeCode(code, verifier)

    Nest->>ESIA: POST /esia/oauth/token { grant_type=authorization_code, code, code_verifier, client_assertion=JWT }
    ESIA-->>Nest: { access_token, id_token, refresh_token }

    Nest->>ESIA: GET /esia/rs/prns (Authorization: Bearer access_token)
    ESIA-->>Nest: { snils, email, phone, firstName, lastName, middleName }

    Nest->>Nest: verifyIdToken(id_token) через JWKS ESIA

    Nest->>DB: SELECT * FROM citizens WHERE external_id = snils
    alt Новый пользователь
        Nest->>DB: INSERT citizens (external_id, snils_encrypted, full_name, ...)
    else Существующий
        Nest->>DB: UPDATE citizens SET esia_last_auth = NOW(), full_name = ...
    end

    Nest->>Redis: STORE session:{id} = { userId, role: 'resident', ... } TTL: 7d
    Nest-->>Next: { sessionId, user }
    Next->>Browser: Set-Cookie (httpOnly, secure, sameSite=strict)
    Next->>Browser: 302 Redirect to /citizen/dashboard
    Browser->>Browser: Авторизован
```

### 6.4 Вход с УКЭП (МинЖКХ)

```mermaid
sequenceDiagram
    actor Admin
    participant Browser
    participant CryptoPro as CryptoPro CSP (Plugin)
    participant CA as Удостоверяющий Центр
    participant Nest as NestJS Auth
    participant DB as PostgreSQL
    participant Redis as Redis

    Admin->>Browser: Вставляет токен JaCarta/Rutoken
    Browser->>CryptoPro: Проверка установленного плагина
    CryptoPro-->>Browser: { pluginVersion, certificates }

    Admin->>Browser: Выбирает сертификат из списка
    Browser->>Nest: POST /api/v1/auth/ca-challenge
    Nest->>Redis: STORE challenge:{randomUUID} = { certThumbprint, expires: +5min }
    Nest-->>Browser: { challenge: "a1b2c3d4...", sessionId }

    Admin->>Browser: Нажимает «Подписать»
    Browser->>CryptoPro: sign(challenge, certificate)
    CryptoPro->>CA: Проверка статуса сертификата (OCSP)
    CA-->>CryptoPro: { status: 'valid' }
    CryptoPro-->>Browser: { signature: "signed_hex...", certificate: "pem..." }

    Browser->>Nest: POST /api/v1/auth/ca-login { sessionId, certificate, signature }

    Nest->>Redis: GET challenge:{sessionId}
    Nest->>Nest: verifyCaSignature(certificate, challenge, signature)
    Nest->>Nest: X509Certificate(certificate)
    Nest->>Nest: Проверка: срок действия OK
    Nest->>Nest: Проверка: выпущен доверенным УЦ
    Nest->>Nest: Проверка: email принадлежит МинЖКХ (domain check)

    Nest->>DB: SELECT * FROM uk_staff WHERE email = cert.email AND role = 'minzhkh_admin'
    alt Не найден
        Nest-->>Browser: 403 Forbidden
    else Найден
        Nest->>Redis: DEL challenge:{sessionId}
        Nest->>Redis: SET session:{id} = { userId, role: 'minzhkh_admin', tenantId: null } TTL: 4h
        Nest-->>Browser: Set-Cookie + redirect to /admin/dashboard
    end

    Admin->>Browser: Видит дашборд МинЖКХ
```

---

## Приложение: Нормативные сроки SLA

| Тип заявки | Время реакции | Время решения |
|------------|--------------|---------------|
| Аварийная (протечки, пожары, отключения) | 30 мин | 24 часа |
| Высокий приоритет (отсутствие отопления/воды) | 2 часа | 3 дня |
| Плановая (ремонт подъезда, замена ламп) | 8 часов | 7 дней |
| Жалоба (на действия/бездействие УК) | 24 часа | 14 дней |
| Запрос документов | 24 часа | 5 дней |

## Приложение: Нотификации по событиям

| Событие | Житель | Оператор УК | Админ МинЖКХ |
|---------|--------|-------------|--------------|
| `ApplicationCreated` | Email (подтверждение) | Telegram/Push (новая заявка) | — |
| `StatusChanged: in_progress` | Push (в работе) | — | — |
| `StatusChanged: waiting_documents` | Email (запрос документов) | — | — |
| `StatusChanged: resolved` | Push (выполнено, ожидает подтверждения) | — | — |
| `StatusChanged: closed` | — | Push (подтверждено) | — |
| `StatusChanged: reopened` | — | Push (переоткрыто) | — |
| `UkBlocked` | Email (ваша УК заблокирована) | Email (ваша организация заблокирована) | — |
| `SlaBreached` | — | Push (просроченная заявка) | Push (эскалация) |
| `RatingChanged` | — | — | Push (изменение в топ-10) |
