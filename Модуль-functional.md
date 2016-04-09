Содержит функции для работы с данными в функциональном стиле.

### Константы

IDENTITY - функция, которая возвращает переданный в неё аргумент.


### Функции

----

`foreach(data, consumer)` - для каждого элемента в массиве или объекте data вызывает функцию consumer.

Если data - массив, то в функции consumer необходим один параметр, если объект - два (ключ и значение).

```scala
foreach([1, 2, 3], def(v) { print v })
foreach({"key": 1, "key2": "text"}, def(key, value) { print key + ": " + value})
```

----

`map(data, mapper...)` - преобразует элементы массива или объекта.

Если data - массив, то функция mapper преобразует значения, если объект - необходимо передать две функции: keyMapper - преобразует ключи и valueMapper - преобразует значения.

```scala
nums = [3,4,5]
print map(nums, def(x) = x * x) // [9, 16, 25]
```

----

`flatmap(array, mapper)` - преобразует каждый элемент массива в массив элементов.

```scala
nums = [1,2,3,4]
print flatmap(nums, def(x) {
  arr = newarray(x)
  for i = 0, i < x, i++
    arr[i] = x
  return arr
}) // [1, 2, 2, 3, 3, 3, 4, 4, 4, 4]
```

----

`reduce(data, identity, accumulator)` - преобразует элементы массива или объекта в одно значение, например сумма элементов или объединение в строку.

Если data - массив, то в функции accumulator необходим один параметр, если объект - два (ключ и значение).

```scala
nums = [1,2,3,4,5]
print reduce(nums, 0, def(x, y) = x + x) // 15
```

----

`filter(data, predicate)` - фильтрует массив или объект и возвращает массив только с теми элементами, которые удовлетворяют предикату predicate.

predicate - функция которая принимает один (для массивов) и два (для объектов) аргумента.

```scala
nums = [1,2,3,4,5]
print filter(nums, def(x) = x % 2 == 0) // [2, 4]
```

----

`sortby(array, function)` - сортирует элементы массива по данным в функции functuion.

```scala
data = [
  {"k1": 2, "k2": "x"},
  {"k1": 7, "k2": "d"},
  {"k1": 4, "k2": "z"},
  {"k1": 5, "k2": "p"},
]
print sortby(data, def(v) = v.k1) // [{k1=2, k2=x}, {k1=4, k2=z}, {k1=5, k2=p}, {k1=7, k2=d}]
print sortby(data, def(v) = v.k2) // [{k1=7, k2=d}, {k1=5, k2=p}, {k1=2, k2=x}, {k1=4, k2=z}]
```

----

`combine(functions...)` - комбинирует функции (композиция).

```scala
f = combine(::f1, ::f2, ::f3)
// равносильно
f = def(f1, f2, f3) = f3(f2(f1))
```

----

`chain(data, func1, arg1, func2, arg2...)` - последовательно применяет функции с параметрами к данным.

```scala
result = chain([1,2,3,4,5],
  ::filter, def(x) = x < 4,
  ::map, def(x) = x * x)
// равносильно
result = map(filter([1,2,3,4,5], def(x) = x < 4), def(x) = x * x)
```