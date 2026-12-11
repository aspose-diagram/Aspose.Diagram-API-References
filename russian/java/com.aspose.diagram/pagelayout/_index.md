---
title: "PageLayout"
second_title: "Aspose.Diagram for Java API Reference"
description: "Содержит ячейки, которые управляют настройками разметки страницы для фигур и соединителей, такими как расстояние между всеми фигурами на странице, расстояние между всеми соединителями на странице и стиль маршрутизации для всех соединителей на странице."
type: docs
weight: 281
url: /ru/java/com.aspose.diagram/pagelayout/
---

**Inheritance:**
java.lang.Object
```
public class PageLayout
```

Содержит ячейки, управляющие настройками компоновки страницы для фигур и соединителей, такие как расстояние между всеми фигурами на странице, расстояние между всеми соединителями на странице и стиль маршрутизации для всех соединителей на странице.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAvenueSizeX()](#getAvenueSizeX--) | Определяет количество вертикального пространства между фигурами на листе чертежа при использовании Microsoft Visio для размещения фигур на листе. |
| [getAvenueSizeY()](#getAvenueSizeY--) | Определяет количество вертикального пространства между фигурами на листе чертежа при использовании Microsoft Visio для размещения фигур на листе. |
| [getAvoidPageBreaks()](#getAvoidPageBreaks--) | Указывает, как фигуры размещаются на странице при размещении фигур, когда пользователь выбирает «Lay Out Shapes» (меню Shape). |
| [getBlockSizeX()](#getBlockSizeX--) | Определяет вертикальный размер блока, область, в которой каждая из ваших фигур должна помещаться на листе чертежа при использовании Microsoft Visio для размещения фигур на листе. |
| [getBlockSizeY()](#getBlockSizeY--) | Определяет количество горизонтального пространства между фигурами на листе чертежа при использовании Microsoft Visio для размещения фигур на листе. |
| [getClass()](#getClass--) |  |
| [getCtrlAsInput()](#getCtrlAsInput--) | Определяет, какая фигура является родительской при использовании фигур с помощью управляющих маркеров. |
| [getDel()](#getDel--) | Флаг, указывающий, был ли элемент удалён локально. |
| [getDynamicsOff()](#getDynamicsOff--) | Указывает, перемещаются ли размещаемые фигуры и перенаправляются ли соединители вокруг других фигур и соединителей на листе чертежа. |
| [getEnableGrid()](#getEnableGrid--) | Указывает, размещает ли Microsoft Visio фигуры на основе внутренней сетки страницы, когда пользователь выбирает "Lay Out Shapes" (меню Shape). |
| [getLineAdjustFrom()](#getLineAdjustFrom--) | Указывает, какие динамические соединители раздвигать, если они маршрутизируются друг над другом. |
| [getLineAdjustTo()](#getLineAdjustTo--) | Указывает, какие динамические соединители выравнивать друг над другом, если они маршрутизируются друг над другом. |
| [getLineJumpCode()](#getLineJumpCode--) | Указывает стиль прыжка линии для всех соединителей на странице чертежа, у которых нет локального стиля прыжка линии. |
| [getLineJumpFactorX()](#getLineJumpFactorX--) | Указывает размер перепрыгиваний линии на горизонтальных сегментах динамических соединителей на странице в процентах от значения элемента LineToLineX (который определяет горизонтальный зазор между всеми соединителями на листе чертежа). |
| [getLineJumpFactorY()](#getLineJumpFactorY--) | Указывает размер перепрыгиваний линии на вертикальных сегментах динамических соединителей на странице в процентах от значения элемента LineToLineY (который определяет вертикальный зазор между всеми соединителями на листе чертежа). |
| [getLineJumpStyle()](#getLineJumpStyle--) | Указывает направление прыжков линии на горизонтальных сегментах динамических соединителей на листе чертежа, для которых не была применена локальная настройка направления прыжка. |
| [getLineRouteExt()](#getLineRouteExt--) | Указывает внешний вид по умолчанию для всех соединителей на странице. |
| [getLineToLineX()](#getLineToLineX--) | Указывает минимальный горизонтальный зазор между динамическими соединителями на листе чертежа. |
| [getLineToLineY()](#getLineToLineY--) | Указывает минимальный вертикальный зазор между динамическими соединителями на листе чертежа. |
| [getLineToNodeX()](#getLineToNodeX--) | Указывает минимальный вертикальный зазор между динамическими соединителями и фигурами на листе чертежа. |
| [getLineToNodeY()](#getLineToNodeY--) | Определяет горизонтальный размер блока, область, в которой каждая из ваших фигур должна помещаться на листе чертежа при использовании Microsoft Visio для размещения фигур на листе чертежа. |
| [getPageLineJumpDirX()](#getPageLineJumpDirX--) | Указывает направление прыжков линии на вертикальных динамических соединителях на листе чертежа, для которых не была применена локальная настройка направления прыжка. |
| [getPageLineJumpDirY()](#getPageLineJumpDirY--) | Указывает минимальный горизонтальный зазор между динамическими соединителями и фигурами на листе чертежа. |
| [getPageShapeSplit()](#getPageShapeSplit--) | Указывает, могут ли фигуры на странице автоматически разделяться. |
| [getPlaceDepth()](#getPlaceDepth--) | Указывает, отдаляются ли размещаемые фигуры, когда пользователь перетаскивает размещаемую фигуру рядом с другой размещаемой фигурой на листе чертежа. |
| [getPlaceFlip()](#getPlaceFlip--) | Указывает, как размещаемые фигуры отражаются и/или вращаются на странице при размещении фигур с помощью команды «Lay Out Shapes» в Microsoft Visio. |
| [getPlaceStyle()](#getPlaceStyle--) | Указывает стиль маршрутизации и направление для всех динамических соединителей на листе чертежа, у которых нет локального стиля маршрутизации. |
| [getPlowCode()](#getPlowCode--) | Определяет динамические соединители, к которым вы хотите добавить прыжки. |
| [getResizePage()](#getResizePage--) | Указывает, следует ли увеличивать страницу, чтобы охватить чертеж после того, как пользователь выберет "Lay Out Shapes" (меню "Shapes"). |
| [getRouteStyle()](#getRouteStyle--) | Для автоматически размещаемого чертежа указывает метод, с помощью которого чертеж анализируется перед созданием макета, и определяет тип макета. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Для описания этого свойства, пожалуйста, смотрите [getDel()](../../com.aspose.diagram/pagelayout\#getDel--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAvenueSizeX() {#getAvenueSizeX--}
```
public DoubleValue getAvenueSizeX()
```


Определяет количество вертикального пространства между фигурами на листе чертежа при использовании Microsoft Visio для размещения фигур на листе.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvenueSizeY() {#getAvenueSizeY--}
```
public DoubleValue getAvenueSizeY()
```


Определяет количество вертикального пространства между фигурами на листе чертежа при использовании Microsoft Visio для размещения фигур на листе.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvoidPageBreaks() {#getAvoidPageBreaks--}
```
public BoolValue getAvoidPageBreaks()
```


Указывает, как фигуры размещаются на странице при размещении фигур, когда пользователь выбирает «Lay Out Shapes» (меню Shape).

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getBlockSizeX() {#getBlockSizeX--}
```
public DoubleValue getBlockSizeX()
```


Определяет вертикальный размер блока, область, в которой каждая из ваших фигур должна помещаться на листе чертежа при использовании Microsoft Visio для размещения фигур на листе.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getBlockSizeY() {#getBlockSizeY--}
```
public DoubleValue getBlockSizeY()
```


Определяет количество горизонтального пространства между фигурами на листе чертежа при использовании Microsoft Visio для размещения фигур на листе.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCtrlAsInput() {#getCtrlAsInput--}
```
public BoolValue getCtrlAsInput()
```


Определяет, какая фигура является родительской при использовании фигур с помощью контрольных маркеров. Этот элемент задает поведение всех фигур на листе чертежа.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getDel() {#getDel--}
```
public int getDel()
```


Флаг, указывающий, был ли элемент удалён локально. Значение 1 означает, что элемент был удалён локально.

**Returns:**
int
### getDynamicsOff() {#getDynamicsOff--}
```
public BoolValue getDynamicsOff()
```


Указывает, перемещаются ли размещаемые фигуры и перенаправляются ли соединители вокруг других фигур и соединителей на листе чертежа.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getEnableGrid() {#getEnableGrid--}
```
public BoolValue getEnableGrid()
```


Указывает, размещает ли Microsoft Visio фигуры на основе внутренней сетки страницы, когда пользователь выбирает "Lay Out Shapes" (меню Shape).

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLineAdjustFrom() {#getLineAdjustFrom--}
```
public LineAdjustFrom getLineAdjustFrom()
```


Указывает, какие динамические соединители раздвигать, если они маршрутизируются друг над другом.

**Returns:**
[LineAdjustFrom](../../com.aspose.diagram/lineadjustfrom)
### getLineAdjustTo() {#getLineAdjustTo--}
```
public LineAdjustTo getLineAdjustTo()
```


Указывает, какие динамические соединители выравнивать друг над другом, если они маршрутизируются друг над другом.

**Returns:**
[LineAdjustTo](../../com.aspose.diagram/lineadjustto)
### getLineJumpCode() {#getLineJumpCode--}
```
public LineJumpCode getLineJumpCode()
```


Указывает стиль прыжка линии для всех соединителей на странице чертежа, у которых нет локального стиля прыжка линии.

**Returns:**
[LineJumpCode](../../com.aspose.diagram/linejumpcode)
### getLineJumpFactorX() {#getLineJumpFactorX--}
```
public DoubleValue getLineJumpFactorX()
```


Указывает размер прыжков линии на горизонтальных сегментах динамических соединителей на странице в процентах от значения элемента LineToLineX (который задает горизонтальный зазор между всеми соединителями на листе чертежа). Значение этого элемента находится в диапазоне от 0 до 10.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpFactorY() {#getLineJumpFactorY--}
```
public DoubleValue getLineJumpFactorY()
```


Указывает размер прыжков линии на вертикальных сегментах динамических соединителей на странице в процентах от значения элемента LineToLineY (который задает вертикальный зазор между всеми соединителями на листе чертежа). Этот элемент может принимать значение от 0 до 10.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpStyle() {#getLineJumpStyle--}
```
public LineJumpStyle getLineJumpStyle()
```


Указывает направление прыжков линии на горизонтальных сегментах динамических соединителей на листе чертежа, для которых не была применена локальная настройка направления прыжка.

**Returns:**
[LineJumpStyle](../../com.aspose.diagram/linejumpstyle)
### getLineRouteExt() {#getLineRouteExt--}
```
public LineRouteExt getLineRouteExt()
```


Указывает внешний вид по умолчанию для всех соединителей на странице.

**Returns:**
[LineRouteExt](../../com.aspose.diagram/linerouteext)
### getLineToLineX() {#getLineToLineX--}
```
public DoubleValue getLineToLineX()
```


Указывает минимальный горизонтальный зазор между динамическими соединителями на листе чертежа.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToLineY() {#getLineToLineY--}
```
public DoubleValue getLineToLineY()
```


Указывает минимальный вертикальный зазор между динамическими соединителями на листе чертежа.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeX() {#getLineToNodeX--}
```
public DoubleValue getLineToNodeX()
```


Указывает минимальный вертикальный зазор между динамическими соединителями и фигурами на листе чертежа.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeY() {#getLineToNodeY--}
```
public DoubleValue getLineToNodeY()
```


Определяет горизонтальный размер блока, область, в которой каждая из ваших фигур должна помещаться на листе чертежа при использовании Microsoft Visio для размещения фигур на листе чертежа.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageLineJumpDirX() {#getPageLineJumpDirX--}
```
public PageLineJumpDirX getPageLineJumpDirX()
```


Указывает направление прыжков линии на вертикальных динамических соединителях на листе чертежа, для которых не была применена локальная настройка направления прыжка.

**Returns:**
[PageLineJumpDirX](../../com.aspose.diagram/pagelinejumpdirx)
### getPageLineJumpDirY() {#getPageLineJumpDirY--}
```
public PageLineJumpDirY getPageLineJumpDirY()
```


Указывает минимальный горизонтальный зазор между динамическими соединителями и фигурами на листе чертежа.

**Returns:**
[PageLineJumpDirY](../../com.aspose.diagram/pagelinejumpdiry)
### getPageShapeSplit() {#getPageShapeSplit--}
```
public BoolValue getPageShapeSplit()
```


Указывает, могут ли фигуры на странице автоматически разделяться.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPlaceDepth() {#getPlaceDepth--}
```
public PlaceDepth getPlaceDepth()
```


Указывает, отдаляются ли размещаемые фигуры, когда пользователь перетаскивает размещаемую фигуру рядом с другой размещаемой фигурой на листе чертежа.

**Returns:**
[PlaceDepth](../../com.aspose.diagram/placedepth)
### getPlaceFlip() {#getPlaceFlip--}
```
public PlaceFlip getPlaceFlip()
```


Указывает, как размещаемые фигуры отражаются и/или вращаются на странице при расположении фигур с помощью команды «Lay Out Shapes» в Microsoft Visio. Допустимы следующие шестнадцатеричные значения.

**Returns:**
[PlaceFlip](../../com.aspose.diagram/placeflip)
### getPlaceStyle() {#getPlaceStyle--}
```
public PlaceStyle getPlaceStyle()
```


Указывает стиль маршрутизации и направление для всех динамических соединителей на листе чертежа, у которых нет локального стиля маршрутизации.

**Returns:**
[PlaceStyle](../../com.aspose.diagram/placestyle)
### getPlowCode() {#getPlowCode--}
```
public BoolValue getPlowCode()
```


Определяет динамические соединители, к которым вы хотите добавить прыжки.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getResizePage() {#getResizePage--}
```
public BoolValue getResizePage()
```


Указывает, следует ли увеличивать страницу, чтобы охватить чертеж после того, как пользователь выберет "Lay Out Shapes" (меню "Shapes").

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getRouteStyle() {#getRouteStyle--}
```
public RouteStyle getRouteStyle()
```


Для автоматически размещаемого чертежа указывает метод, с помощью которого чертеж анализируется перед созданием макета, и определяет тип макета.

**Returns:**
[RouteStyle](../../com.aspose.diagram/routestyle)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Для описания этого свойства, пожалуйста, смотрите [getDel()](../../com.aspose.diagram/pagelayout\#getDel--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

