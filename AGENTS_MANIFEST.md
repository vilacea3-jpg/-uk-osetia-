# AGENTS MANIFEST — Оркестрация субагентов проекта «УК Осетия»

> Версия: 1.0
> Статус: Утверждён

---

## Роли субагентов

| Роль | Тип task | Ответственность | Вход | Выход |
|------|----------|-----------------|------|-------|
| **Architect** | `general` | Валидация архитектурных решений, cross-check между модулями, разрешение конфликтов | Задача + 7 документов | Заключение о соответствии |
| **Backend Engineer** | `general` | Генерация NestJS-кода: модули, сервисы, контроллеры, DTO, guards | DEV_ROADMAP задача + reference docs | Код модуля + тесты |
| **DB Engineer** | `general` | Генерация SQL-миграций, RLS-политик, audit-триггеров, индексов | DEV_ROADMAP задача + DATABASE_SCHEMA | SQL-миграция + тесты изоляции |
| **Frontend Engineer** | `general` | Генерация Next.js 15 компонентов, Server Actions, страниц | API-спецификация + USER_JOURNEY | Компоненты + E2E-тесты |
| **Reviewer** | `general` | Code review, проверка соответствия документам, style guide, security | Код любого субагента + reference docs | Review report: approve/ changes needed |
| **Security Auditor** | `general` | Валидация безопасности: RLS, шифрование, ЕСИА, 2FA, audit | Код + SECURITY_PROTOCOL | Security report |
| **QA Engineer** | `general` | Генерация тестов, проверка coverage, нагрузочные сценарии | Код + TESTING_PLAN | Тесты + test report |

---

## Workflow: стандартный цикл задачи

Каждая задача из DEV_ROADMAP проходит этот цикл:

```
┌─────────────────────────────────────────────────────────┐
│                     ORCHESTRATOR (я)                      │
│  Формирую контекст: задача, ссылки на документы, API     │
└────────────────────────┬────────────────────────────────┘
                         │
           ┌─────────────┴─────────────┐
           ▼                           ▼
┌──────────────────────┐   ┌──────────────────────┐
│   GENERATOR          │   │   REVIEWER           │
│  (BE/DB/FE агент)    │   │  (параллельно)       │
│                      │   │                      │
│  Пишет код/миграции  │   │  Проверяет:          │
│  по задаче           │   │  - Соответствие docs  │
│                      │   │  - Style guide        │
│                      │   │  - Типовые ошибки     │
└──────────┬───────────┘   └──────────┬────────────┘
           │                          │
           └──────────┬───────────────┘
                      ▼
           ┌──────────────────────┐
           │  MERGE               │
           │  (я свожу результаты)│
           │  - Применяю fix'ы    │
           │  - Cross-check       │
           └──────────┬───────────┘
                      ▼
           ┌──────────────────────┐
           │  CROSS-CHECK         │
           │  (Architect агент)   │
           │  - Соседние модули   │
           │  - RLS консистентн.  │
           │  - API контракты     │
           └──────────┬───────────┘
                      ▼
           ┌──────────────────────┐
           │  OUTPUT TO USER      │
           │  - Что сделано       │
           │  - Какие агенты      │
           │  - Что проверено     │
           └──────────────────────┘
```

---

## Шаблон промта для субагента

```markdown
## Роль: {Backend Engineer | DB Engineer | Frontend Engineer | Reviewer}

## Контекст
- Проект: УК Осетия (ГИС ЖКХ РСО-Алания)
- Стек: NestJS, Next.js 15, PostgreSQL 16+, Redis, MinIO
- Документация: {ссылки на конкретные ADR/разделы}

## Задача
{Номер задачи из DEV_ROADMAP}: {Название}

## Принятые решения (обязательны к соблюдению)
1. RLS — функциональный подход: app.is_minzhkh_admin(), app.is_tenant_staff(), app.current_role()
2. Статусы заявок: draft → received → in_progress → waiting_documents → resolved → closed/rejected/reopened
3. Аудит — триггер audit.audit_trigger_func() с hash chain
4. Все ПДн шифруются AES-256-GCM на уровне приложения
5. ЕСИА — OIDC Authorization Code + PKCE

## Требования к выходу
- {Тип файлов для генерации}
- {Style guidelines}
- {Что обязательно включить}

## Примечания
{Дополнительный контекст, ссылки на другие модули}
```

---

## Правила cross-check

После каждой генерации проверять:

| Что проверять | Против | Инструмент |
|---|---|---|
| RLS-политики | SECURITY_PROTOCOL.md + DATABASE_SCHEMA.mermaid | Grep политик по имени таблицы |
| Enum статусов | USER_JOURNEY_MAP.md (таблица transition) | Сверка всех switch/case |
| API-эндпоинты | USER_JOURNEY_MAP.md (секция API) | Проверка path, method, DTO |
| Имена миграций | DEV_ROADMAP.json (последовательность) | Порядок не нарушен |
| import paths | Фактическая структура папок | Проверка всех import/require |
| Названия триггеров | DATABASE_SCHEMA.mermaid (секция Audit) | audit_trigger_func() |

---

## Формат отчёта о выполненной задаче

После каждой задачи писать:

```markdown
### Задача: {P0-T1}: {Название}

**Статус:** ✅ Выполнено

**Использованы субагенты:**
- Generator: Backend Engineer (task_id: ...)
- Reviewer: Reviewer Agent (task_id: ...)

**Создано:**
- `src/.../файл1.ts` (120 строк)
- `src/.../файл2.ts` (45 строк)

**Cross-check:**
- ✅ RLS политики соответствуют DATABASE_SCHEMA
- ✅ API эндпоинт совпадает с USER_JOURNEY_MAP
- ✅ Enum статусов корректен

**Блокеры:** Нет
```
