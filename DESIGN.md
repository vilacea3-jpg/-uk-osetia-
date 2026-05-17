---
name: Monad
description: Высококонтрастный минимализм с моноширинной типографикой, мягкими градиентами и воздушной компоновкой. Светлая тема с ахроматической палитрой и одним мягким голубовато-серым акцентом.
colors:
  ink: "#000000"
  on-ink: "#FFFFFF"
  paper-canvas: "#F6F3F1"
  on-paper-canvas: "#242424"
  off-black: "#242424"
  on-off-black: "#FFFFFF"
  pale-stone: "#4E4D4D"
  whisper-gray: "#3D3D3D"
  atmosphere-wash: "#CFDAF5"
  on-atmosphere-wash: "#1A1D2E"
  subtle-link: "#333333"
  faint-text: "#797776"
  sunset-violet-gradient-start: "rgba(255, 148, 115, 0.8)"
  sunset-violet-gradient-end: "rgba(160, 181, 235, 0.8)"
  sky-mint-gradient-start: "rgb(160, 181, 235)"
  sky-mint-gradient-end: "rgb(167, 252, 205)"
  amber-glow-gradient-start: "rgba(226, 193, 97, 0.7)"
  amber-glow-gradient-end: "rgba(243, 122, 10, 0.7)"
typography:
  display:
    fontFamily: "Untitled Serif, Noto Serif, Georgia, ui-serif, serif"
    fontSize: 5rem
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.02em
  heading-lg:
    fontFamily: "Untitled Serif, Noto Serif, Georgia, ui-serif, serif"
    fontSize: 2.5rem
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.02em
  heading:
    fontFamily: "Untitled Serif, Noto Serif, Georgia, ui-serif, serif"
    fontSize: 1.75rem
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.02em
  heading-sm:
    fontFamily: "Untitled Serif, Noto Serif, Georgia, ui-serif, serif"
    fontSize: 1.5rem
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.02em
  subheading:
    fontFamily: "ABC Diatype Mono, IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: 1.25rem
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.022em
  body:
    fontFamily: "ABC Diatype Mono, IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: -0.02em
  body-sm:
    fontFamily: "ABC Diatype Mono, IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: -0.014em
  caption:
    fontFamily: "ABC Diatype Mono, IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: 0.75rem
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0.05em
  button:
    fontFamily: "ABC Diatype Mono, IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.02em
  label:
    fontFamily: "ABC Diatype Mono, IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: 0.875rem
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.014em
  overline:
    fontFamily: "ABC Diatype Mono, IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: 0.75rem
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.05em
    textTransform: uppercase
  alternate-body:
    fontFamily: "Untitled Sans, Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: -0.02em
rounded:
  none: 0px
  sm: 8px
  md: 24px
  lg: 40px
  xl: 100px
  full: 2000px
spacing:
  xs: 8px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 40px
  2xl: 72px
  3xl: 80px
  4xl: 200px
  5xl: 216px
layout:
  pageMaxWidth: 1432px
  sectionGap: 40px
  cardPadding: 40px
  elementGap: 16px
components:
  button-primary:
    backgroundColor: "{colors.off-black}"
    textColor: "{colors.paper-canvas}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    paddingX: 16px
    paddingY: 16px
  button-primary-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    paddingX: 16px
    paddingY: 16px
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.off-black}"
    borderColor: "{colors.off-black}"
    borderWidth: 1px
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    paddingX: 16px
    paddingY: 16px
  button-secondary-hover:
    backgroundColor: "{colors.off-black}"
    textColor: "{colors.on-off-black}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    paddingX: 16px
    paddingY: 16px
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.off-black}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    paddingX: 16px
    paddingY: 8px
  button-ghost-hover:
    backgroundColor: "{colors.paper-canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    paddingX: 16px
    paddingY: 8px
  input-text:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    borderColor: "{colors.pale-stone}"
    borderWidth: 1px
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    paddingX: 16px
    paddingY: 12px
  input-text-focus:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    borderColor: "{colors.off-black}"
    borderWidth: 2px
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    paddingX: 16px
    paddingY: 12px
  card:
    backgroundColor: "{colors.atmosphere-wash}"
    textColor: "{colors.on-atmosphere-wash}"
    rounded: "{rounded.lg}"
    padding: 40px
  card-elevated:
    backgroundColor: "{colors.paper-canvas}"
    textColor: "{colors.on-paper-canvas}"
    rounded: "{rounded.lg}"
    padding: 40px
    boxShadow: "rgba(0, 0, 0, 0.1) 0px 0px 10px 0px"
  card-bordered:
    backgroundColor: "{colors.paper-canvas}"
    textColor: "{colors.on-paper-canvas}"
    rounded: "{rounded.lg}"
    padding: 40px
    borderColor: "{colors.pale-stone}"
    borderWidth: 1px
  card-interactive:
    backgroundColor: "{colors.atmosphere-wash}"
    textColor: "{colors.on-atmosphere-wash}"
    rounded: "{rounded.lg}"
    padding: 40px
  card-interactive-hover:
    backgroundColor: "#C4D0F0"
    textColor: "{colors.on-atmosphere-wash}"
    rounded: "{rounded.lg}"
    padding: 40px
  tag:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    borderWidth: 1px
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    paddingX: 12px
    paddingY: 4px
  tag-subtle:
    backgroundColor: "transparent"
    textColor: "{colors.faint-text}"
    borderColor: "{colors.faint-text}"
    borderWidth: 1px
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    paddingX: 12px
    paddingY: 4px
  navigation-bar:
    backgroundColor: "{colors.paper-canvas}"
    textColor: "{colors.on-paper-canvas}"
    height: 64px
  navigation-item:
    backgroundColor: "transparent"
    textColor: "{colors.off-black}"
    typography: "{typography.body}"
    paddingX: 10px
    paddingY: 8px
  navigation-item-hover:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    textDecoration: "underline"
    paddingX: 10px
    paddingY: 8px
  notification-bar:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-ink}"
    typography: "{typography.body-sm}"
    paddingX: 16px
    paddingY: 10px
  notification-bar-link:
    backgroundColor: "transparent"
    textColor: "{colors.paper-canvas}"
    borderColor: "{colors.paper-canvas}"
    borderWidth: 1px
    typography: "{typography.body-sm}"
    rounded: "{rounded.xl}"
    paddingX: 16px
    paddingY: 8px
  inline-link:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    paddingX: 5px
  inline-link-subtle:
    backgroundColor: "transparent"
    textColor: "{colors.subtle-link}"
    typography: "{typography.body}"
    paddingX: 5px
  divider:
    backgroundColor: "{colors.pale-stone}"
    height: 1px
  hero-section:
    paddingY: 80px
    maxWidth: 800px
  faq-item:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    borderBottom: "1px solid {colors.pale-stone}"
    paddingY: 24px
  faq-question:
    typography: "{typography.body}"
    textColor: "{colors.ink}"
  faq-answer:
    typography: "{typography.alternate-body}"
    textColor: "{colors.pale-stone}"
  modal:
    backgroundColor: "{colors.paper-canvas}"
    textColor: "{colors.on-paper-canvas}"
    rounded: "{rounded.lg}"
    padding: 40px
    boxShadow: "rgba(0, 0, 0, 0.1) 0px 0px 10px 0px"
  modal-overlay:
    backgroundColor: "rgba(0, 0, 0, 0.3)"
  tooltip:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    paddingX: 12px
    paddingY: 6px
---
# Monad

> Мягко освещённая панель управления. Высококонтрастный минимализм с моноширинной типографикой.

**Тема:** светлая

**Основной шрифт:** ABC Diatype Mono (моноширинный, для всего UI)

**Акцидентный шрифт:** Untitled Serif (для заголовков секций)

**Плотность:** comfortable (комфортная)

---

## Обзор

Monad — это стиль, вдохновлённый точностью приборной панели и чистотой минимализма. Ахроматическая палитра с одним мягким акцентом (голубовато-серый Atmosphere Wash) создаёт ощущение воздуха и ясности. Моноширинный шрифт во всех элементах интерфейса придаёт техническую точность и премиальность.

**Ключевые принципы:**

1. **Моноширинная унификация.** ABC Diatype Mono используется для всего UI — от кнопок до основного текста. Это создаёт уникальный, узнаваемый визуальный голос.
2. **Контраст без цвета.** Иерархия строится на оттенках серого и чёрного, а не на цвете. Единственный цветовой акцент — мягкий голубовато-серый Atmosphere Wash для карточек.
3. **Воздушность.** Крупные отступы (40px карточки, 40px секции), максимальная ширина контента 1432px.
4. **Pill-геометрия.** Все кнопки имеют 100px скругление (капсулы). Карточки — 40px.
5. **Градиенты как декор.** Мягкие градиенты (закат, мята, янтарь) используются исключительно как декоративные элементы, никогда для UI-компонентов.
6. **Сериф для иерархии.** Untitled Serif используется только для заголовков разделов и display-текста, создавая классический контраст с моноширинным UI.

---

## Цвета

Палитра преимущественно ахроматическая. Ink (#000000) и Off-Black (#242424) задают контраст. Paper Canvas (#F6F3F1) — тёплая, чуть кремовая база. Единственный цветной элемент — Atmosphere Wash (#CFDAF5), мягкий голубовато-серый для карточек.

### Основная палитра

| Токен | Значение | Роль | Контраст |
|-------|----------|------|----------|
| `--color-ink` | `#000000` | Основной текст, заголовки, иконки, сильные границы | 17.5:1 на Paper Canvas (AAA) |
| `--color-paper-canvas` | `#F6F3F1` | Фон страницы, базовый фон карточек | — |
| `--color-off-black` | `#242424` | Второстепенный текст, фон кнопок, границы ghost-элементов, навигация | 11.2:1 на Paper Canvas (AAA) |
| `--color-atmosphere-wash` | `#CFDAF5` | Фон карточек и секций, мягкий голубовато-серый акцент | — |
| `--color-pale-stone` | `#4E4D4D` | Приглушённый текст, декоративные линии | 5.5:1 на Paper Canvas (AA) |
| `--color-faint-text` | `#797776` | Третичный текст, ослабленные ссылки | 3.5:1 на Paper Canvas (не проходит AA — только для декоративных элементов) |

### Функциональные и акцентные цвета

| Токен | Значение | Назначение |
|-------|----------|------------|
| `--color-whisper-gray` | `#3D3D3D` | Декоративные линии, второстепенные элементы |
| `--color-subtle-link` | `#333333` | Ненавязчивый цвет ссылок и соответствующих границ |
| `--gradient-sunset-violet` | linear-gradient(rgba(255, 148, 115, 0.8) 7%, rgba(160, 181, 235, 0.8) 83.82%) | Декоративный градиент (тёплый закат) |
| `--gradient-sky-mint` | linear-gradient(rgb(160, 181, 235), rgb(167, 252, 205)) | Декоративный градиент (свежесть и ясность) |
| `--gradient-amber-glow` | linear-gradient(270deg, rgba(226, 193, 97, 0.7) 23.5%, rgba(243, 122, 10, 0.7) 76%) | Декоративный градиент (тёплый янтарь) |

**Важно:** цветовые градиенты используются только в декоративных/иллюстративных целях. Никогда не применяются для кнопок, форм, навигации или других интерактивных элементов.

### Проверка контрастности (WCAG)

| Пара | Коэффициент | Уровень |
|-----|-------------|---------|
| Ink (#000000) на Paper Canvas (#F6F3F1) | 17.5:1 | AAA |
| Off-Black (#242424) на Paper Canvas (#F6F3F1) | 11.2:1 | AAA |
| Pale Stone (#4E4D4D) на Paper Canvas (#F6F3F1) | 5.5:1 | AA |
| Ink (#000000) на Atmosphere Wash (#CFDAF5) | 14.1:1 | AAA |
| Off-Black (#242424) на Atmosphere Wash (#CFDAF5) | 9.1:1 | AAA |
| Faint Text (#797776) на Paper Canvas (#F6F3F1) | 3.5:1 | Не соответствует (только для декоративных/малозначимых элементов) |

---

## Типографика

### Базовая гарнитура: ABC Diatype Mono

**ABC Diatype Mono** — моноширинный шрифт с уникальным характером. Используется для **всех** элементов интерфейса: кнопки, метки, основной текст, навигация. Это сознательный выбор: моноширинность придаёт интерфейсу точность и техническую премиальность.

**Запасные варианты:** IBM Plex Mono → ui-monospace → SFMono-Regular → Menlo → Monaco → Consolas → monospace

### Акцидентная гарнитура: Untitled Serif

**Untitled Serif** — классическая антиква для display-заголовков. Контрастирует с моноширинным UI, добавляя ноту авторитетности и классики.

**Запасные варианты:** Noto Serif → Georgia → ui-serif → Times New Roman → serif

### Альтернативная гарнитура: Untitled Sans

**Untitled Sans** — только для длинных текстовых блоков, где моноширинный шрифт снижает читаемость. Не для UI-элементов.

**Запасные варианты:** Inter → ui-sans-serif → system-ui → Segoe UI → Roboto → sans-serif

### Шкала

| Роль | Размер | Высота строки | Межбукв. интервал | Шрифт | Вес |
|------|--------|---------------|-------------------|-------|-----|
| display | 80px / 5rem | 1.2 | -0.02em | Untitled Serif | 400 |
| heading-lg | 40px / 2.5rem | 1.2 | -0.02em | Untitled Serif | 400 |
| heading | 28px / 1.75rem | 1.2 | -0.02em | Untitled Serif | 400 |
| heading-sm | 24px / 1.5rem | 1.2 | -0.02em | Untitled Serif | 400 |
| subheading | 20px / 1.25rem | 1.2 | -0.022em | ABC Diatype Mono | 500 |
| body | 16px / 1rem | 1.35 | -0.02em | ABC Diatype Mono | 400 |
| body-sm | 14px / 0.875rem | 1.3 | -0.014em | ABC Diatype Mono | 400 |
| caption | 12px / 0.75rem | 1.35 | 0.05em | ABC Diatype Mono | 400 |
| button | 16px / 1rem | 1.2 | -0.02em | ABC Diatype Mono | 400 |
| label | 14px / 0.875rem | 1.2 | -0.014em | ABC Diatype Mono | 500 |
| overline | 12px / 0.75rem | 1.2 | 0.05em | ABC Diatype Mono | 500 |
| alternate-body | 16px / 1rem | 1.35 | -0.02em | Untitled Sans | 400 |

### Правила применения

1. **ABC Diatype Mono — везде.** Все UI-тексты (кнопки, метки, поля, навигация, подписи) используют моноширинный шрифт. Это не опционально.
2. **Untitled Serif — только для заголовков.** Никогда не использовать сериф для body-текста или UI-элементов.
3. **Untitled Sans — только для длинных текстов.** Если текстовый блок превышает 3 строки в интерфейсе, можно использовать Untitled Sans для лучшей читаемости.
4. **Отрицательный tracking — подпись стиля.** Заголовки Untitled Serif всегда с -0.02em letter-spacing. Моноширинный текст — с -0.02em (кроме caption с +0.05em).
5. **Никаких жирных weight.** Максимальный вес — 500 (Medium). Основной вес — 400 (Regular). Semibold и Bold не используются.

---

## Компоновка

### Макет

Система использует центрированный макет с максимальной шириной 1432px.

| Параметр | Значение |
|----------|----------|
| Макс. ширина страницы | 1432px |
| Отступ между секциями | 40px |
| Паддинг карточек | 40px |
| Отступ между элементами | 16px |
| Выравнивание | Центрированное |

### Базовая единица: 8px

| Токен | Значение | Применение |
|-------|----------|------------|
| `--spacing-xs` | 8px | Микро-отступы, паддинг элементов навигации |
| `--spacing-sm` | 16px | Паддинг кнопок, отступ между элементами |
| `--spacing-md` | 24px | Внутренние отступы в FAQ |
| `--spacing-lg` | 32px | Отступ между крупными блоками |
| `--spacing-xl` | 40px | Паддинг карточек, отступ между секциями |
| `--spacing-2xl` | 72px | Крупные отступы между разделами |
| `--spacing-3xl` | 80px | Внешние отступы hero-секции |
| `--spacing-4xl` | 200px | Макро-отступы |
| `--spacing-5xl` | 216px | Максимальные отступы (редко) |

### Скругления

Monad использует необычную геометрию скруглений: от умеренных до экстремальных.

| Элемент | Значение | Токен |
|---------|----------|-------|
| Теги, бейджи | 2000px (полностью скруглённые) | `--radius-tags` |
| Карточки | 40px | `--radius-cards` |
| Кнопки | 100px (капсулы) | `--radius-buttons` |
| Поля ввода | 40px | `--radius-other` |
| Модальные окна | 40px | `--radius-lg` |
| Тултипы | 8px | `--radius-sm` |

**Правило:** элементы управления (кнопки) — 100px (капсулы). Контейнеры (карточки, модалки) — 40px. Никаких острых углов. Теги — 2000px (полный pill).

### Тени

Monad использует минимальные тени. Единственный стандарт:

```
rgba(0, 0, 0, 0.1) 0px 0px 10px 0px
```

Применяется только для: модальных окон, всплывающих элементов, поднятых карточек. Основной способ разделения высоты — цвет фона, а не тени.

---

## Высота и поверхности

Monad использует цвет фона для обозначения иерархии, а не тени.

| Уровень | Название | Значение | Назначение |
|---------|----------|----------|------------|
| 0 | Paper Canvas | `#F6F3F1` | Базовый фон страницы |
| 1 | Atmosphere Wash | `#CFDAF5` | Повышенные карточки, секции с контентом |
| 2 | Off-Black | `#242424` | Фон первичных кнопок, тёмные элементы UI |
| 3 | Ink | `#000000` | Верхняя панель уведомлений, элементы наивысшего контраста |

**Правило:** элементы уровня 0 и 1 — светлые. Уровни 2 и 3 — тёмные, только для кнопок и notification bar. Никаких промежуточных серых фонов.

---

## Компоненты

### Кнопки

Все кнопки имеют pill-форму (100px скругление). Крупные паддинги (16px вертикаль, 16px горизонталь).

**Первичная кнопка (filled)**

```
Фон:          #242424 (Off-Black)
Текст:        #F6F3F1 (Paper Canvas)
Скругление:   100px
Паддинг:      16px × 16px
Шрифт:        ABC Diatype Mono, 16px, 400

Hover:  Фон #000000 (Ink), текст #FFFFFF
```

**Вторичная кнопка (outlined/ghost)**

```
Прозрачный фон
Граница:  1px solid #242424 (Off-Black)
Текст:    #242424 (Off-Black)
Скругление: 100px
Паддинг:    16px × 16px
Шрифт:      ABC Diatype Mono, 16px, 400

Hover:  Фон #242424, текст #FFFFFF
```

**Ghost-кнопка (без границы)**

```
Прозрачный фон, без границы
Текст:    #242424
Паддинг:  16px × 8px
Скругление: 100px

Hover:  Фон #F6F3F1, текст #000000
```

### Ссылки

**Текстовая ссылка**

```
Текст: #000000 или #333333 (Subtle Link)
Паддинг: 5px по бокам
Без фона и границы
ABC Diatype Mono, 16px
Hover: подчёркивание
```

### Поля ввода

```
Фон:          прозрачный
Текст:        #000000
Граница:      1px solid #4E4D4D
Скругление:   40px
Паддинг:      16px × 12px
Шрифт:        ABC Diatype Mono, 16px, 400

Focus:  Граница 2px solid #242424
Placeholder: #4E4D4D
```

### Карточки

**Стандартная карточка (Feature Card)**

```
Фон:          #CFDAF5 (Atmosphere Wash)
Текст:        #1A1D2E
Скругление:   40px
Паддинг:      40px
```

**Поднятая карточка (elevated)**

```
Фон:          #F6F3F1
Текст:        #242424
Скругление:   40px
Паддинг:      40px
Тень:         rgba(0, 0, 0, 0.1) 0px 0px 10px 0px
```

**Карточка с границей**

```
Фон:          #F6F3F1
Текст:        #242424
Скругление:   40px
Паддинг:      40px
Граница:      1px solid #4E4D4D
```

### Теги (Tags / Diagram Node Tags)

```
Прозрачный фон
Граница:  1px solid #000000 (или #242424, или #797776)
Текст:    цвет границы
Скругление: 2000px (полный pill)
Шрифт:    ABC Diatype Mono, 12px, letter-spacing 0.05em
Паддинг:  12px × 4px
```

### Верхняя навигация

**Navigation Bar**

```
Фон:          #F6F3F1
Высота:       64px
Пункты:       ABC Diatype Mono, 16px, #242424
Паддинг:      10px × 8px
Hover:        подчёркивание #000000
```

**Notification Bar (верхняя плашка)**

```
Фон:          #000000 (Ink)
Текст:        #FFFFFF
Шрифт:        ABC Diatype Mono, 14px
Паддинг:      16px × 10px
Ссылка:       #F6F3F1, border 1px solid #F6F3F1, скругление 100px
```

### FAQ Accordion

```
Прозрачный фон
Нижняя граница: 1px solid #4E4D4D
Вопрос: ABC Diatype Mono, 16px, #000000
Ответ:  Untitled Sans (для читаемости длинного текста), 16px, #4E4D4D
Паддинг: 24px по вертикали
```

### Модальные окна

```
Фон:          #F6F3F1
Текст:        #242424
Скругление:   40px
Паддинг:      40px
Тень:         rgba(0, 0, 0, 0.1) 0px 0px 10px 0px
Оверлей:      rgba(0, 0, 0, 0.3)
```

### Разделители

```
Цвет:   #4E4D4D
Толщина: 1px
```

---

## Do's and Don'ts

### Do

- Используйте **ABC Diatype Mono** для всех UI-элементов и основного текста — это основа визуального голоса бренда
- Используйте **Untitled Serif** исключительно для заголовков разделов и display-текста
- Применяйте `#000000` (Ink) для первичного текста и критически важных интерактивных элементов
- Используйте `#F6F3F1` (Paper Canvas) как базовый фон страницы и `#CFDAF5` (Atmosphere Wash) для визуального выделения карточек
- Обеспечьте всем кнопкам скругление 100px (капсулы)
- Используйте минимальную границу 1px для ghost-кнопок и тегов, по умолчанию `#242424` или `#000000`
- Соблюдайте 40px паддинг для карточек и крупных CTA
- Держите максимальную ширину контента 1432px

### Don't

- Не используйте яркие, насыщенные цвета для UI-элементов — оставьте их исключительно для декоративных градиентов
- Не добавляйте острые углы интерактивным элементам или карточкам — все элементы должны использовать 40px, 100px или 2000px скругление
- Не используйте тяжёлые тени или градиенты на интерактивных элементах — полагайтесь на контраст цвета и тонкие границы
- Не смешивайте шрифты за пределами определённых ABC Diatype Mono, Untitled Serif и Untitled Sans
- Не отклоняйтесь от заданного letter-spacing для заголовков — отрицательный tracking (-0.02em) — подпись стиля
- Не создавайте плотные или перегруженные макеты — поддерживайте щедрые отступы (40px секции, 40px карточки)
- Не используйте тёмные фоны для секций без явной причины — сохраняйте доминантную светлую тему

---

## Адаптивность

### Breakpoints

| Название | Ширина | Поведение |
|----------|--------|-----------|
| mobile | < 768px | Одна колонка, уменьшенные паддинги карточек (24px), навигация в гамбургере |
| tablet | 768–1023px | 2-колоночная сетка, стандартные отступы |
| desktop | 1024–1431px | Полноценная многоколоночная сетка |
| wide | ≥ 1432px | Центрированный контент с max-width 1432px |

### Mobile-first

1. Размер шрифта на мобильных не уменьшается — body остаётся 16px.
2. Кнопки сохраняют pill-форму и достаточный touch target (≥ 48px высота).
3. Карточки на мобильных: паддинг уменьшается до 24px (с 40px), скругление сохраняется 40px.

---

## Декоративные элементы

### Градиенты

Monad использует три декоративных градиента. Они применяются **только** как фоны для иллюстративных или декоративных секций, никогда для UI-компонентов.

| Градиент | Направление | Цвета | Настроение |
|----------|------------|-------|------------|
| Sunset Violet | 7% → 83.82% | #FF9473 → #A0B5EB | Тёплый закат, переход |
| Sky Mint | сверху вниз | #A0B5EB → #A7FCCD | Свежесть, ясность |
| Amber Glow | 270° | #E2C161 → #F37A0A | Тёплый янтарь, энергия |

### Иконки

- Тонкие, минималистичные, в одну линию (outlined)
- Цвет: #000000 (Ink) или #4E4D4D (Pale Stone)
- Размер: 20px для inline, 24px для автономных иконок
- Используются минимально — функциональность, не декор

---

## Компонентные промпты (для агентов)

### Пример: Hero Section

```
Создай Hero Section с заголовком «Безопасность ваших данных — наш приоритет».
Шрифт Untitled Serif, 400 weight, 80px, цвет #000000, letter-spacing -0.02em.
Центрированный текст. Под ним — первичная кнопка «Начать работу»: фон #242424,
текст #F6F3F1, скругление 100px, паддинг 16px × 16px, ABC Diatype Mono 400.
Вся секция на фоне #F6F3F1.
```

### Пример: Feature Card

```
Создай карточку для раздела «Управляйте данными». Фон #CFDAF5 (Atmosphere Wash),
скругление 40px, паддинг 40px. Заголовок «Управляйте данными» — ABC Diatype Mono,
weight 500, 20px, #1A1D2E. Под ним — описание: ABC Diatype Mono, weight 400,
16px, #4E4D4D.
```

### Пример: Navigation Bar

```
Создай верхнюю навигацию. Фон #F6F3F1. Слева — логотип бренда. Справа —
ссылка-кнопка «Войти» с текстом #242424, граница 1px solid #242424, скругление
100px, паддинг 16px × 16px. Другие ссылки («Возможности», «Цены») —
ABC Diatype Mono, 16px, #242424, без фона и границы.
```

---

## Agent Prompt Guide

### Быстрая ссылка цветов

| Элемент | Значение |
|---------|----------|
| Текст (основной) | `#000000` |
| Текст (второстепенный) | `#242424` или `#4E4D4D` |
| Фон страницы | `#F6F3F1` |
| Фон карточек | `#CFDAF5` |
| Кнопка (фон) | `#242424` |
| Кнопка (текст) | `#F6F3F1` |
| Границы | `#242424` или `#4E4D4D` |
| Акцент | `#CFDAF5` |

### Быстрая ссылка типографики

| Элемент | Размер | Шрифт | Цвет |
|---------|--------|-------|------|
| Display | 80px | Untitled Serif | `#000000` |
| Заголовок | 28px | Untitled Serif | `#000000` |
| Подзаголовок | 20px | ABC Diatype Mono 500 | `#000000` |
| Основной текст | 16px | ABC Diatype Mono 400 | `#000000` |
| Подпись | 14px | ABC Diatype Mono 500 | `#242424` |
| Caption | 12px | ABC Diatype Mono 400 | `#4E4D4D` |

### Проверка консистентности

Перед финализацией любого компонента проверяй:

1. **Шрифт:** все UI-элементы используют ABC Diatype Mono?
2. **Скругление:** кнопки 100px? карточки 40px? теги 2000px?
3. **Цвет:** нет ярких цветов на UI-компонентах? градиенты только в декоре?
4. **Letter-spacing:** заголовки с -0.02em? caption с +0.05em?
5. **Отступы:** карточки 40px? секции 40px?
6. **Тени:** только одна тень (rgba(0,0,0,0.1) 0px 0px 10px 0px)?

---

## Похожие стили

- **Linear** — высококонтрастный монохромный интерфейс с единственным акцентным цветом, острая типографика, чистые функциональные компоненты.
- **Vercel** — моноширинная типографика в UI, минималистичный макет, тонкие градиенты и тени.
- **Stripe** — чёткая информационная иерархия, сдержанное использование цвета, элегантная типографика.
- **Figma** — светлые фоны, чистые функциональные компоненты, тонкие цвета для состояний.

---

## CSS Custom Properties

```css
:root {
  /* Colors */
  --color-ink: #000000;
  --color-paper-canvas: #f6f3f1;
  --color-off-black: #242424;
  --color-pale-stone: #4e4d4d;
  --color-whisper-gray: #3d3d3d;
  --color-atmosphere-wash: #cfdaf5;
  --color-subtle-link: #333333;
  --color-faint-text: #797776;
  --gradient-sunset-violet: linear-gradient(rgba(255, 148, 115, 0.8) 7%, rgba(160, 181, 235, 0.8) 83.82%);
  --gradient-sky-mint: linear-gradient(rgb(160, 181, 235), rgb(167, 252, 205));
  --gradient-amber-glow: linear-gradient(270deg, rgba(226, 193, 97, 0.7) 23.5%, rgba(243, 122, 10, 0.7) 76%);

  /* Typography — Font Families */
  --font-abc-diatype-mono: 'ABC Diatype Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  --font-untitled-serif: 'Untitled Serif', ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
  --font-untitled-sans: 'Untitled Sans', ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;

  /* Typography — Scale */
  --text-caption: 12px;        --leading-caption: 1.35;  --tracking-caption: 0.05px;
  --text-body-sm: 14px;        --leading-body-sm: 1.3;   --tracking-body-sm: -0.014px;
  --text-body: 16px;           --leading-body: 1.35;     --tracking-body: -0.02px;
  --text-subheading: 20px;     --leading-subheading: 1.2; --tracking-subheading: -0.022px;
  --text-heading-sm: 24px;     --leading-heading-sm: 1.2; --tracking-heading-sm: -0.02px;
  --text-heading: 28px;        --leading-heading: 1.2;   --tracking-heading: -0.02px;
  --text-heading-lg: 40px;     --leading-heading-lg: 1.2; --tracking-heading-lg: -0.02px;
  --text-display: 80px;        --leading-display: 1.2;   --tracking-display: -0.02px;

  /* Typography — Weights */
  --font-weight-regular: 400;
  --font-weight-medium: 500;

  /* Spacing */
  --spacing-xs: 8px;    --spacing-sm: 16px;   --spacing-md: 24px;
  --spacing-lg: 32px;   --spacing-xl: 40px;   --spacing-2xl: 72px;
  --spacing-3xl: 80px;  --spacing-4xl: 200px; --spacing-5xl: 216px;

  /* Layout */
  --page-max-width: 1432px;
  --section-gap: 40px;
  --card-padding: 40px;
  --element-gap: 16px;

  /* Border Radius */
  --radius-tags: 2000px;
  --radius-cards: 40px;
  --radius-buttons: 100px;
  --radius-other: 40px;

  /* Shadows */
  --shadow-md: rgba(0, 0, 0, 0.1) 0px 0px 10px 0px;
}
```
