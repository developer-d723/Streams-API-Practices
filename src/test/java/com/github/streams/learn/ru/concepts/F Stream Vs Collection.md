# Stream против Collection

`Collection` хранит данные. `Stream` обрабатывает данные.

- `List`, `Set` и `Map` удерживают элементы в памяти.
- `Stream` считывает эти элементы и применяет к ним операции.
- Поток (Stream) не изменяет исходную коллекцию, если вы не сохраните результат где-либо еще.

Пример
```java
var numbers = List.of(1, 2, 3, 4, 5);

var evenNumbers = numbers.stream()
        .filter(number -> number % 2 == 0)
        .toList();

System.out.println(numbers);
System.out.println(evenNumbers);

```

Вывод

```java
[1, 2, 3, 4, 5]
[2, 4]

```

---

