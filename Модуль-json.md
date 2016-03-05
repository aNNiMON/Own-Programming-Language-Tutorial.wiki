Содержит функции преобразования данных в формат json и наоборот.

### Функции

----

`jsonencode(data)` - преобразует переданные данные в строку в формате json.

----

`jsondecode(jsonString)` - преобразует строку в формате json в данные.

----

### Пример

```scala
use "json"

data = {
  "key1": 1,
  "key2": [1, 2, 3],
  "key3": "text"
}

print jsonencode(data) // {"key1":1,"key2":[1,2,3],"key3":"text"}
print jsondecode("{\"key1\":1,\"key2\":[1,2,3],\"key3\":\"text\"}") // {key2=[1, 2, 3], key3=text, key1=1}
```