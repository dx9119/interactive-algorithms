# Аудит проекта Interactive Algorithms

> Ветка: `research/unified-design-and-audit`  
> Дата: 29 декабря 2026  
> Ревизия проверки: 29 декабря 2026 — уточнены счётчики и классификация, дополнен алгоритмический аудит, найдены дефекты в интерактиве и текстах.

## 0. Объём и методика

В репозитории 25 HTML-файлов: 24 контентные страницы и `index.html`. Ниже, если не указано иное, «страницы» — это 24 контентные страницы, а «файлы» — все 25 HTML-файлов вместе с каталогом.

Проверка включала:

- статический разбор HTML, CSS, JavaScript, ссылок и метаданных всех 25 файлов;
- запуск страниц в jsdom с прокликиванием кнопок шагов, сброса и переключателей — для поиска JS-ошибок;
- программный прогон всех 12 JS-генераторов сортировок с проверкой, что итоговый массив отсортирован;
- проверку итоговых последовательностей обходов (Morris, WalkerFlags, preorder, обходы дерева) и результатов DP;
- сверку заявленных в предыдущей версии отчёта счётчиков состава проекта.

---

## 1. Дизайн: текущее состояние

### 1.1. Цветовая схема (Dark / Light / разнородные)

Страницы **не согласованы** — несколько разных палитр и набор «самодельных» тёмных тем:

| Тип | Страницы | Кол-во |
|-----|----------|--------|
| **DARK (каноническая)** — `#0b0e14` / `#0b0f17` | index, binary-search, sorting-algorithms-java | 3 |
| **DARK (другая палитра)** | chess-piece-moves, circular-queue, dp-maximization, lcs-visualization, matrix-traversal-22-methods, nested-loops-vs-recursion, preorder-analysis, trapping-rain-water | 8 |
| **Другие тёмные** | matrix-fill-symmetry (`#1a202c`), morris-traversal (`#1e1e1e`), recursion-call-stack (`#121212`), sliding-window-binary-search (`#1a202c`), two-pointers-symmetry (`#1a202c`) | 5 |
| **LIGHT** | graphs-matrices, heap-mechanics, permutations-combinations-monte-carlo, stack-free-slots, stack, trie, walker-flags, tree-traversal-stack-recursion | 8 |
| **LIGHT (белый фон по умолчанию)** | sliding-window (фон не задан; `#eee` — только фон `<code>`) | 1 |

**Вывод:** всего 25 файлов, из них **16 тёмных** (3 канонических + 8 «других тёмных» + 5 индивидуальных) и **9 светлых**. Нет единых переменных `--bg`, `--text`, `--accent`.

### 1.2. Шрифты

| Шрифт (первое семейство в `font-family`) | Страницы | Кол-во |
|-------|----------|--------|
| `'Segoe UI', Tahoma, ...` | graphs-matrices, heap-mechanics, matrix-fill-symmetry, morris-traversal, recursion-call-stack, sliding-window-binary-search, stack, stack-free-slots, tree-traversal-stack-recursion, trie, two-pointers-symmetry | 11 |
| `'Inter'` (из `fonts.css`) | index, binary-search, dp-maximization, nested-loops-vs-recursion, preorder-analysis, sorting-algorithms-java | 6 |
| `system-ui` | circular-queue, lcs-visualization, trapping-rain-water | 3 |
| `Arial` | sliding-window, walker-flags | 2 |
| `-apple-system` | chess-piece-moves, matrix-traversal-22-methods, permutations-combinations-monte-carlo | 3 |

У `chess-piece-moves` первым стоит `-apple-system`, хотя в стеке далее есть `Segoe UI`; здесь классификация выполнена по первому семейству, как и у остальных страниц.

**Вывод:** `fonts.css` (Inter + JetBrains Mono + Fira Code) подключён на **6 файлах** (index + 5 страниц: binary-search, dp-maximization, nested-loops-vs-recursion, preorder-analysis, sorting-algorithms-java). На **19 страницах** его нет — это 19 из 24 контентных страниц, или 19 из 25 файлов.

### 1.3. Tailwind CSS

Подключён на 5 страницах: binary-search, dp-maximization, nested-loops-vs-recursion, preorder-analysis, sorting-algorithms-java.  
На остальных 19 контентных страницах и на `index.html` — собственный CSS (всего 20 из 25 файлов без Tailwind).

Важно: это не общий Tailwind-проект, а **пять отдельных заранее собранных CSS-файлов** (`assets/css/tailwind-*.css`). `package.json`, конфигурации Tailwind и сборочного конвейера в репозитории нет.

### 1.4. Структура и навигация

| Проблема | Детали |
|----------|--------|
| **Нет ссылки на index.html** | `index.html` ссылается на все 24 страницы, но ни одна страница не имеет кнопки «← Каталог» или ссылки на каталог. Пользователь «заперт» на странице. |
| **Нет единого хедера/футера** | 9 контентных страниц имеют собственный `<header>` (binary-search, circular-queue, dp-maximization, graphs-matrices, heap-mechanics, permutations-combinations-monte-carlo, preorder-analysis, sorting-algorithms-java, trie), но общего компонента нет. `<footer>` есть только у `index.html`. |
| **Sidebar только у 2 страниц** | `stack.html` (вкладки) и `matrix-traversal-22-methods.html` (навигация по методам) — с боковой панелью; остальные — без неё. |
| **Разные паттерны интерактивности** | Кнопки «шаг назад/вперёд» есть почти везде, но реализация и стиль кнопок разные. |

### 1.5. Адаптивность

Встроенные `@media` есть у **9 из 24 контентных страниц** (10 из 25 файлов, включая index):

- `max-width` — circular-queue, lcs-visualization, matrix-fill-symmetry, matrix-traversal-22-methods, morris-traversal, permutations-combinations-monte-carlo, preorder-analysis, trapping-rain-water;
- `min-width` — stack-free-slots.

У `preorder-analysis.html` медиа-запрос меняет только размер узла дерева, а не сетку страницы.

Это подсчёт только встроенных `@media`. Ещё 5 Tailwind-страниц (binary-search, dp-maximization, nested-loops-vs-recursion, preorder-analysis, sorting-algorithms-java) используют responsive-классы `sm:`/`md:`/`lg:`, а соответствующие медиа-запросы находятся в `assets/css/tailwind-*.css`. Поэтому «в HTML нет `@media`» не означает «страница не адаптирована»: проверять на ширине 390 px нужно все страницы, а 11 страниц без встроенных `@media` и без Tailwind (chess-piece-moves, graphs-matrices, heap-mechanics, recursion-call-stack, sliding-window-binary-search, sliding-window, stack, tree-traversal-stack-recursion, trie, two-pointers-symmetry, walker-flags) требуют отдельной адаптивной доработки.

Кроме того, у **4 страниц вообще нет `meta name="viewport"`**: chess-piece-moves, permutations-combinations-monte-carlo, recursion-call-stack, sliding-window. Поэтому считать адаптивность покрытой нельзя.

### 1.6. Метаданные и доступность

| Проверка | Результат |
|----------|-----------|
| `meta name="description"` | есть только у `index.html`; у всех 24 контентных страниц отсутствует |
| favicon | отсутствует на всех 25 файлах |
| `lang="ru"`, `<title>`, charset | есть на всех страницах |
| `meta viewport` | отсутствует на 4 страницах (см. 1.5) |
| внешние CDN / сетевые запросы | отсутствуют; шрифты и CSS лежат локально |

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
3. **Добавить навигацию** — единую кнопку «← Каталог» в левом верхнем углу каждой страницы.
4. **Выбрать один подход к стилю:**
   - Вариант A: Tailwind. Потребует добавить сборочный конвейер (`package.json`, конфиг, команду сборки) — 5 уже существующих `tailwind-*.css` не дают общей конфигурации.
   - Вариант B: Кастомный `base.css` + переменные — ближе к заявленному в README формату «без сборки и сервера».
   - **Рекомендация: Вариант B.** Иначе проект начнёт зависеть от сборки, которую сейчас сознательно не использует. При выборе A сначала нужно определить, где будет собираться CSS.
5. **Адаптивность** — добавить `viewport` на 4 страницы и `@media` на остальные (mobile-first).
6. **Единый паттерн контролов** — кнопки Play/Next/Prev/Reset в одном стиле.

---

## 3. Проверка алгоритмической корректности

### 3.1. `matrix-traversal-22-methods.html` — ✅ корректно, одна неточность

- **Полный обход, for-each, while** — стандартные, верные.
- **Спираль** — корректная реализация с проверками `top <= bottom` и `left <= right`.
- **Змейка** — чётные строки →, нечётные ←, верно.
- **Диагонали** — обход по `d = i + j`, верно.
- **BFS** — верно: `dist[u] = -1` при добавлении в очередь (не при извлечении).
- **DFS итеративный** — ⚠️ **неточность:** в JS-коде вершина помечается `vis[v] = true` при `pop()`, а в Java-коде — при `push()`. Это два допустимых подхода, но они дают разный порядок обхода. Для учебного материала лучше единообразие.
- **DFS рекурсивный** — корректно.
- **Транспонирование** — верно для квадратной матрицы; в описании это не оговорено (для поворота оговорка есть).
- **Поворот на 90°** — корректная формула `matrix[i][j] → matrix[j][n-1-i]`.
- **Два указателя** — верно.
- **Ранний выход с меткой** — верно.
- **Stream API** — корректный пример.

**Итого:** 1 содержательное расхождение (DFS итеративный) и 1 неоговорённое ограничение (транспонирование только для квадратной матрицы).

### 3.2. `sliding-window.html` — ✅ корректно, одна текстовая неточность

- Алгоритм скользящего окна с фиксированным `k=3` реализован верно.
- Условие `i >= k` для удаления — стандартный паттерн.
- Логирование понятное.
- ⚠️ В шапке написано «Целевой размер достигается при `k - 1 = 2`». На самом деле при `i = 2` размер окна становится **3**; 2 — это последний индекс окна. Также страница не вычисляет сумму/результат, а только показывает границы окна.

### 3.3. `stack.html` — ✅ корректно; уточнение к прошлой версии отчёта

- Теоретический материал (LIFO, операции push/pop/peek) — верный.
- Java-код (`ArrayDeque`, пример LeetCode) стандартный.
- **Уточнение:** утверждение прошлой версии отчёта «Java-код стандартный (`Stack`, `ArrayDeque`, `LinkedList`)» неточно. Страница не содержит примера `LinkedList` (только словесное описание связного списка), а класс `java.util.Stack` на ней прямо рекомендуется не использовать в новом коде.
- **Кросс-страничное несоответствие:** несмотря на эту рекомендацию, `tree-traversal-stack-recursion.html` и `sorting-algorithms-java.html` (quick_iter) используют `java.util.Stack`. Стоит заменить на `ArrayDeque` или явно пояснить, что это учебный пример.

### 3.4. Остальные страницы

Таблица ниже — результат проверки, а не предварительная оценка. Для каждой страницы проверены код, визуализация и поведение кнопок; найденные дефекты вынесены в колонку замечаний.

| Страница | Статус | Проверено / замечания |
|----------|--------|------------------------|
| binary-search.html | ✅ | Итеративная и рекурсивная реализации и пошаговый трек согласованы; переключатели и reset работают. |
| sliding-window-binary-search.html | ✅ | Скользящее окно: для `[2,1,5,1,3]`, `k=3` итог `maxSum=9`. Бинарная ветка соответствует коду, reset работает. |
| two-pointers-symmetry.html | ⚠️ | Алгоритм и шаги верны, но кнопка «Сброс» вызывает отсутствующую `resetAnimation()` (есть `resetUI()`), поэтому выдаёт `ReferenceError`. |
| trapping-rain-water.html | ✅ | Алгоритм двух указателей и входные проверки корректны; для `[0,2,0,4,1,2,1,1,0,2]` итог `water=7`. |
| stack-free-slots.html | ⚠️ | Основная жадная логика верна, но не проверяется, что для открывающей скобки из алфавита `w` есть парная закрывающая. Пример: `n=4`, `w="([]"`, `s=""` — после `((` страница сообщает об ошибке, хотя валидное решение `[[]]` существует. |
| circular-queue.html | ✅ | `enqueue/dequeue`, `size/head/tail`, модульная арифметика, песочница и защита от переполнения/опустошения корректны. |
| recursion-call-stack.html | ✅ | `factorial(5)=120`; порядок кадров и возвраты верны. Нет `viewport`. |
| nested-loops-vs-recursion.html | ⚠️ | Код и число вызовов `3×3` / `6²` верны. В визуализации дерева нет корневого вызова `dfs(0)`, а отображаемые уровни подписаны на 1 меньше фактической глубины: узлы с `depth=1/2` выглядят как уровни 0/1. |
| tree-traversal-stack-recursion.html | ⚠️ | Вывод in-order корректен в обоих режимах (`50 100 150 200 300`). При этом **подсветка строк смещена**: для входа в `traverseRecursive` подсвечивается пустая строка 27 вместо 29, для `if (node == null)` — комментарий 28 вместо 30, для инициализации стека — `[47, 48]` вместо `[49, 50]`; сдвиг 2–3 строки. |
| preorder-analysis.html | ✅ | Preorder `1 2 4 5 3 6 7`; стек вызовов и возвраты согласованы. |
| walker-flags.html | ✅ | State machine даёт `50 100 150 200 400 500`; флаги согласованы, обход завершается корректно. |
| morris-traversal.html | ✅ | In-order `1..7`; временные нити ставятся и снимаются, дерево восстанавливается. |
| trie.html | ✅ | `insert/search/isEndOfWord`; примеры `apple`, `app`, `ca` обрабатываются верно. |
| graphs-matrices.html | ⚠️ | Матрицы, BFS, DFS и `isCompleteGraph` верны. В `Graph.addEdge` (шаг 6) списки для `v1`/`v2` не создаются: `adjList.get(v1).add(v2)` даст `NullPointerException`; нужен `computeIfAbsent`. |
| lcs-visualization.html | ✅ | LCS для `abcde` / `azce` = 3; таблица и сообщения согласованы. |
| dp-maximization.html | ✅ | `bestValue(0, 10) = 90` для исходного набора и `50` для `cache_demo`; `expectedResult` совпадает с фактическим результатом. |
| sorting-algorithms-java.html | ✅ | Все 12 JS-генераторов (bubble ×2, selection, insertion ×3, quick ×3, merge, heap ×2) возвращают отсортированный массив; проверены также пресеты и порог `quick_opt`. |
| heap-mechanics.html | ✅ | Формулы `2i+1`, `2i+2`, `(i-1)/2`, а также `siftUp`/`siftDown` корректны. |
| matrix-fill-symmetry.html | ✅ | Заполнение и проверки строк/столбцов верны; на демо-матрице — 2 ошибки строк и 1 ошибка столбца, как и в коде. |
| chess-piece-moves.html | ⚠️ | Геометрия ходов и фильтры верны, но есть ошибки в тексте: «Ладья не меняет цвет поля» неверно (ладья меняет цвет при каждом ходе; цвет сохраняет слон), а утверждение «шах — это дистанция 1» неверно (шах — нападение фигуры соперника на короля). Нет `viewport`. |
| permutations-combinations-monte-carlo.html | ⚠️ | Арифметика примеров верна (`30C4=27405`, `18C2·12C2=10098`, `P≈0,368`; `1−2380/4845≈0,509`). Но Java-код Monte Carlo не компилируется как есть: нет `import java.util.Random` и нет static-импорта `System.out` для `out`. Также: «00» не является двузначным числом, а дерево для `CAT` показывает 3 варианта из 6. |

---

## 4. Приоритетный план действий

### Этап 1: Исправление найденных дефектов (высокий приоритет)

1. `two-pointers-symmetry.html`: заменить вызов `resetAnimation()` на `resetUI()`.
2. `tree-traversal-stack-recursion.html`: исправить номера строк в `activeLines` (сдвиг +2/3).
3. `graphs-matrices.html`: в `addEdge` создавать списки через `computeIfAbsent`.
4. `chess-piece-moves.html`: исправить утверждения про цвет ладьи и про «шах = дистанция 1».
5. `permutations-combinations-monte-carlo.html`: добавить импорты в Java-пример, уточнить «00» и полноту дерева `CAT`.
6. `stack-free-slots.html`: проверять наличие парной закрывающей в `w` либо явно ограничить/задокументировать допустимый алфавит.
7. Добавить `meta viewport` на 4 страницы: chess-piece-moves, permutations-combinations-monte-carlo, recursion-call-stack, sliding-window.
8. Исправить мелкие текстовые неточности: `sliding-window.html` (размер окна при `i=2`), `nested-loops-vs-recursion.html` (уровни дерева вызовов).

### Этап 2: Инфраструктура (высокий приоритет)

9. Создать `assets/css/base.css` с общими переменными и компонентами.
10. Добавить навигацию «← Каталог» на все страницы.
11. Подключить `fonts.css` + `base.css` ко всем страницам.
12. Привести кнопки и контролы к единому стилю.

### Этап 3: Унификация дизайна (средний приоритет)

13. Перевести все страницы на единую тёмную тему.
14. Добавить адаптивность и общий хедер/футер.
15. Добавить `meta description`, favicon и Open Graph-теги.

### Этап 4: Полировка (низкий приоритет)

16. Убрать `java.util.Stack` из учебных примеров дерева и быстрой сортировки либо явно объяснить его использование.
17. Прогнать повторный smoke-тест всех 25 страниц (шаги, сброс, переключатели режимов).
18. Проверить страницы на мобильной ширине после внесения адаптивности.

---

## 5. Нормализация: исполнимый план

Это пошаговое ТЗ для исполнителя (человека или ИИ), который не знает истории проекта. Пункт считается выполненным только при выполнении условия «Готово, когда». Если условие не выполнено — страница/этап не приняты.

### 5.1. Цель и решения по умолчанию

Цель: превратить 25 разрозненных HTML-файлов в один статический сайт с единой навигацией, типографикой, цветовыми токенами, адаптивностью и предсказуемым качеством.

Решения владельца получены (раздел 6) и зафиксированы ниже:

| Код | Решение | Утверждённое значение |
|-----|---------|----------------------|
| Q1 | Целевая тема | Единая тёмная тема на основе токенов `index.html` |
| Q2 | Сборка и Tailwind | Сборка не вводится. 5 Tailwind-страниц (binary-search, dp-maximization, nested-loops-vs-recursion, preorder-analysis, sorting-algorithms-java) на этапе 2 переводятся на `base.css`/локальные стили без сборки |
| Q3 | Глубина визуальной нормализации | Поэтапно: этап 1 — обязательный контур (дефекты, `base.css`, навигация, адаптивность, метаданные, T3-страницы в тёмную); этап 2 — полный перевод T2-палитр и 5 Tailwind-страниц |
| Q4 | Навигация | Минимальная кнопка «← Каталог» в HTML (без JS) |
| Q5 | Структура файлов | Плоская: все HTML остаются в корне |
| Q6 | Объём дефектов | A1–A10 включены; A8 можно закрыть как полной перерисовкой дерева, так и явным пояснением |

### 5.2. Обязательные инварианты

1. Сайт остаётся полностью статическим: открывается напрямую через `file://`, без сервера, сборки и сетевых запросов.
2. HTML-файлы не переименовываются и не переносятся из корня без отдельного решения.
3. Нельзя подключать CDN, Google Fonts, внешние иконки и внешние изображения.
4. Нельзя менять алгоритмическую логику JS, кроме правок, перечисленных в 5.4. Визуальные работы не должны менять расчёты.
5. `assets/css/base.css` — единственный источник цветовых токенов и общих компонентов. Страничные `<style>` используют эти токены и свои семантические цвета визуализаций.
6. Не использовать `!important` для победы над стилями страницы. Если без него не получается — остановиться и описать конфликт, а не маскировать его.
7. Не удалять существующие возможности страниц: историю шагов, таймеры, клавиатурное управление, песочницы, выбор наборов данных.
8. Каждая изменённая страница проверяется в браузере: открыть, прокликать шаги до конца, нажать «Назад», «Сброс», проверить консоль.
9. Один коммит — один путь (5.4, 5.5, 5.6, 5.7, 5.8, 5.9, 5.10), чтобы изменения можно было откатить независимо.

### 5.3. Порядок выполнения

**Этап 1 — обязательный контур:**

1. Выполнить путь 1 — исправить дефекты (5.4), включая A8 и A10.
2. Выполнить путь 2 — создать общий стилевой слой (5.5).
3. Выполнить путь 3 — добавить навигацию (5.6).
4. Выполнить путь 4 только в части T3 — перевести светлые страницы в тёмную тему (5.7.1–5.7.2).
5. Выполнить путь 5 — адаптивность и метаданные (5.8).
6. Прогнать проверки из 5.9.

**Этап 2 — полная унификация (после приёмки этапа 1):**

7. Выполнить 5.7.3 — перевести T2-палитры на токены.
8. Выполнить 5.7.4 — перевести 5 Tailwind-страниц на `base.css`/локальные стили без сборки.
9. Повторить проверки 5.9 и сверить итог с 5.10–5.11.

### 5.4. Путь 1 — исправить найденные дефекты

#### A1. `two-pointers-symmetry.html` — неработающая кнопка «Сброс»

- Найти `onclick="resetAnimation()"` и заменить на `onclick="resetUI()"` (функция `resetUI` уже есть, `resetAnimation` — нет).
- Готово, когда: после 2–3 шагов «Вперёд ▶» кнопка «Сброс» возвращает страницу к начальному состоянию, а в консоли нет `ReferenceError`.

#### A2. `tree-traversal-stack-recursion.html` — сдвиг подсветки строк

`activeLines` в этом файле — это **номера строк с 1**, а не индексы массива. В `generateRecursiveSteps()` и `generateStackSteps()` заменить все вхождения:

| Функция | Было | Стало |
|---------|------|-------|
| `generateRecursiveSteps` | `[27]` | `[29]` |
| `generateRecursiveSteps` | `[28]` | `[30]` |
| `generateRecursiveSteps` | `[30]` | `[32]` |
| `generateRecursiveSteps` | `[31]` | `[33]` |
| `generateRecursiveSteps` | `[32]` | `[34]` |
| `generateRecursiveSteps` | `[33]` | `[35]` |
| `generateStackSteps` | `[37]` | `[38]` |
| `generateStackSteps` | `[47, 48]` | `[49, 50]` |
| `generateStackSteps` | `[50]` | `[52]` |
| `generateStackSteps` | `[51, 52]` | `[53]` |
| `generateStackSteps` | `[54]` | `[56]` |
| `generateStackSteps` | `[55]` | `[57]` |
| `generateStackSteps` | `[56, 57, 58]` | `[58, 59, 60, 61]` |
| `generateStackSteps` | `[58]` | `[59]` |
| `generateStackSteps` | `[59]` | `[60]` |
| `generateStackSteps` | `[60]` | `[61]` |

`[63]` в `generateStackSteps` оставить как есть (это конец цикла `while`).  
Готово, когда: первый рекурсивный шаг подсвечивает строку 29 (`public void traverseRecursive`), проверка `if (node == null)` — строку 30, а инициализация стека — строки 49–50.

**Не выполнять замены из таблицы последовательным `sed`/find-replace по всему файлу:** например, `[28] → [30]`, а затем `[30] → [32]` испортят уже заменённое значение. Правьте каждый вызов `pushStep([...])` вручную или делайте замену за один проход по словарю «старый номер → новый номер».

**Важно:** A9 меняет тип коллекции, но не должен менять количество строк в `javaCodeLines`. Если появятся/удалятся строки кода, A2 нужно пересчитать заново.

#### A3. `graphs-matrices.html` — `NullPointerException` в `Graph.addEdge`

Заменить тело `addEdge` на:

```java
public void addEdge(int v1, int v2) {
    adjList.computeIfAbsent(v1, k -> new ArrayList<>()).add(v2);
    adjList.computeIfAbsent(v2, k -> new ArrayList<>()).add(v1);
}
```

Если класс показывается как самостоятельный, добавить ему обычные импорты `java.util.*` (в текущем фрагменте они не показаны).  
Готово, когда: первый же вызов `addEdge` на новом `Graph` не бросает NPE; в описании шага 6 нет старого кода с `adjList.get(v1).add(v2)`.

#### A4. `chess-piece-moves.html` — исправить неверные утверждения

- Заменить текст «Ладья не меняет цвет поля: она остаётся на клетках одного цвета всю партию.» на: «Ладья при каждом ходе переходит на клетку другого цвета; постоянный цвет сохраняет слон.»
- Заменить оба утверждения вида «шах — это „дистанция 1“ до короля противника» на: «Шах — это нападение фигуры соперника на короля; король контролирует только соседние клетки.»

Готово, когда: старых формулировок нет ни в `.html`, ни в JS-шаблонах страницы; остальные утверждения про геометрию ходов не изменены.

#### A5. `permutations-combinations-monte-carlo.html` — компиляция примера и неполное дерево

1. В Java-пример Monte Carlo добавить:

```java
import java.util.Random;
import static java.lang.System.out;
```

2. «двузначные числа (включая 00)» заменить на «двухзначные коды (включая 00)» — 00 не является двузначным числом.
3. Дерево для `CAT` должно содержать все 6 перестановок: `CAT`, `CTA`, `ACT`, `ATC`, `TCA`, `TAC` (сейчас показаны только 3).

Готово, когда: Java-код компилируется при вставке в IDE, текст «00» не назван двузначным числом, дерево визуально содержит 6 вариантов.

#### A6. `stack-free-slots.html` — не выбирать открывающую скобку без пары в алфавите

Добавить рядом с `getPair` обратный словарь:

```js
const CLOSING = { '(': ')', '[': ']', '{': '}' };
```

В цикле подбора (ветка `if (isOpening(c))`) перед расчётом `futureDebt` добавить:

```js
const closing = CLOSING[c];
if (!w.includes(closing)) {
  log(`— <span class="log-error">Пропускаем '${c}': в алфавите w нет парной '${closing}'.</span>`);
  continue;
}
```

Дополнительно после разбора стартовой строки `s` проверить, что для каждой оставшейся в стеке открывающей в `w` есть парная закрывающая:

```js
const badOpening = stack.find(ch => !w.includes(CLOSING[ch]));
if (badOpening) {
  log(`ОШИБКА: в алфавите w нет закрывающей для '${badOpening}'.`, 'log-error');
  btnNext.disabled = true;
  return;
}
```

Готово, когда: при `n=4`, `w="([]"`, `s=""` страница не останавливается на `((`, а находит `[[]]`; при обычных `w="()[]"` сценарии не изменились.

#### A7. `sliding-window.html` — текст о размере окна

Заменить «Целевой размер достигается при `k - 1 = 2`» на «Окно впервые достигает размера `k = 3` при `i = k - 1 = 2`».  
Готово, когда: текст и логика (условие `i >= k - 1`) совпадают.

#### A8. `nested-loops-vs-recursion.html` — уровни дерева вызовов (низкий приоритет)

По Q6 A8 входит в объём; допускается минимальный вариант с пояснением.

Есть два допустимых способа закрыть замечание:

1. **Полный:** добавить корневой узел `dfs(0)`, пересчитать `yOffsets`, рёбра и подписи уровней; тогда `depth=0` — корень, `depth=1` — ветви, `depth=2` — листья.
2. **Минимальный:** не менять схему, но добавить под деревом пояснение: «Показаны два нижних уровня вызовов; корневой `dfs(0)` не отрисован, уровни сдвинуты на 1».

Готово, когда: либо визуализация и лог согласованы, либо на странице явно написано, что схема упрощена.

#### A9. `java.util.Stack` — согласовать с рекомендацией `stack.html`

- В `tree-traversal-stack-recursion.html`: в массиве `javaCodeLines` заменить `import java.util.Stack;` на `import java.util.ArrayDeque;`, а `Stack<StackItem> stack = new Stack<>();` на `ArrayDeque<StackItem> stack = new ArrayDeque<>();`. В поясняющем тексте заменить «коллекция Stack» на «коллекция ArrayDeque».
- В `sorting-algorithms-java.html` (вариант `quick_iter`): заменить `Stack<Integer> stack = new Stack<>();` на `ArrayDeque<Integer> stack = new ArrayDeque<>();`; в описании кода указать импорт `java.util.ArrayDeque`.

Готово, когда: в этих примерах больше не встречается `java.util.Stack`/`Stack<...>`; количество строк в `tree-traversal` не изменилось (A2 не сломан).

#### A10. `matrix-traversal-22-methods.html` — согласовать итеративный DFS

В Java-примере итеративного DFS заменить пометку при `push` на пометку при `pop` и обход соседей в обратном порядке, чтобы порядок совпадал с JS-визуализацией:

```java
int n = matrix.length;
boolean[] visited = new boolean[n];
Deque<Integer> stack = new ArrayDeque<>();
stack.push(start);
while (!stack.isEmpty()) {
    int v = stack.pop();
    if (visited[v]) continue;
    visited[v] = true;
    for (int u = n - 1; u >= 0; u--) {
        if (matrix[v][u] == 1 && !visited[u]) {
            stack.push(u);
        }
    }
}
```

JS-визуализацию не менять.  
Готово, когда: Java-код и JS-генератор `dfsIter` дают одинаковый порядок обхода на матрице примера.

### 5.5. Путь 2 — общий стилевой слой

#### 5.5.1. Создать `assets/css/base.css`

Создать файл со следующим содержимым (это база; страничные стили могут добавлять своё, но не должны переопределять токены новыми значениями):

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
  --font-sans: 'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: var(--font-sans);
  line-height: 1.55;
}

a { color: var(--accent-2); }
code, pre, kbd, samp { font-family: var(--font-mono); }
:focus-visible { outline: 2px solid var(--accent-2); outline-offset: 2px; }

.site-back {
  position: fixed;
  top: 12px;
  left: 12px;
  z-index: 10000;
  display: inline-flex;
  align-items: center;
  gap: .35em;
  padding: 8px 12px;
  border: 1px solid var(--border);
  border-radius: 999px;
  background: var(--surface);
  color: var(--text);
  font: 600 0.8rem/1 var(--font-sans);
  text-decoration: none;
  box-shadow: 0 4px 14px rgba(0, 0, 0, .28);
}
.site-back:hover { color: var(--accent-2); border-color: var(--accent); }
body:has(> .site-back) { box-sizing: border-box; padding-top: 56px; }
@media print { .site-back { display: none; } }
```

Не добавлять глобальный `* { ... }`-reset: страницы уже имеют собственные сбросы/размеры, и глобальный сброс может сломать вёрстку. Если нужна поддержка очень старых браузеров без `:has`, добавить на `<body>` класс `has-site-back` и продублировать правило как `body.has-site-back`.

#### 5.5.2. Подключить файлы

В `<head>` каждого HTML-файла (включая `index.html`) должен быть такой порядок:

```html
<link rel="stylesheet" href="assets/css/fonts.css">
<link rel="stylesheet" href="assets/css/base.css">
<!-- дальше идут существующие <style> и (если есть) tailwind-*.css -->
```

Не дублировать `fonts.css`/`base.css`, если ссылка уже есть. `base.css` подключается **до** страничного `<style>`, чтобы страница могла осознанно переопределять базовые правила.

В `index.html` удалить локальный блок `:root` с токенами: теперь их единственный источник — `base.css`. Собственные правила `body` (радиальные градиенты) в `index.html` оставить.

Готово, когда:

```bash
grep -L 'assets/css/fonts.css' *.html   # пусто
grep -L 'assets/css/base.css' *.html    # пусто
```

и на всех страницах при открытии через `file://` нет запросов к внешним ресурсам.

### 5.6. Путь 3 — навигация «← Каталог»

По решению Q4 используется минимальная HTML-кнопка без JS:

1. В каждом из 24 контентных файлов сразу после открывающего тега `<body ...>` (с сохранением его классов) вставить:

```html
<a class="site-back" href="index.html" aria-label="Вернуться в каталог">← Каталог</a>
```

2. В `index.html` эту ссылку **не** добавлять.
3. Если выбрана shared-JS-реализация, тот же элемент вставляется скриптом через `document.body.prepend(...)`; класс и стили остаются прежними. Скрипт подключать с `defer`.
4. Если выбрана shared-JS-реализация с полным хедером/футером, не смешивать её с inline-кнопкой: заменить решение целиком.

Готово, когда:

```bash
grep -L 'class="site-back"' *.html | grep -v '^index.html$'   # пусто
```

и кнопка не перекрывает контент (у `body` появляется верхний отступ из `base.css`), клик ведёт в `index.html`, `aria-label` присутствует.

### 5.7. Путь 4 — визуальная нормализация

#### 5.7.1. Классификация страниц

| Класс | Страницы | Что делать |
|-------|----------|------------|
| T1 — уже каноническая тёмная | binary-search, sorting-algorithms-java | Только проверить токены/шрифты/контраст; палитру не переписывать |
| T2 — тёмная, но другая палитра | chess-piece-moves, circular-queue, dp-maximization, lcs-visualization, matrix-fill-symmetry, matrix-traversal-22-methods, morris-traversal, nested-loops-vs-recursion, preorder-analysis, recursion-call-stack, sliding-window-binary-search, trapping-rain-water, two-pointers-symmetry | При полной нормализации заменить палитру на токены `base.css`; семантические цвета визуализаций сохранить |
| T3 — светлая | graphs-matrices, heap-mechanics, permutations-combinations-monte-carlo, sliding-window, stack-free-slots, stack, tree-traversal-stack-recursion, trie, walker-flags | Обязательно перевести в тёмную тему; иначе единая тёмная тема не достигнута |

`index.html` уже задаёт канон и в T2/T3 не входит. Класс T1 означает только «палитра уже каноническая» и не отменяет миграцию binary-search/sorting-algorithms-java с Tailwind на `base.css` (см. 5.7.4).

#### 5.7.2. T3: перевод светлых страниц в тёмную тему

Для страниц с явным `:root` заменить только «хромовые» переменные, сохранив семантические цвета:

| Страница(ы) | Было | Стало |
|-------------|------|-------|
| graphs-matrices, heap-mechanics, trie | `--bg-color` | `var(--bg)` |
| graphs-matrices, heap-mechanics, trie | `--text-color` | `var(--text)` |
| graphs-matrices, heap-mechanics, trie | `--accent-color` | `var(--accent)` |
| graphs-matrices, heap-mechanics, trie | `--border-color` | `var(--border)` |
| graphs-matrices, heap-mechanics, trie | `--code-bg` | `var(--surface-2)` |
| graphs-matrices, heap-mechanics, trie | `--code-text` | `var(--text)` |
| stack | `--bg-color` | `var(--bg)` |
| stack | `--text-color` | `var(--text)` |
| stack | `--primary-color` | `var(--accent)` |
| stack | `--sidebar-bg` | `var(--surface)` |
| stack | `--sidebar-hover` | `var(--surface-2)` |
| stack | `--code-bg` | `var(--surface-2)` |
| stack-free-slots | `--bg-color` | `var(--bg)` |
| stack-free-slots | `--panel-bg` | `var(--surface)` |
| stack-free-slots | `--text-main` | `var(--text)` |
| stack-free-slots | `--accent-blue` | `var(--accent)` |
| stack-free-slots | `--border-color` | `var(--border)` |
| permutations-combinations-monte-carlo | `--bg` | удалить объявление (сработает `base.css`) |
| permutations-combinations-monte-carlo | `--card` | `var(--surface)` |
| permutations-combinations-monte-carlo | `--text`, `--muted`, `--accent`, `--border` | удалить объявления |
| permutations-combinations-monte-carlo | `--accent2` | `var(--accent-2)` |
| permutations-combinations-monte-carlo | `--code-bg` | `var(--surface-2)` |
| permutations-combinations-monte-carlo | `--code-text` | `var(--text)` |
| permutations-combinations-monte-carlo | `--warn-bg`, `--ok-bg`, `--info-bg`, `--formula-bg` | заменить на тёмные полупрозрачные фоны (например, `rgba(245,158,11,.12)`, `rgba(34,197,94,.12)`, `rgba(56,189,248,.12)`, `rgba(168,85,247,.12)`) |

Для `walker-flags`, `tree-traversal-stack-recursion`, `sliding-window` (в них нет `:root`) заменить вручную:

- `body`: фон → `var(--bg)`, текст → `var(--text)`, шрифт → `var(--font-sans)`;
- белые панели/карточки/шапки (`.header`, `.state-box`, `.visual-panel`, `.node`, `.stack-item`, `#fff`/`white`) → `var(--surface)` или `var(--surface-2)`, границы → `var(--border)`;
- код-панели → `var(--surface-2)`, текст кода → `var(--text)`;
- кнопки → `var(--surface-2)`/`var(--accent)`, при необходимости — существующие семантические цвета (зелёный success, красный error) сохранить.

Известные светлые поверхности, которые обязательно должны быть заменены (даже если переменная уже исправлена):

- graphs-matrices / heap-mechanics / trie: `.qa-block` (`#f9f9fc`);
- stack: `.tip` (`#e8f8f5`), `.alert` (`#fce4e4`);
- stack-free-slots: `.edu-section` (`#e8f4f8`), `.edu-important` (`#fff3cd`), `.controls` (`#f8f9fa`);
- permutations-combinations-monte-carlo: `.tag.good`/`.tag.perm`/`.tag.comb`, полупрозрачные `--warn-bg`/`--ok-bg`/`--info-bg`/`--formula-bg` после замены;
- sliding-window: `.cell`, `.log-panel`, `code`.

Для всех T3-страниц после правки выполнить поиск светлых фонов:

```bash
grep -nEi 'background(-color)?:\s*(#fff|#ffffff|white|#f4f4f9|#f0f2f5|#f4f7f6|#f5f5f5|#f6f8fa|#eee)' *.html
```

И отдельно найти явно заданные тёмные цвета текста (`#333`, `#222`, `#2c3e50`, `#24292f` и подобные) и заменить их на `var(--text)`/`var(--muted)`, кроме случая, когда текст намеренно тёмный на светлом бейдже (тогда сам бейдж тоже надо перекрасить). Примеры: `h1,h2,h3 { color: #2c3e50 }` в `stack-free-slots` и `stack`, `.qa-block strong { color: #222 }` в `graphs-matrices`/`heap-mechanics`/`trie`.

Оставшиеся совпадения допустимы только для намеренных светлых элементов внутри визуализаций и должны быть проверены глазами; фон страницы и карточек должен быть тёмным.

#### 5.7.3. T2: полный перевод тёмных палитр (следующий этап, по Q3)

Правило для страничных переменных:

- переменные с именами `--bg`, `--text`, `--accent`, `--border` из локального `:root` **удалить**, чтобы сработали значения `base.css`;
- уникальные имена заменить по смыслу: `--bg-main`/`--bg-color` → `var(--bg)`, `--panel`/`--bg-panel`/`--surface` → `var(--surface)`, `--panel2`/`--bg2` → `var(--surface-2)`, `--text-main`/`--text-color` → `var(--text)`, `--text-muted`/`--text2` → `var(--muted)`, `--accent-color`/`--primary-color`/`--accent-blue` → `var(--accent)`, `--accent2` → `var(--accent-2)`, `--border-color`/`--line` → `var(--border)`, `--code-bg` → `var(--surface-2)`;
- семантические цвета (`--col-match`, `--color-knight-v`, `--head`, `--tail`, `--success` и т. п.) не трогать, если они читаемы на тёмном фоне;
- если скрипт вставляет `style="background-color: #..."`, заменить такой цвет на `var(--surface)`/`var(--surface-2)`/`var(--text)` по смыслу; искать такие места в `<script>`.

Tailwind-страницы (binary-search, dp-maximization, nested-loops-vs-recursion, preorder-analysis, sorting-algorithms-java) в 5.7.3 не трогать: их перевод вынесен в 5.7.4 и выполняется после T2. Не смешивать два вида миграции в одном коммите.

Готово, когда: `body` каждой страницы использует `var(--bg)` и `var(--text)`, светлых фонов страницы нет, локальные дубли `--bg`/`--text`/`--accent`/`--border` удалены, семантические цвета визуализаций сохранены, а `index.html` выглядит как раньше.

#### 5.7.4. Перевод 5 Tailwind-страниц на `base.css` (этап 2, без сборки)

По Q2 это обязательный этап, но он идёт **после** приёмки этапа 1. По Q2 сборка не вводится: нельзя добавлять `package.json`, Vite, Tailwind CLI или новые `tailwind-*.css`. Это самый трудоёмкий этап: в пяти файлах тысячи упоминаний utility-классов, поэтому его нельзя делать одним скопом.

Порядок страниц — от простой к сложной: `preorder-analysis` → `nested-loops-vs-recursion` → `binary-search` → `dp-maximization` → `sorting-algorithms-java`.

Для каждой страницы:

1. Сделать базовые скриншоты на 1280 px и 390 px до изменений.
2. Собрать все классы страницы (HTML и JS-шаблоны), например:

```python
import re
s = open("preorder-analysis.html", encoding="utf-8").read()
classes = set()
for m in re.findall(r'class="([^"]+)"', s):
    classes.update(m.split())
print("\n".join(sorted(classes)))
```

3. Заменить группы utility-классов на осмысленные классы компонентов: например, `flex items-center gap-2 rounded-lg border border-slate-800 p-3` → `.panel-row`, `text-xs font-semibold text-slate-400` → `.panel-caption`. 
4. Общие компоненты (повторяются на 2+ страницах) вынести в `base.css`; уникальные блоки конкретной визуализации оставить в `<style>` этой страницы. И те и другие должны использовать токены `var(--bg)`/`var(--surface)`/`var(--text)`/`var(--border)`/`var(--accent)`.
5. Заменить responsive-классы `sm:`/`md:`/`lg:`/`xl:` локальными `@media`-правилами; иначе после удаления Tailwind страница перестанет быть адаптивной.
6. Не удалять `<link ... tailwind-*.css>` до тех пор, пока на странице не осталось ни одного utility-класса. После этого ссылку удалить.
7. Открыть страницу, прокликать все режимы/шаги, сверить результат и скриншоты на 1280/390.

**Исключение Q7.** Для очень крупных страниц (`dp-maximization`, `sorting-algorithms-java`) допускается не переписывать все utility-классы в семантические компоненты. Их стили переносятся в page-local CSS-файлы (`dp.css`, `sorting.css`), ссылки на `tailwind-*.css` и сами файлы удаляются, сборка не вводится. Основная палитра при этом переводится на токены `base.css`.

После перевода всех 5 страниц:

- удалить пять файлов `assets/css/tailwind-*.css`;
- убедиться, что `grep -l 'tailwind-.*\.css' *.html` ничего не выводит;
- обновить `README.md`: убрать утверждение о «собранном Tailwind CSS» и описать `base.css`;
- повторить smoke-тест и проверки из 5.9.1.

Если на этапе 2 обнаружен визуальный регресс, откатить только последнюю страницу (она должна остаться на старом CSS до окончания её миграции), не откатывать уже принятый этап 1.

### 5.8. Путь 5 — адаптивность и метаданные

#### 5.8.1. `viewport` и мобильные правила

1. Добавить в `<head>` четырёх страниц:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Страницы: `chess-piece-moves.html`, `permutations-combinations-monte-carlo.html`, `recursion-call-stack.html`, `sliding-window.html`.

2. Для 11 страниц без встроенных `@media` и без Tailwind (см. 1.5) добавить минимум один брейкпоинт. Правило: при `max-width: 768px` основные двухколоночные сетки (`.layout`, `.workspace`, `.main-container`, `.container`, `.content` и т. п.) должны становиться одной колонкой, а фиксированные `height: 100vh` — заменяться на `min-height: 100vh; height: auto` там, где появляется вертикальная прокрутка.
3. Все 25 страниц проверить при ширине 390 px: нет горизонтального скролла, кроме блоков кода с `overflow-x: auto`; кнопки не уезжают за экран; текст не обрезается.

#### 5.8.2. Метаданные

Для каждой из 24 контентных страниц добавить уникальные:

```html
<meta name="description" content="...">
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:type" content="website">
<meta property="og:locale" content="ru_RU">
```

Требования: `description` — 100–160 символов, без HTML; `og:title` повторяет `<title>` (или чуть короче); `og:description` повторяет `description`. Для `index.html` `description` уже есть, добавить OG по тем же правилам.

#### 5.8.3. Favicon

Создать `assets/favicon.svg` (простой тёмный квадрат с буквами `IA`) и добавить на все 25 страниц:

```html
<link rel="icon" href="assets/favicon.svg" type="image/svg+xml">
```

Готово, когда:

```bash
grep -L 'name="viewport"' *.html          # пусто
grep -L 'name="description"' *.html       # пусто
grep -L 'rel="icon"' *.html               # пусто
```

и все страницы открываются без сетевых запросов.

### 5.9. Путь 6 — проверки и документация

#### 5.9.1. Статические проверки

После каждого пути выполнять:

```bash
grep -L 'assets/css/fonts.css' *.html
grep -L 'assets/css/base.css' *.html
grep -L 'class="site-back"' *.html | grep -v '^index.html$'
grep -L 'name="viewport"' *.html
grep -L 'name="description"' *.html
grep -L 'rel="icon"' *.html
```

Каждая команда должна выводить пустой список (кроме оговорённого исключения для `site-back`).

После этапа 2 (5.7.4) дополнительно проверить, что ни одна страница не ссылается на Tailwind:

```bash
grep -l 'tailwind-.*\.css' *.html   # пусто
```

Также проверить отсутствие внешних CDN:

```bash
grep -RInE '(src|href)="https?://' --include='*.html' --include='*.css' .
```

Команда должна выводить пустой список: в HTML/CSS нет внешних `src`/`href`. Атрибут `xmlns="http://www.w3.org/2000/svg"` не является ни `src`, ни `href` и под эту проверку не попадает; `README.md` командой не сканируется.

#### 5.9.2. Браузерный smoke-тест

Для каждой страницы:

1. Открыть через `file://` (или локальный статический сервер без сборки).
2. Прокликать «Вперёд» до конца, затем «Назад» до начала, затем «Сброс».
3. Проверить консоль: нет `ReferenceError`, `TypeError`, `Uncaught`.
4. Проверить 390 px и 1280 px.
5. Для страниц с алгоритмами открыть все вкладки/режимы и убедиться, что итог совпадает с ожидаемым.

#### 5.9.3. README

Обновить `README.md`:

- указать, что общие стили лежат в `assets/css/base.css`, а тему задают токены из него;
- описать правило добавления новой страницы: `fonts.css` → `base.css` → `<style>`, кнопка `.site-back`, `viewport`, `description`;
- подтвердить, что сборка, сервер и внешние запросы по-прежнему не требуются;
- после 5.7.4 убрать из раздела «Структура» утверждение о «собранном Tailwind CSS»;
- не менять список существующих страниц без фактического добавления/удаления файлов.

### 5.10. Чек-лист по страницам

Обозначения: **F** — подключить `fonts.css`; **V** — добавить `viewport`; **M** — есть ли брейкпоинт (`ok` = уже есть, нужно проверить; `add` = добавить); **T** — класс темы; **A** — обязательные правки из 5.4. **B** (`base.css`) и **N** (`site-back`) нужны на всех 24 контентных страницах; у `index.html` B нужен, N — нет.

| Страница | F | V | M | T | A |
|----------|---|---|---|---|---|
| binary-search.html | ok | ok | ok (Tailwind) | T1 | — |
| chess-piece-moves.html | add | add | add | T2 | A4 |
| circular-queue.html | add | ok | ok | T2 | — |
| dp-maximization.html | ok | ok | ok (Tailwind) | T2 | — |
| graphs-matrices.html | add | ok | add | T3 | A3 |
| heap-mechanics.html | add | ok | add | T3 | — |
| index.html | ok | ok | ok | T1 | — |
| lcs-visualization.html | add | ok | ok | T2 | — |
| matrix-fill-symmetry.html | add | ok | ok | T2 | — |
| matrix-traversal-22-methods.html | add | ok | ok | T2 | A10 |
| morris-traversal.html | add | ok | ok | T2 | — |
| nested-loops-vs-recursion.html | ok | ok | ok (Tailwind) | T2 | A8 |
| permutations-combinations-monte-carlo.html | add | add | ok | T3 | A5 |
| preorder-analysis.html | ok | ok | ok (Tailwind + inline) | T2 | — |
| recursion-call-stack.html | add | add | add | T2 | — |
| sliding-window-binary-search.html | add | ok | add | T2 | — |
| sliding-window.html | add | add | add | T3 | A7 |
| sorting-algorithms-java.html | ok | ok | ok (Tailwind) | T1 | A9 |
| stack-free-slots.html | add | ok | ok | T3 | A6 |
| stack.html | add | ok | add | T3 | — |
| trapping-rain-water.html | add | ok | ok | T2 | — |
| tree-traversal-stack-recursion.html | add | ok | add | T3 | A2, A9 |
| trie.html | add | ok | add | T3 | — |
| two-pointers-symmetry.html | add | ok | add | T2 | A1 |
| walker-flags.html | add | ok | add | T3 | — |

Дополнительно: binary-search, dp-maximization, nested-loops-vs-recursion, preorder-analysis и sorting-algorithms-java требуют миграции с Tailwind на `base.css`/локальные стили на этапе 2 (5.7.4).

### 5.11. Definition of Done

**Этап 1 принят, когда одновременно выполнено:**

1. Все 24 страницы имеют `viewport`, `description`, `fonts.css`, `base.css`, favicon и (кроме index) кнопку `.site-back`.
2. `base.css` — единственный источник общих токенов; `index.html` не дублирует `:root`-токены.
3. Дефекты A1–A10 закрыты или, для A8, явно задокументированы.
4. Светлых страниц не осталось (T3 переведены в тёмную тему).
5. Все 25 страниц открываются через `file://`, не делают сетевых запросов, не имеют ошибок в консоли при проходе шагов.
6. На ширине 390 px нет горизонтального скролла, кроме `pre`/кодовых блоков.
7. Smoke-тест и статические grep-проверки из 5.9.1 проходят.
8. `README.md` описывает `base.css` и правила добавления страницы.

**Этап 2 (полная нормализация) принят, когда дополнительно:**

9. T2-палитры переведены на токены (5.7.3).
10. Пять Tailwind-страниц переведены на `base.css`/локальные стили, ссылки на `tailwind-*.css` и сами файлы удалены (5.7.4).
11. `grep -l 'tailwind-.*\.css' *.html` ничего не выводит; `README.md` больше не упоминает собранный Tailwind.
12. Проверки 5.9.1–5.9.2 повторно пройдены.

---

## 6. Принятые решения владельца

Ответы получены 29 декабря 2026 и заменили значения по умолчанию из 5.1:

1. **Q1. Тема:** единая тёмная тема.
2. **Q2. Tailwind/сборка:** сборка не вводится; 5 Tailwind-страниц переводятся на `base.css`/локальные стили на этапе 2.
3. **Q3. Глубина:** поэтапно. Этап 1 — обязательный контур и T3-страницы в тёмную; этап 2 — T2-палитры и миграция Tailwind.
4. **Q4. Навигация:** кнопка «← Каталог» в HTML, без общего JS-компонента.
5. **Q5. Структура:** плоская, HTML остаются в корне.
6. **Q6. Дефекты:** A1–A10 включены; A8 допускается закрыть минимальным пояснением.
7. **Q7. Исключение для очень крупных компонентов:** для `dp-maximization` и `sorting-algorithms-java` допускается сохранить page-local utility-слой без `tailwind-*.css` и без сборки, не заменяя все utility-классы на семантические компоненты.

---

## 7. Статус выполнения

На 29 декабря 2026 нормализация выполнена.

- **Этап 1** завершён коммитом `cfc67cd` (плюс предшествующие ему исправления A1–A10, `base.css` и навигация).
- **Этап 2** завершён коммитами `e7a14bf`, `f5bf9df`, `c3b0f25`, `dbbf769`, `d4ebd5c`.
- T2-палитры переведены на токены `base.css`; в `base.css` добавлены RGB-версии токенов для локальных CSS.
- `preorder-analysis`, `nested-loops-vs-recursion` и `binary-search` переписаны на семантические классы.
- `dp-maximization` и `sorting-algorithms-java` используют исключение Q7: локальные `assets/css/dp.css` и `assets/css/sorting.css`, без `tailwind-*.css` и без сборки. Семантическая замена всех utility-классов для них не выполнялась.
- Все пять `assets/css/tailwind-*.css` удалены; ссылок на них в HTML нет.
- Дополнительно закрыто замечание 3.1: в `matrix-traversal-22-methods.html` транспонирование явно помечено как операция для квадратной матрицы.
- Дополнительно закрыто замечание 3.2: в `sliding-window.html` добавлены расчёт суммы окна, максимальной суммы и лучшего окна.
- После завершения аудита в каталог добавлены страницы `graph-bfs-dfs-adjacency-matrix.html` и `hashmap-java-8-25-26.html`; исторические счётчики 24 страницы / 25 файлов относятся к исходной ревизии.
- Проверки: jsdom smoke по всем 27 HTML-страницам — `BAD 0`; статические проверки 5.9.1 и отсутствие внешних `src`/`href` — без ошибок; ключевые мигрированные страницы проверены в браузере на 1280 и 390 px; рабочее дерево чистое.
