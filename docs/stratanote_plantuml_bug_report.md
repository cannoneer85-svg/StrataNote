# BUG: PlantUML — бесконечная загрузка при первом открытии заметки

> **Компонент:** `Editor.tsx` — PlantUML rendering pipeline
> **Серьёзность:** High (на продакшн-сервере диаграммы не загружаются вообще)
> **Воспроизводимость:** 100%
> **Обнаружено:** 2026-08-07
> **Обнаруженных причин:** 2

---

## Симптомы

1. Открываем заметку с несколькими PlantUML-диаграммами — все блоки показывают «⏳ Загрузка диаграммы PlantUML...» **бесконечно**
2. **На localhost:** переключаемся на другую заметку и возвращаемся — диаграммы отображаются мгновенно
3. **На продакшн-сервере:** смена заметок **не помогает** — загрузка вечная
4. При этом другие файлы с PlantUML (например, `crm-erp-gaming-centers-documentation.md` с 6 диаграммами) работают корректно

## Шаги воспроизведения

1. Создать заметку с ≥3 блоками ` ```plantuml `
2. Перейти в режим «Просмотр»
3. Наблюдать: все блоки зависают на «⏳ Загрузка...»
4. Переключиться на любую другую заметку
5. Вернуться обратно
6. Localhost: диаграммы появляются | Сервер: по-прежнему «Загрузка...»

---

## Причина 1: Невалидный PlantUML-синтаксис (ИСПРАВЛЕНО в документе)

### Проблема

Диаграмма «Карта возможных оптимизаций» содержала **вложенный `@startmindmap` внутри `@startuml`** — это невалидная конструкция:

```plantuml
@startuml Optimizations    ← внешняя обёртка
  ...skinparam...
  @startmindmap             ← вложенный блок (НЕВАЛИДНО!)
    * ...
  @endmindmap
@enduml
```

В PlantUML `@startmindmap` и `@startuml` — это **разные типы диаграмм**, их нельзя вкладывать друг в друга. Java-процесс на этом блоке:
- Либо **зависает** (таймаут)
- Либо **падает с ошибкой**

Поскольку рендеринг диаграмм идёт **последовательно** в цикле `for` (строка 1461), ошибка/зависание на одной диаграмме **блокирует** все остальные.

### Сравнение с рабочим файлом

| | Рабочий (crm-erp) | Проблемный (Deployment) |
|:---|:---:|:---:|
| Кол-во PlantUML-блоков | 6 | 8 |
| Вложенный `@startmindmap` в `@startuml` | ❌ нет | ✅ **есть** |
| Невалидные `skinparam mindmap {}` | ❌ нет | ✅ **есть** |

### Исправление (уже применено)

```diff
- @startuml Optimizations
- !theme cerulean-outline
- skinparam mindmap { ... }
- skinparam node { ... }
- @startmindmap
+ @startmindmap Optimizations
+ title Возможные оптимизации процесса развёртывания
  * Оптимизации
  ...
  @endmindmap
- @enduml
```

### Дополнительное действие

После деплоя исправленного файла необходимо очистить серверный кэш PlantUML:
- Удалить файлы из `server/cache/plantuml/` на сервере
- Или перезапустить StrataNote

---

## Причина 2: Race Condition в клиентском рендеринге (BUG в StrataNote)

Даже с валидным PlantUML, при первом открытии заметки возникает race condition между тремя механизмами в `Editor.tsx`.

### Участники цикла

```
renderMarkdown() ──► DOM (placeholder «Загрузка...»)
       ▲                        │
       │                        ▼
setRenderedPlantUML() ◄── useEffect/renderPlantUML()
  (React re-render)           │
       │                      ▼
       └──── MutationObserver (childList: true, subtree: true)
```

### Пошаговый разбор

| Шаг | Что происходит | Строки |
|:---:|:---|:---:|
| 1 | `content` меняется → `renderMarkdown()` генерирует HTML | 2567–2588 |
| 2 | `renderedPlantUML` пуст → все блоки = placeholder «⏳ Загрузка...» | 2588 |
| 3 | `useEffect` вызывает `renderPlantUML()` | 1538 |
| 4 | Находит `.plantuml-diagram` без `data-processed`, шлёт POST на `/api/plantuml/render` | 1445–1488 |
| 5 | Получает SVG, пишет `el.innerHTML = svg` напрямую в DOM | 1493 |
| 6 | Вызывает `setRenderedPlantUML(prev => ({...prev, ...newRendered}))` | 1511 |
| 7 | **React re-render** → `renderMarkdown()` перезапускается | — |
| 8 | Из-за React batching `renderedPlantUML` ещё **не обновлён** → снова placeholder в DOM | 2588 |
| 9 | **MutationObserver** ловит мутацию (шаг 8 перезаписал SVG на placeholder) | 1534 |
| 10 | Observer вызывает `renderPlantUML()` → **цикл с шага 4** | 1535 |

### Почему работает при возврате с другой заметки (только localhost)

`renderedPlantUML` уже заполнен в React state → `renderMarkdown()` сразу подставляет SVG из стейта (строка 2585) → нет мутаций → нет цикла.

На сервере при навигации стейт может сбрасываться (возможно, другой способ маршрутизации или SSR).

### Предлагаемые варианты исправления

#### Вариант A: Убрать MutationObserver (рекомендуемый)

```diff
- observer = new MutationObserver(() => {
-   if (isMounted) renderPlantUML();
- });
  renderPlantUML();
- if (previewRef.current) {
-   observer.observe(previewRef.current, {
-     childList: true, subtree: true
-   });
- }
```

#### Вариант B: Не писать в DOM напрямую

```diff
  if (res.ok) {
    const svg = await res.text();
    newRendered[rawCode] = svg;
-   el.innerHTML = svg;
-   el.setAttribute('data-processed', 'true');
  }
```

#### Вариант C: Флаг подавления Observer

```diff
+ let suppressObserver = false;
  const renderPlantUML = async () => {
+   suppressObserver = true;
    // ... existing logic ...
+   suppressObserver = false;
  };
  observer = new MutationObserver(() => {
-   if (isMounted) renderPlantUML();
+   if (isMounted && !suppressObserver) renderPlantUML();
  });
```

---

## Затронутые строки

- `Editor.tsx:1433–1552` — useEffect с PlantUML рендерингом
- `Editor.tsx:2567–2642` — renderMarkdown() генерация placeholder-ов
- `Editor.tsx:590` — стейт `renderedPlantUML`

## Окружение

- PlantUML JAR: `plantuml-1.2024.7.jar` (21 МБ, `server/vendor/`)
- Рендеринг: локальный Java-процесс (Priority 1 в `plantuml.js`)
- SVG-кэш: работает корректно (`server/cache/plantuml/`)
- Бэкенд: без ошибок (кроме зависания на невалидном mindmap-блоке)
