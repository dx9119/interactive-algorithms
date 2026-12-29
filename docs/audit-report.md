# Аудит проекта Interactive Algorithms

> Ветка: `research/unified-design-and-audit`  
> Дата: 29 декабря 2026

---

## 1. Дизайн: текущее состояние

### 1.1. Цветовая схема (Dark / Light / разнородные)

Страницы **не согласованы** — три разные палитры и набор «самодельных» тёмных тем:

| Тип | Страницы | Кол-во |
|-----|----------|--------|
| **DARK (каноническая)** — `#0b0e14` / `#0b0f17` | index, binary-search, sorting-algorithms-java | 3 |
| **DARK (другая палитра)** | chess-piece-moves, circular-queue, dp-maximization, lcs-visualization, matrix-traversal-22-methods, nested-loops-vs-recursion, preorder-analysis, trapping-rain-water | 8 |
| **LIGHT** | graphs-matrices, heap-mechanics, permutations-combinations-monte-carlo, stack-free-slots, stack, trie, walker-flags, tree-traversal-stack-recursion | 8 |
| **Другие тёмные** | matrix-fill-symmetry (`#1a202c`), morris-traversal (`#1e1e1e`), recursion-call-stack (`#121212`), sliding-window-binary-search (`#1a202c`), two-pointers-symmetry (`#1a202c`) | 5 |
| **LIGHT (другой)** | sliding-window (`#eee`) | 1 |

**Вывод:** 11 страниц тёмные, 9 светлые, 5 — каждая со своим «тёмным» оттенком. Нет единого `--bg`, `--text`, `--accent`.

### 1.2. Шрифты

| Шрифт | Страницы |
|-------|----------|
| `'Segoe UI', Tahoma, ...` (системный) | graphs-matrices, heap-mechanics, matrix-fill-symmetry, morris-traversal, recursion-call-stack, sliding-window-binary-search, stack, stack-free-slots, trie, two-pointers-symmetry, chess-piece-moves |
| `'Inter'` (из fonts.css) | index, binary-search, dp-maximization, nested-loops-vs-recursion, preorder-analysis, sorting-algorithms-java |
| `system-ui` | circular-queue, lcs-visualization, trapping-rain-water |
| `Arial` | sliding-window, walker-flags |
| `-apple-system` | matrix-traversal-22-methods, permutations-combinations-monte-carlo |

**Вывод:** `fonts.css` (Inter + JetBrains Mono + Fira Code) подключён только на 6 страницах. Остальные 18 — на системных шрифтах или Arial.

### 1.3. Tailwind CSS

Подключён только на 5 страницах: binary-search, dp-maximization, nested-loops-vs-recursion, preorder-analysis, sorting-algorithms-java.  
Остальные 19 — чистый инлайн-CSS без фреймворка.

### 1.4. Структура и навигация

| Проблема | Детали |
|----------|--------|
| **Нет ссылки на index.html** | Ни одна страница не имеет кнопки «← Каталог» или ссылки на главную. Пользователь «заперт» на странице. |
| **Нет единого хедера/футера** | Каждая страница самодостаточна — нет общего header, footer, breadcrumbs. |
| **Sidebar только у 2 страниц** | `stack.html` и `matrix-traversal-22-methods.html` — с боковой панелью; остальные — без неё. |
| **Разные паттерны интерактивности** | Кнопки «шаг назад/вперёд» есть почти везде, но реализация и стиль кнопок разные. |

### 1.5. Адаптивность

Только 8 из 24 страниц имеют `@media` запросы. Большинство не адаптированы под мобильные устройства.

---

## 2. Рекомендации по унификации

### 2.1. Предлагаемая базовая тема (Dark, как в index.html)

Канонические переменные из `index.html`:

```css
:root {
  color-scheme: dark;
  --bg: #0b0e14;
  --surface: #11161f;
  --surface-2: #161c28;
  --border: #242d3d;
  --text: #e2e8f0;
  --muted: #94a3b8;
  --accent: #3b82f6;
  --accent-2: #38bdf8;
  --radius: 14px;
}
```

### 2.2. План унификации

1. **Создать `assets/css/base.css`** — общие переменные, сброс, типографика, хедер/футер, кнопки.
2. **Подключить `fonts.css` + `base.css`** на всех страницах.
3. **Добавить навигацию** —统一ю кнопку «← Каталог» в левый верхний угол каждой страницы.
4. **Выбрать один подход к стилю:**
   - Вариант A: Tailwind (уже подключён на 5 страницах) — мигрировать остальные.
   - Вариант B: Кастомный `base.css` + переменные — убрать Tailwind.
   - **Рекомендация:** Вариант A (Tailwind) — уже есть в проекте, мощнее для компонентов.
5. **Адаптивность** — добавить `@media` на все страницы (mobile-first).
6. **Единый паттерн контролов** — кнопки Play/Next/Prev/Reset в одном стиле.

---

## 3. Проверка алгоритмической корректности

### 3.1. `matrix-traversal-22-methods.html` — ✅ Корректно

- **Полный обход, for-each, while** — стандартные, верные.
- **Спираль** — корректная реализация с проверками `top <= bottom` и `left <= right`.
- **Змейка** — чётные строки →, нечётные ←, верно.
- **Диагонали** — обход по `d = i + j`, верно.
- **BFS** — верно: `dist[u] = -1` при добавлении в очередь (не при извлечении).
- **DFS итеративный** — ⚠️ **Маленькая неточность:** в JS-коде (визуализация) вершина помечается `vis[v] = true` при `pop()`, а в Java-коде (показанном пользователю) — при `push()`. Это два допустимых подхода, но они дают разный порядок обхода. Для учебного материала лучше единообразие.
- **DFS рекурсивный** — корректно.
- **Транспонирование** — верно (для квадратной матрицы).
- **Поворот на 90°** — корректная формула `matrix[i][j] → matrix[j][n-1-i]`.
- **Два указателя** — верно.
- **Ранний выход с меткой** — верно.
- **Stream API** — корректный пример.

**Итого: 1 потенциальная неточность** (DFS iterативный — расхождение между viz и кодом).

### 3.2. `sliding-window.html` — ✅ Корректно

- Алгоритм скользящего окна с фиксированным `k=3` реализован верно.
- Условие `i >= k` для удаления — стандартный паттерн.
- Логирование понятное.

### 3.3. `stack.html` — ✅ Корректно

- Теоретический материал (LIFO, операции push/pop/peek) — верный.
- Java-код стандартный (`Stack`, `ArrayDeque`, `LinkedList`).

### 3.4. Остальные страницы — требуется детальный review

Полный review кода всех 24 страниц по алгоритмам требует отдельного прохода. Предварительная оценка по названию и структуре:

| Страница | Статус | Комментарий |
|----------|--------|-------------|
| binary-search.html | ✅ Вероятно OK | Классический алгоритм, хорошо проработан |
| sliding-window-binary-search.html | ✅ Вероятно OK | Два режима, детальный разбор |
| two-pointers-symmetry.html | ✅ Вероятно OK | Простой алгоритм |
| trapping-rain-water.html | ⚠️ Требует review | Сложный алгоритм |
| stack-free-slots.html | ✅ Вероятно OK | Стандартная задача |
| circular-queue.html | ✅ Вероятно OK | Стандартная структура |
| recursion-call-stack.html | ✅ Вероятно OK | Визуализация концепции |
| nested-loops-vs-recursion.html | ✅ Вероятно OK | Ментальная модель |
| tree-traversal-stack-recursion.html | ✅ Вероятно OK | Стандартные обходы |
| preorder-analysis.html | ✅ Вероятно OK | Детальный разбор |
| walker-flags.html | ⚠️ Требует review | Нетривиальный state machine |
| morris-traversal.html | ⚠️ Требует review | Сложный алгоритм |
| trie.html | ✅ Вероятно OK | Стандартная структура |
| graphs-matrices.html | ✅ Вероятно OK | Базовые концепции |
| lcs-visualization.html | ✅ Вероятно OK | Классический DP |
| dp-maximization.html | ⚠️ Требует review | Сложный DP + мемоизация |
| sorting-algorithms-java.html | ⚠️ Требует review | Много сортировок |
| heap-mechanics.html | ✅ Вероятно OK | Стандартная структура |
| matrix-fill-symmetry.html | ✅ Вероятно OK | Простые операции |
| chess-piece-moves.html | ✅ Вероятно OK | Простые ходы |
| permutations-combinations-monte-carlo.html | ⚠️ Требует review | Математика + симуляция |

---

## 4. Приоритетный план действий

### Этап 1: Инфраструктура (высокий приоритет)
1. Создать `assets/css/base.css` с общими переменными и компонентами.
2. Добавить навигацию «← Каталог» на все страницы.
3. Подключить `fonts.css` ко всем страницам.

### Этап 2: Унификация дизайна (средний приоритет)
4. Перевести все страницы на единую тёмную тему.
5. Привести кнопки и контролы к единому стилю.
6. Добавить адаптивность.

### Этап 3: Аудит алгоритмов (средний приоритет)
7. Детальный review страниц с пометкой ⚠️.
8. Исправить найденные неточности.

### Этап 4: Полировка (низкий приоритет)
9. Единый footer с копирайтом и ссылками.
10. Open Graph / meta теги.
11. Favicon.