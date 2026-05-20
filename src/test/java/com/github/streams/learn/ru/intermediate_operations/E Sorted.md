Вот перевод третьего файла на русский язык:

# Sorted:

Метод `sorted` используется для сортировки элементов потока (stream).

```java
List<Integer> result = List.of(5, 2, 4, 1, 3).stream()
        .sorted()
        .toList();

System.out.println(result);

```

#### Вывод:

```java
[1, 2, 3, 4, 5]

```

---
