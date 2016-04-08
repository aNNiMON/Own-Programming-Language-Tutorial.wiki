Содержит функции для работы с графикой.

### Константы

`Action` : *map* = `{DOWN=0, UP=1, MOVE=2, MULTIPLE=2, CANCEL=3, OUTSIDE=4, POINTER_DOWN=5, POINTER_UP=6, POINTER_INDEX_SHIFT=8, MASK=255, POINTER_INDEX_MASK=65280}`

`Align` : *map* = `{LEFT=0, CENTER=1, RIGHT=2}`

`BitmapCompressFormat` : *map* = `{JPEG=0, PNG=1, WEBP=2}`

`BitmapConfig` : *map* = `{ALPHA_8=0, RGB_565=1, ARGB_4444=2, ARGB_8888=3}`

`Cap` : *map* = `{BUTT=0, ROUND=1, SQUARE=2}`

`EdgeType` : *map* = `{BW=0, AA=1}`

`Join` : *map* = `{MITER=0, ROUND=1, BEVEL=2}`

`Style` : *map* = `{FILL=0, STROKE=1, FILL_AND_STROKE=2}`

`VertexMode` : *map* = `{TRIANGLES=0, TRIANGLE_STRIP=1, TRIANGLE_FAN=2}`

### Функции

`createBitmap`

----

`createScaledBitmap`

----

`getScreenBitmap`

----

`hidecanvas`

----

`repaint`

----

`setOnKeyDownEvent`

----

`setOnKeyUpEvent`

----

`setOnLongPressEvent`

----

`setOnTouchEvent`

----

`showcanvas` - создаёт канвас и инициализирует переменные `WIDTH` и `HEIGHT`, равные ширине и высоте экрана соответственно.

Возвращает объект GraphicsValue.

----


### Объект BitmapValue

#### Функции

`compress`

----

`copy`

----

`eraseColor`

----

`extractAlpha`

----

`getAllocationByteCount`

----

`getByteCount`

----

`getDensity`

----

`getGraphics`

----

`getWidth`

----

`getHeight`

----

`getRowBytes`

----

`getPixel`

----

`getPixels`

----

`getScaledWidth`

----

`getScaledHeight`

----

`hasAlpha`

----

`hasMipMap`

----

`isMutable`

----

`isPremultiplied`

----

`isRecycled`

----

`prepareToDraw`

----

`recycle`

----

`setPixel`

----

`setPixels`

----


### Объект GraphicsValue

#### Функции

`ascent`

----

`breakText`

----

`clearShadowLayer`

----

`clipRect`

----

`descent`

----

`drawARGB`

----

`drawArc`

----

`drawBitmap`

----

`drawCircle`

----

`drawColor`

----

`drawLine`

----

`drawOval`

----

`drawPoint`

----

`drawRGB`

----

`drawRect`

----

`drawRoundRect`

----

`drawText`

----

`fillCircle`

----

`fillOval`

----

`fillRect`

----

`fillRoundRect`

----

`getAlpha`

----

`getClipBounds`

----

`getColor`

----

`getDensity`

----

`getFlags`

----

`getFontSpacing`

----

`getHeight`

----

`getSaveCount`

----

`getStrokeCap`

----

`getStrokeJoin`

----

`getStrokeMiter`

----

`getStrokeWidth`

----

`getStyle`

----

`getTextAlign`

----

`getTextBounds`

----

`getTextScaleX`

----

`getTextSize`

----

`getTextSkewX`

----

`getTextWidths`

----

`getTypeface`

----

`getWidth`

----

`isAntiAlias`

----

`isDither`

----

`isFakeBoldText`

----

`isFilterBitmap`

----

`isLinearText`

----

`isOpaque`

----

`isStrikeThruText`

----

`isSubpixelText`

----

`isUnderlineText`

----

`measureText`

----

`quickReject`

----

`reset`

----

`restore`

----

`restoreToCount`

----

`rotate`

----

`save`

----

`saveLayer`

----

`saveLayerAlpha`

----

`scale`

----

`setAlpha`

----

`setAntiAlias`

----

`setBitmap`

----

`setColor`

----

`setDensity`

----

`setDither`

----

`setFakeBoldText`

----

`setFilterBitmap`

----

`setFlags`

----

`setLinearText`

----

`setShadowLayer`

----

`setStrikeThruText`

----

`setStrokeCap`

----

`setStrokeJoin`

----

`setStrokeMiter`

----

`setStrokeWidth`

----

`setStyle`

----

`setSubpixelText`

----

`setTextAlign`

----

`setTextScaleX`

----

`setTextSize`

----

`setTextSkewX`

----

`setTypeface`

----

`setUnderlineText`

----

`skew`

----

`strokeCircle`

----

`strokeOval`

----

`strokeRect`

----

`strokeRoundRect`

----

`translate`

----
