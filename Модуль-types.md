Содержит функции для проверки и преобразования типов.

### Константы

`OBJECT`, `NUMBER`, `STRING`, `ARRAY`, `MAP`, `FUNCTION` - порядковый номер типов.


### Функции

----

`typeof(value)` - возвращает тип переданного в функцию значения.

```scala
print typeof(1) // 1 (NUMBER)
print typeof("text") // 2 (STRING)
print typeof([]) // 3 (ARRAY)
```

----

`string(value)` - преобразует значение в строку.

```scala
print typeof(string(1)) // 2 (STRING)
```

----

`number(value)` - преобразует значение к числу, если это возможно.

```scala
print typeof(number("2.3")) // 1 (NUMBER)
```

----

`byte(value)` - преобразует значение к типу byte.

----

`short(value)` - преобразует значение к типу short.

----

`int(value)` - преобразует значение к типу int.

----

`long(value)` - преобразует значение к типу long.

----

`float(value)` - преобразует значение к типу float.

----

`double(value)` - преобразует значение к типу double.

----