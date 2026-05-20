# Одноразовые потоки (Single-Use Streams)

Поток (stream) можно использовать только один раз. После выполнения терминальной операции поток закрывается и не может быть использован повторно.

Пример
```java
var stream = List.of(1, 2, 3, 4).stream();

var total = stream.mapToInt(Integer::intValue).sum();
System.out.println(total);

```

Если вы попытаетесь использовать `stream` повторно, Java выбросит исключение `IllegalStateException`.

Если вам нужен другой результат, создайте новый поток из исходной коллекции.

Пример

```java
var numbers = List.of(1, 2, 3, 4);

var total = numbers.stream().mapToInt(Integer::intValue).sum();
var count = numbers.stream().count();

System.out.println(total);
System.out.println(count);

```

---

---

