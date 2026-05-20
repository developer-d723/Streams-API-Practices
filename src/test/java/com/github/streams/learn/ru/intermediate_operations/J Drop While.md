# Drop While:

Этот метод пропускает элементы с начала потока (stream) до тех пор, пока выполняется заданное условие. Как только условие становится ложным (`false`), он прекращает отбрасывать элементы и обрабатывает всю оставшуюся часть потока в обычном режиме.

```java
        List<Integer> dropWhile = Stream.of(2, 4, 6, 8, 9, 10, 11, 12)
                .dropWhile(n -> n % 2 == 0)
                .collect(Collectors.toList());

        System.out.println("dropWhile = " + dropWhile);

```

Вывод:

```java
[9, 10, 11, 12]

```

---
