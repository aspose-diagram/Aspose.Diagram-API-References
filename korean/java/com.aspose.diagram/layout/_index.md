---
title: "Layout"
second_title: "Aspose.Diagram for Java API Reference"
description: "도형 배치 및 커넥터 라우팅 설정을 제어하는 요소를 포함합니다."
type: docs
weight: 225
url: /ko/java/com.aspose.diagram/layout/
---

**Inheritance:**
java.lang.Object
```
public class Layout
```

도형 배치 및 커넥터 라우팅 설정을 제어하는 요소를 포함합니다.
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [deepClone()](#deepClone--) | Creates deep copy of this instance. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getConFixedCode()](#getConFixedCode--) | 커넥터가 재라우팅되는 시점을 결정합니다. |
| [getConLineJumpCode()](#getConLineJumpCode--) | Determines whether a connector jumps when two connectors cross, |
| [getConLineJumpDirX()](#getConLineJumpDirX--) | 동적 커넥터의 수평 구간에서 발생하는 라인 점프의 방향을 결정합니다. |
| [getConLineJumpDirY()](#getConLineJumpDirY--) | 동적 커넥터의 수직 구간에서 발생하는 라인 점프의 방향을 결정합니다. |
| [getConLineJumpStyle()](#getConLineJumpStyle--) | 동적 커넥터의 라인 점프 스타일을 결정합니다. |
| [getConLineRouteExt()](#getConLineRouteExt--) | 커넥터의 외관을 결정합니다. |
| [getDel()](#getDel--) | 요소가 로컬에서 삭제되었는지 여부를 나타내는 플래그. |
| [getDisplayLevel()](#getDisplayLevel--) | Determines the display level band (the relative range of Z-order grouping) for the shape. |
| [getRelationships()](#getRelationships--) | Stores the relationships between containers, lists, callouts, and shapes. |
| [getShapeFixedCode()](#getShapeFixedCode--) | 배치 가능한 도형에 대한 배치 동작을 지정합니다. |
| [getShapePermeablePlace()](#getShapePermeablePlace--) | Specifies whether placeable shapes can be placed on top of a shape when a user selects Lay Out Shapes (Shapes menu). |
| [getShapePermeableX()](#getShapePermeableX--) | Specifies whether a connector can route horizontally through a shape. |
| [getShapePermeableY()](#getShapePermeableY--) | Specifies whether a connector can route vertically through a shape. |
| [getShapePlaceFlip()](#getShapePlaceFlip--) | 사용자가 레이아웃 도형(도형 메뉴)을 선택할 때 페이지에서 배치 가능한 도형이 어떻게 뒤집히고/또는 회전하는지를 지정합니다. |
| [getShapePlaceStyle()](#getShapePlaceStyle--) | 자식 요소의 배치 스타일을 결정합니다. |
| [getShapePlowCode()](#getShapePlowCode--) | 그리기 페이지에서 다른 배치 가능한 도형을 해당 도형 근처로 끌어올 때 배치 가능한 도형이 멀어지는지 여부를 지정합니다. |
| [getShapeRouteStyle()](#getShapeRouteStyle--) | 그리기 페이지에서 연결선의 라우팅 스타일 및 방향을 지정합니다. |
| [getShapeSplit()](#getShapeSplit--) | Determines whether this shape can split shapes that are splittable. |
| [getShapeSplittable()](#getShapeSplittable--) | Determines whether this 1-D shape can be split. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | For the description of this property, please see [getDel()](../../com.aspose.diagram/layout\#getDel--) |
| [setShapePlaceStyle(ShapePlaceStyle value)](#setShapePlaceStyle-com.aspose.diagram.ShapePlaceStyle-) | For the description of this property, please see [getShapePlaceStyle()](../../com.aspose.diagram/layout\#getShapePlaceStyle--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Creates deep copy of this instance.

**Returns:**
java.lang.Object -
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConFixedCode() {#getConFixedCode--}
```
public ConFixedCode getConFixedCode()
```


커넥터가 재라우팅되는 시점을 결정합니다.

**Returns:**
[ConFixedCode](../../com.aspose.diagram/confixedcode)
### getConLineJumpCode() {#getConLineJumpCode--}
```
public ConLineJumpCode getConLineJumpCode()
```


Determines whether a connector jumps when two connectors cross,

**Returns:**
[ConLineJumpCode](../../com.aspose.diagram/conlinejumpcode)
### getConLineJumpDirX() {#getConLineJumpDirX--}
```
public ConLineJumpDirX getConLineJumpDirX()
```


동적 커넥터의 수평 구간에서 발생하는 라인 점프의 방향을 결정합니다.

**Returns:**
[ConLineJumpDirX](../../com.aspose.diagram/conlinejumpdirx)
### getConLineJumpDirY() {#getConLineJumpDirY--}
```
public ConLineJumpDirY getConLineJumpDirY()
```


동적 커넥터의 수직 구간에서 발생하는 라인 점프의 방향을 결정합니다.

**Returns:**
[ConLineJumpDirY](../../com.aspose.diagram/conlinejumpdiry)
### getConLineJumpStyle() {#getConLineJumpStyle--}
```
public ConLineJumpStyle getConLineJumpStyle()
```


동적 커넥터의 라인 점프 스타일을 결정합니다.

**Returns:**
[ConLineJumpStyle](../../com.aspose.diagram/conlinejumpstyle)
### getConLineRouteExt() {#getConLineRouteExt--}
```
public ConLineRouteExt getConLineRouteExt()
```


커넥터의 외관을 결정합니다.

**Returns:**
[ConLineRouteExt](../../com.aspose.diagram/conlinerouteext)
### getDel() {#getDel--}
```
public int getDel()
```


요소가 로컬에서 삭제되었는지 여부를 나타내는 플래그. 값이 1이면 요소가 로컬에서 삭제된 것입니다.

**Returns:**
int
### getDisplayLevel() {#getDisplayLevel--}
```
public IntValue getDisplayLevel()
```


Determines the display level band (the relative range of Z-order grouping) for the shape.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getRelationships() {#getRelationships--}
```
public BoolValue getRelationships()
```


Stores the relationships between containers, lists, callouts, and shapes.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapeFixedCode() {#getShapeFixedCode--}
```
public ShapeFixedCode getShapeFixedCode()
```


배치 가능한 도형에 대한 배치 동작을 지정합니다.

**Returns:**
[ShapeFixedCode](../../com.aspose.diagram/shapefixedcode)
### getShapePermeablePlace() {#getShapePermeablePlace--}
```
public BoolValue getShapePermeablePlace()
```


Specifies whether placeable shapes can be placed on top of a shape when a user selects Lay Out Shapes (Shapes menu).

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePermeableX() {#getShapePermeableX--}
```
public BoolValue getShapePermeableX()
```


Specifies whether a connector can route horizontally through a shape.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePermeableY() {#getShapePermeableY--}
```
public BoolValue getShapePermeableY()
```


Specifies whether a connector can route vertically through a shape.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePlaceFlip() {#getShapePlaceFlip--}
```
public ShapePlaceFlip getShapePlaceFlip()
```


사용자가 레이아웃 도형(도형 메뉴)을 선택할 때 페이지에서 배치 가능한 도형이 어떻게 뒤집히고/또는 회전하는지를 지정합니다.

**Returns:**
[ShapePlaceFlip](../../com.aspose.diagram/shapeplaceflip)
### getShapePlaceStyle() {#getShapePlaceStyle--}
```
public ShapePlaceStyle getShapePlaceStyle()
```


자식 요소의 배치 스타일을 결정합니다.

**Returns:**
[ShapePlaceStyle](../../com.aspose.diagram/shapeplacestyle)
### getShapePlowCode() {#getShapePlowCode--}
```
public ShapePlowCode getShapePlowCode()
```


그리기 페이지에서 다른 배치 가능한 도형을 해당 도형 근처로 끌어올 때 배치 가능한 도형이 멀어지는지 여부를 지정합니다.

**Returns:**
[ShapePlowCode](../../com.aspose.diagram/shapeplowcode)
### getShapeRouteStyle() {#getShapeRouteStyle--}
```
public ShapeRouteStyle getShapeRouteStyle()
```


그리기 페이지에서 연결선의 라우팅 스타일 및 방향을 지정합니다.

**Returns:**
[ShapeRouteStyle](../../com.aspose.diagram/shaperoutestyle)
### getShapeSplit() {#getShapeSplit--}
```
public BoolValue getShapeSplit()
```


Determines whether this shape can split shapes that are splittable.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapeSplittable() {#getShapeSplittable--}
```
public BoolValue getShapeSplittable()
```


Determines whether this 1-D shape can be split.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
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


For the description of this property, please see [getDel()](../../com.aspose.diagram/layout\#getDel--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### setShapePlaceStyle(ShapePlaceStyle value) {#setShapePlaceStyle-com.aspose.diagram.ShapePlaceStyle-}
```
public void setShapePlaceStyle(ShapePlaceStyle value)
```


For the description of this property, please see [getShapePlaceStyle()](../../com.aspose.diagram/layout\#getShapePlaceStyle--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [ShapePlaceStyle](../../com.aspose.diagram/shapeplacestyle) |  |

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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

