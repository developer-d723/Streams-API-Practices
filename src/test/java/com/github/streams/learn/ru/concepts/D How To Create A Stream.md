# Как создать поток (Stream)?

Существует несколько способов получить поток:

### Из коллекции

Самый распространенный способ. У любого `Collection` есть метод `.stream()`.

```java
var names = List.of("Ali", "Sara", "John");
Stream<String> stream = names.stream();

```

### Из массива

```java
var numbers = new int[]{1, 2, 3, 4, 5};
IntStream stream = Arrays.stream(numbers);

```

### С помощью статических фабричных методов

```java
// Из отдельных значений
Stream<String> s1 = Stream.of("a", "b", "c");

// Пустой поток (полезен как безопасное значение по умолчанию)
Stream<String> empty = Stream.empty();

```

### Через `Stream.generate()` — Бесконечный поток

Создает **бесконечный** поток, многократно вызывая `Supplier`.
Всегда используйте его вместе с `limit()`, чтобы избежать бесконечного выполнения.

```java
var randoms = Stream.generate(Math::random)
        .limit(5)
        .toList();

```

### Через `Stream.iterate()` — Бесконечный поток

Создает **бесконечный** поток путем многократного применения функции к начальному значению (seed).

```java
// Форма для Java 9+ с предикатом условия остановки
var evens = Stream.iterate(0, n -> n < 20, n -> n + 2)
        .toList();

System.out.println(evens);

```

Вывод:

```
[0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

```

### Из файла (строки как поток)

```java
try (var lines = Files.lines(Path.of("src/test/resources/SonnetI.txt"))) {
    lines.filter(line -> !line.isBlank())
         .forEach(System.out::println);
}

```

> Поток, возвращаемый методом `Files.lines()`, необходимо закрывать после использования. Используйте конструкцию try-with-resources.

---

---
