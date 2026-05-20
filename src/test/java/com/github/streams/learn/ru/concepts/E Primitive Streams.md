# Примитивные потоки (Primitive Streams)

Упаковка (boxing) типа `int` в `Integer` для каждого элемента — это затратная операция. Java предоставляет три **специализированных примитивных потока**, которые позволяют избежать этих накладных расходов:

| Поток        | Тип элемента | Полезные дополнительные методы         |
|--------------|--------------|----------------------------------------|
| `IntStream`  | `int`        | `sum()`, `average()`, `range()`        |
| `LongStream` | `long`       | `sum()`, `average()`, `range()`        |
| `DoubleStream`| `double`    | `sum()`, `average()`                   |

```java
// Сумма чисел от 1 до 10 без упаковки
var total = IntStream.rangeClosed(1, 10).sum();
System.out.println(total); // 55

// Средняя зарплата с использованием mapToDouble
var avg = List.of(50_000, 75_000, 90_000).stream()
        .mapToDouble(Integer::doubleValue)
        .average()
        .orElse(0);

System.out.println(avg); // 71666.66...

```

Преобразование обратно в поток объектов выполняется с помощью метода `.boxed()`:

```java
List<Integer> list = IntStream.range(1, 6).boxed().toList();
System.out.println(list); // [1, 2, 3, 4, 5]

```

---
