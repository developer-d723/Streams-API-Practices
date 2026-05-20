# Skip:

Этот метод игнорирует первые `n` элементов потока (stream) и обрабатывает оставшиеся элементы.

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

List<Integer> result = numbers.stream()
        .skip(2)
        .toList();

System.out.println(result);

```

Вывод:

```java
[3, 4, 5]

```

---
