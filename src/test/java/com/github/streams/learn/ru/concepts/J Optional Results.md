# Optional результаты

Некоторые терминальные операции могут не найти искомое значение. В таких случаях потоки (streams) часто возвращают `Optional` вместо `null`.

Распространенные примеры:
- `findFirst()`
- `findAny()`
- `max()`
- `min()`

Пример
```java
var firstEven = List.of(1, 3, 5, 8, 10).stream()
        .filter(number -> number % 2 == 0)
        .findFirst();

System.out.println(firstEven.orElse(0));

```

Вывод

```
8

```

Использование `Optional` делает отсутствие значений явным и более безопасным в обработке.

---

---
