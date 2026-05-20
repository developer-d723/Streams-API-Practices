# Take While:

Этот метод сохраняет элементы с начала потока (stream) до тех пор, пока выполняется определенное условие. Как только условие становится ложным (`false`), поток прекращает обработку всех последующих элементов.

```java
List<Integer> numbers = List.of(1, 2, 3, 6, 2, 4);

List<Integer> result = numbers.stream()
        .takeWhile(n -> n < 5)
        .toList();

System.out.println(result);

```

Вывод:

```java
[1, 2, 3]

```

---
