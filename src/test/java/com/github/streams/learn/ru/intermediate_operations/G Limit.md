# Limit:

Этот метод ограничивает поток первыми `n` элементами, игнорируя все остальные.

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

List<Integer> result = numbers.stream()
        .limit(3)
        .toList();

System.out.println(result);

```

Вывод:

```java
[1, 2, 3]

```

---
