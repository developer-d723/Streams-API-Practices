## MapMulti:

Вместо создания нового потока для каждого элемента, этот метод напрямую отправляет сгенерированные значения на следующий этап конвейера. Это упрощает код и в некоторых случаях делает его более эффективным, когда вам нужно развернуть или «выпрямить» (flatten) данные.

Часто того же результата можно достичь с помощью комбинации `filter` и `map`. Однако проблема заключается в том, что в таком случае приходится использовать два разных промежуточных этапа и выполнять операции дважды. `mapMulti` позволяет объединить фильтрацию и маппинг в рамках одного шага потока, что повышает эффективность.

### Пример 1:

```java
List<String> words = List.of("Hi", "Java");

List<Character> result = words.stream()
        .<Character>mapMulti((word, consumer) -> {
            for (char c : word.toCharArray()) {
                consumer.accept(c);
            }
        })
        .toList();

System.out.println(result);

```

Вывод:

```java
[H, i, J, a, v, a]

```

### Пример 2:

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

List<Integer> result = numbers.stream()
        .<Integer>mapMulti((n, consumer) -> {
            if (n % 2 == 0) {
                consumer.accept(n);
            }
        })
        .toList();

```

Вывод:

```java
[1, 2, 3, 4]

```

---
