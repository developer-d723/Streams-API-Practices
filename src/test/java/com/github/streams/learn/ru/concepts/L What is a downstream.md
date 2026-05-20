# Что такое downstream-операция в Java Streams?

В Java Streams термин **downstream** (нижестоящий) обычно означает **коллектор, переданный внутрь другого коллектора**.

Вы часто встречаете это в:
- `Collectors.groupingBy(...)`
- `Collectors.partitioningBy(...)`
- `Collectors.teeing(...)`

Внешний коллектор определяет «корзины» (например, по отделу или по результату «сдал/не сдал»), а downstream-коллектор определяет, **что делать с каждой корзиной**.

## Зачем это используется?

Downstream-коллекторы помогают вам:
- агрегировать сгруппированные данные (`counting`, `summingInt`, `averagingDouble`)
- преобразовывать значения во время группировки (`mapping`)
- выполнять постобработку конечных сгруппированных результатов (`collectingAndThen`)
- строить вложенные сводки (например, сгруппировать, а затем вычислить среднее)

Без downstream-коллекторов вам часто потребовались бы дополнительные циклы или несколько проходов по коллекции.

## Простые примеры

### 1) Подсчет сотрудников по отделам

```java
var countByDept = employees.stream()
       .collect(Collectors.groupingBy(Employee::department, Collectors.counting()));

```

Здесь:

* внешний коллектор: `groupingBy(Employee::department)`
* downstream-коллектор: `counting()`

### 2) Сбор имен сотрудников по отделам

```java
var namesByDept = employees.stream()
       .collect(Collectors.groupingBy(
             Employee::department,
             Collectors.mapping(Employee::name, Collectors.toList())
       ));

```

Здесь downstream-коллектор `mapping(...)` преобразует каждого `Employee` только в имя перед сбором в список.

### 3) Средняя зарплата по отделам

```java
var avgSalaryByDept = employees.stream()
       .collect(Collectors.groupingBy(
             Employee::department,
             Collectors.averagingDouble(Employee::salary)
       ));

```

## Распространенные downstream-коллекторы

* `counting()`
* `summingInt / summingLong / summingDouble`
* `averagingInt / averagingLong / averagingDouble`
* `maxBy / minBy`
* `mapping(...)`
* `filtering(...)` (начиная с Java 9)
* `flatMapping(...)` (начиная с Java 9)
* `collectingAndThen(...)`
* вложенный `groupingBy(...)`

## Отличие от промежуточных операций потока

* Промежуточные операции, такие как `map`, `filter`, `sorted`, работают в конвейере (pipeline) потока.
* Downstream-коллекторы работают **внутри `collect(...)**`, как правило, отдельно для каждой группы или раздела.

## Советы

* Отдавайте предпочтение понятным, читаемым цепочкам коллекторов, а не глубоко вложенным выражениям в одну строку.
* Используйте `toList()` там, где это уместно, в коде проекта; используйте `Collectors.toList()` там, где этого требуют API, например, внутри `mapping(...)`.
* Помните, что для `maxBy/minBy` возвращаемые значения являются `Optional`.

---

---
