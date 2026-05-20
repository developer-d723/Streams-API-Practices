# Peek:

Метод `peek` используется для выполнения действия над каждым элементом потока без его изменения.
В основном он применяется для отладки или логирования в процессе обработки потока.

```java
List<Integer> result = List.of(1, 2, 3, 4).stream()
        .peek(n -> System.out.println("Processing: " + n))
        .map(n -> n * 2)
        .toList();

System.out.println(result);

```

Вывод:

```java
Processing: 1
Processing: 2
Processing: 3
Processing: 4
[2, 4, 6, 8]

```

---
