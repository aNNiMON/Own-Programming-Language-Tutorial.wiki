Вспомогательные функции для Android.

### Константы

`Intent` : *map* = `{ACTION_MAIN=android.intent.action.MAIN, ACTION_INSTALL_PACKAGE=android.intent.action.INSTALL_PACKAGE, ACTION_BOOT_COMPLETED=android.intent.action.BOOT_COMPLETED, ACTION_MEDIA_MOUNTED=android.intent.action.MEDIA_MOUNTED, ACTION_REBOOT=android.intent.action.REBOOT, ACTION_DELETE=android.intent.action.DELETE, ACTION_WEB_SEARCH=android.intent.action.WEB_SEARCH, ACTION_EDIT=android.intent.action.EDIT, ACTION_SEARCH=android.intent.action.SEARCH, ACTION_SEND=android.intent.action.SEND, ACTION_VIEW=android.intent.action.VIEW, ACTION_DEFAULT=android.intent.action.VIEW, ACTION_RUN=android.intent.action.RUN}`

`Span` : *map* = `{COLOR=0, ABSOLUTE_SIZE=1, RELATIVE_SIZE=2, URL=3, STYLE=4, CLICKABLE=5, TYPEFACE=6, HTML=7}`


### Функции

`chooser(itemsArray, callback)` - показывает диалог выбора. `itemsArray` - массив строк с текстом жлементов, `callback` - функция, которая вызывается при выборе элемента.

`chooser(itemsMap)` - показывает диалог выбора. `itemsMap` - объект с данными строка-функция.


Пример

```scala
chooser(["item1", "item2"], def(text, index) {
  println text
})
chooser({
  "item1" : def(index) {
    print "item1 was pressed"
  },
  "item2" : ::onItem2Selected
})
```

----

`spannable(type, text, args...)` - выводит форматированный текст на консоль.

`type` - тип (см. константу `Span`)

`text` - текст

Пример

```scala
spannable(Span.HTML, "<b>bold text</b>")
spannable(Span.RELATIVE_SIZE, 20, "text")
spannable(Span.CLICKABLE, ::callback, "button")
```

----

`startActivity(intent, data="", bundle={})` - открывает Activity.

----

`toast(string, length=0)` - показывает уведомление Toast.

`string` - текст уведомления.

`length` - длительность (0 - короткая, 1 - длинная).

----

`uithread(func, args...)` - выполняет функцию в UI-потоке с аргументами, если таковы были переданы.

`func` - функция, ссылка на функцию (`::function`) или имя функции (`"function"`)

`args` - 0 или более аргументов для функции func.

----
