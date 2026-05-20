# Практические задачи по Java Stream API для Java 17+
[Оригинал на английском](./README.md)

---

## Как использовать? 🛠️

1. Сделайте форк (fork) этого репозитория.
2. Удалите аннотации `@Disabled`.
3. Решите задачу.

##### ПРИМЕЧАНИЕ: Не забудьте поставить звезду (rate) проекту, чтобы добавить его в закладки.

---

Этот репозиторий представляет собой **практический проект по Java Stream API**, созданный с использованием **Java 17**, **Maven** и **JUnit 5**. Он помогает разработчикам освоить потоки в Java с помощью **пошаговых заметок**, **примеров промежуточных и терминальных операций**, а также **практических упражнений по написанию кода** легкого, среднего и сложного уровней.

Если вы ищете **упражнения по Java Stream API**, **практику для подготовки к собеседованиям по Java-потокам**, **примеры функционального программирования на Java** или **задачи на Stream API с решениями**, этот проект задуман как полезный и практичный учебный ресурс.

### Почему этот репозиторий полезен

* Изучение Java Stream API от базовых концепций до продвинутого решения задач.
* Практика работы с `filter`, `map`, `flatMap`, `distinct`, `sorted`, `reduce`, `collect` и другими методами.
* Решение задач на базе JUnit, где ваш ответ сравнивается с эталонным решением.
* Изучение сопутствующих тем, таких как функциональные интерфейсы и сборщики потоков (Stream Gatherers).
* Удобная структура репозитория, которую легко изучать, форкать и расширять.

### План обучения

1. Начните с [`learn/concepts`](https://www.google.com/search?q=./src/test/java/com/github/streams/learn/concepts/)
2. Изучите [`learn/intermediate_operations`](https://www.google.com/search?q=./src/test/java/com/github/streams/learn/intermediate_operations/)
3. Изучите [`learn/terminal_operations`](https://www.google.com/search?q=./src/test/java/com/github/streams/learn/terminal_operations/)
4. Решите задачи в [`practice/a_easy_problems`](https://www.google.com/search?q=./src/test/java/com/github/streams/practice/a_easy_problems/)
5. Переходите к [`practice/b_medium_problems`](https://www.google.com/search?q=./src/test/java/com/github/streams/practice/b_medium_problems/)
6. Завершите уровень в [`practice/c_hard_problems`](https://www.google.com/search?q=./src/test/java/com/github/streams/practice/c_hard_problems/)
7. Изучите [`practice/functional_interfaces`](https://www.google.com/search?q=./src/test/java/com/github/streams/practice/functional_interfaces/)
8. Ознакомьтесь с заметками о сборщиках в [`learn/gatherers`](https://www.google.com/search?q=./src/test/java/com/github/streams/learn/gatherers/) и упражнениями по ним в [`practice/gatherers`](https://www.google.com/search?q=./src/test/java/com/github/streams/practice/gatherers/)

Тематический указатель доступен в файле [`TOPICS.md`](https://www.google.com/search?q=./TOPICS.md).

#### Структура репозитория

```text
src/test/java/com/github/streams/
├── learn/
│   ├── concepts/
│   ├── gatherers/
│   ├── intermediate_operations/
│   └── terminal_operations/
└── practice/
    ├── a_easy_problems/
    │   ├── numbers/
    │   └── strings/
    ├── b_medium_problems/
    │   ├── employee/
    │   ├── numbers/
    │   └── strings/
    ├── c_hard_problems/
    │   └── numbers/
    ├── functional_interfaces/
    └── gatherers/

```

Каждое упражнение выполняется по одной схеме:

1. Откройте тестовый класс в директории `src/test/java/com/github/streams/practice/...`
2. Удалите аннотацию `@Disabled`.
3. Запишите ваше решение с использованием Stream API в переменную `yourSolution`.
4. Запустите тест, чтобы сравнить вашу реализацию с авторской.

## Что находится внутри

### Теоретические заметки по Java Stream API

* Основы потоков, подходящие для новичков
* Различия между Stream и Collection
* Отложенные вычисления (Lazy evaluation)
* Использование Optional для результатов
* Когда НЕ стоит использовать Streams API

### Руководства по промежуточным операциям (Intermediate operations)

* `filter`
* `map`
* `flatMap`
* `distinct`
* `sorted`
* `peek`
* `limit`
* `skip`
* `takeWhile`
* `dropWhile`
* `mapMulti`

### Руководства по терминальным операциям (Terminal operations)

* `count`
* `forEach`
* `forEachOrdered`
* `toArray`
* `min` / `max`
* `anyMatch` / `allMatch` / `noneMatch`
* `findFirst` / `findAny`
* `reduce`
* `collect`

### Практические треки

* Легкие задачи со строками и числами
* Средние задачи на агрегацию чисел, строк и данных о сотрудниках (Employee)
* Сложные числовые задачи, такие как потоки простых чисел и задачи на поиск последовательностей
* Упражнения на функциональные интерфейсы: `Predicate`, `Function`, `Consumer`, `Supplier` и др.
* Практика работы со сборщиками (Gatherers) для современных паттернов обработки потоков

## Для кого этот репозиторий

* Начинающие Java-разработчики, изучающие Stream API
* Разработчики уровня Intermediate, желающие закрепить свои знания о потоках
* Опытные Java-инженеры, которые готовятся к техническим собеседованиям с задачами на потоки
* Разработчики, проходящие интервью с упором на Stream API
* Специалисты, ищущие примеры функционального программирования на Java
* Студенты, которым нужна практика на основе JUnit-тестов с готовыми решениями

##### Поддержите проект

Если этот репозиторий помог вам в изучении Java-потоков, пожалуйста, поставьте ему звездочку, чтобы о нем узнало больше разработчиков.