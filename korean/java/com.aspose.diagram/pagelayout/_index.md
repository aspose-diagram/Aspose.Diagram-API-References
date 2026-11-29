---
title: "PageLayout"
second_title: "Aspose.Diagram for Java API Reference"
description: "Contains cells that control the page layout settings for shapes and connectors such as spacing between all shapes on the page spacing between all connectors on the page and routing style for all connectors on the page."
type: docs
weight: 281
url: /ko/java/com.aspose.diagram/pagelayout/
---

**Inheritance:**
java.lang.Object
```
public class PageLayout
```

페이지의 모든 모양 간 간격, 모든 커넥터 간 간격 및 모든 커넥터의 라우팅 스타일과 같이 모양 및 커넥터에 대한 페이지 레이아웃 설정을 제어하는 셀을 포함합니다.
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAvenueSizeX()](#getAvenueSizeX--) | Determines the amount of vertical space between shapes on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page. |
| [getAvenueSizeY()](#getAvenueSizeY--) | Determines the amount of vertical space between shapes on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page. |
| [getAvoidPageBreaks()](#getAvoidPageBreaks--) | 사용자가 'Lay Out Shapes'(도형 메뉴)를 선택하여 도형을 배치할 때 도형이 페이지에 배치되는 방식을 지정합니다. |
| [getBlockSizeX()](#getBlockSizeX--) | Determines the vertical block size, the area in which each of your shapes must fit on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page. |
| [getBlockSizeY()](#getBlockSizeY--) | Determines the amount of horizontal space between shapes on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page. |
| [getClass()](#getClass--) |  |
| [getCtrlAsInput()](#getCtrlAsInput--) | Determines which shape is the parent when using shapes by control handles. |
| [getDel()](#getDel--) | 요소가 로컬에서 삭제되었는지 여부를 나타내는 플래그. |
| [getDynamicsOff()](#getDynamicsOff--) | Specifies whether placeable shapes move and connectors reroute around other shapes and connectors on the drawing page. |
| [getEnableGrid()](#getEnableGrid--) | Specifies whether Microsoft Visio lays out shapes based on an internal page grid when the user selects Lay Out Shapes (Shape menu). |
| [getLineAdjustFrom()](#getLineAdjustFrom--) | 동적 커넥터가 서로 겹쳐 라우팅될 경우 어느 커넥터를 간격을 두도록 지정합니다. |
| [getLineAdjustTo()](#getLineAdjustTo--) | 동적 커넥터가 서로 겹쳐 라우팅될 경우 어느 커넥터를 서로 정렬하도록 지정합니다. |
| [getLineJumpCode()](#getLineJumpCode--) | 로컬 라인 점프 스타일이 없는 그리기 페이지의 모든 커넥터에 대한 라인 점프 스타일을 지정합니다. |
| [getLineJumpFactorX()](#getLineJumpFactorX--) | Specifies the size of line jumps on horizontal segments of dynamic connectors on the page, as a percentage of the value of the LineToLineX element (which specifies the horizontal clearance between all connectors on the drawing page). |
| [getLineJumpFactorY()](#getLineJumpFactorY--) | Specifies the size of line jumps on vertical segments of dynamic connectors on the page, as a percentage of the value of the LineToLineY element (which specifies the vertical clearance between all connectors on the drawing page). |
| [getLineJumpStyle()](#getLineJumpStyle--) | 그림 페이지에서 로컬 점프 방향을 적용하지 않은 동적 커넥터의 수평 구간에 대한 라인 점프 방향을 지정합니다. |
| [getLineRouteExt()](#getLineRouteExt--) | 페이지의 모든 커넥터에 대한 기본 외관을 지정합니다. |
| [getLineToLineX()](#getLineToLineX--) | Specifies the minimum horizontal clearance between dynamic connectors on the drawing page. |
| [getLineToLineY()](#getLineToLineY--) | Specifies the minimum vertical clearance between dynamic connectors on the drawing page. |
| [getLineToNodeX()](#getLineToNodeX--) | Specifies the minimum vertical clearance between dynamic connectors and shapes on the drawing page. |
| [getLineToNodeY()](#getLineToNodeY--) | Determines the horizontal block size, the area in which each of your shapes must fit on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page. |
| [getPageLineJumpDirX()](#getPageLineJumpDirX--) | 그림 페이지에서 로컬 점프 방향을 적용하지 않은 수직 동적 커넥터에 대한 라인 점프 방향을 지정합니다. |
| [getPageLineJumpDirY()](#getPageLineJumpDirY--) | Specifies the minimum horizontal clearance between dynamic connectors and shapes on the drawing page. |
| [getPageShapeSplit()](#getPageShapeSplit--) | Indicates whether shapes on the page can be split automatically. |
| [getPlaceDepth()](#getPlaceDepth--) | Specifies whether placeable shapes move away when the user drags a placeable shape near another placeable shape on the drawing page. |
| [getPlaceFlip()](#getPlaceFlip--) | Microsoft Visio의 'Lay Out Shapes' 명령을 사용하여 도형을 배치할 때 배치 가능한 도형이 페이지에서 뒤집히거나 회전하는 방식을 지정합니다. |
| [getPlaceStyle()](#getPlaceStyle--) | 로컬 라우팅 스타일이 없는 드로잉 페이지의 모든 동적 커넥터에 대한 라우팅 스타일 및 방향을 지정합니다. |
| [getPlowCode()](#getPlowCode--) | 점프를 추가하려는 동적 커넥터를 결정합니다. |
| [getResizePage()](#getResizePage--) | Specifies whether to enlarge the page to enclose the drawing after a user selects Lay Out Shapes (Shapes menu). |
| [getRouteStyle()](#getRouteStyle--) | 자동으로 레이아웃되는 도면에 대해 레이아웃을 만들기 전에 도면을 분석하는 방법을 지정하고 레이아웃 유형을 결정합니다. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | For the description of this property, please see [getDel()](../../com.aspose.diagram/pagelayout\#getDel--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAvenueSizeX() {#getAvenueSizeX--}
```
public DoubleValue getAvenueSizeX()
```


Determines the amount of vertical space between shapes on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvenueSizeY() {#getAvenueSizeY--}
```
public DoubleValue getAvenueSizeY()
```


Determines the amount of vertical space between shapes on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvoidPageBreaks() {#getAvoidPageBreaks--}
```
public BoolValue getAvoidPageBreaks()
```


사용자가 'Lay Out Shapes'(도형 메뉴)를 선택하여 도형을 배치할 때 도형이 페이지에 배치되는 방식을 지정합니다.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getBlockSizeX() {#getBlockSizeX--}
```
public DoubleValue getBlockSizeX()
```


Determines the vertical block size, the area in which each of your shapes must fit on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getBlockSizeY() {#getBlockSizeY--}
```
public DoubleValue getBlockSizeY()
```


Determines the amount of horizontal space between shapes on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page.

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


Determines which shape is the parent when using shapes by control handles. This element sets the behavior for all the shapes on the drawing page.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getDel() {#getDel--}
```
public int getDel()
```


요소가 로컬에서 삭제되었는지 여부를 나타내는 플래그. 값이 1이면 요소가 로컬에서 삭제된 것입니다.

**Returns:**
int
### getDynamicsOff() {#getDynamicsOff--}
```
public BoolValue getDynamicsOff()
```


Specifies whether placeable shapes move and connectors reroute around other shapes and connectors on the drawing page.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getEnableGrid() {#getEnableGrid--}
```
public BoolValue getEnableGrid()
```


Specifies whether Microsoft Visio lays out shapes based on an internal page grid when the user selects Lay Out Shapes (Shape menu).

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLineAdjustFrom() {#getLineAdjustFrom--}
```
public LineAdjustFrom getLineAdjustFrom()
```


동적 커넥터가 서로 겹쳐 라우팅될 경우 어느 커넥터를 간격을 두도록 지정합니다.

**Returns:**
[LineAdjustFrom](../../com.aspose.diagram/lineadjustfrom)
### getLineAdjustTo() {#getLineAdjustTo--}
```
public LineAdjustTo getLineAdjustTo()
```


동적 커넥터가 서로 겹쳐 라우팅될 경우 어느 커넥터를 서로 정렬하도록 지정합니다.

**Returns:**
[LineAdjustTo](../../com.aspose.diagram/lineadjustto)
### getLineJumpCode() {#getLineJumpCode--}
```
public LineJumpCode getLineJumpCode()
```


로컬 라인 점프 스타일이 없는 그리기 페이지의 모든 커넥터에 대한 라인 점프 스타일을 지정합니다.

**Returns:**
[LineJumpCode](../../com.aspose.diagram/linejumpcode)
### getLineJumpFactorX() {#getLineJumpFactorX--}
```
public DoubleValue getLineJumpFactorX()
```


Specifies the size of line jumps on horizontal segments of dynamic connectors on the page, as a percentage of the value of the LineToLineX element (which specifies the horizontal clearance between all connectors on the drawing page). The value of this element ranges from 0 to 10.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpFactorY() {#getLineJumpFactorY--}
```
public DoubleValue getLineJumpFactorY()
```


Specifies the size of line jumps on vertical segments of dynamic connectors on the page, as a percentage of the value of the LineToLineY element (which specifies the vertical clearance between all connectors on the drawing page). This element can contain a value from 0 to 10.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpStyle() {#getLineJumpStyle--}
```
public LineJumpStyle getLineJumpStyle()
```


그림 페이지에서 로컬 점프 방향을 적용하지 않은 동적 커넥터의 수평 구간에 대한 라인 점프 방향을 지정합니다.

**Returns:**
[LineJumpStyle](../../com.aspose.diagram/linejumpstyle)
### getLineRouteExt() {#getLineRouteExt--}
```
public LineRouteExt getLineRouteExt()
```


페이지의 모든 커넥터에 대한 기본 외관을 지정합니다.

**Returns:**
[LineRouteExt](../../com.aspose.diagram/linerouteext)
### getLineToLineX() {#getLineToLineX--}
```
public DoubleValue getLineToLineX()
```


Specifies the minimum horizontal clearance between dynamic connectors on the drawing page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToLineY() {#getLineToLineY--}
```
public DoubleValue getLineToLineY()
```


Specifies the minimum vertical clearance between dynamic connectors on the drawing page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeX() {#getLineToNodeX--}
```
public DoubleValue getLineToNodeX()
```


Specifies the minimum vertical clearance between dynamic connectors and shapes on the drawing page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeY() {#getLineToNodeY--}
```
public DoubleValue getLineToNodeY()
```


Determines the horizontal block size, the area in which each of your shapes must fit on the drawing page when you use Microsoft Visio to lay out shapes on the drawing page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageLineJumpDirX() {#getPageLineJumpDirX--}
```
public PageLineJumpDirX getPageLineJumpDirX()
```


그림 페이지에서 로컬 점프 방향을 적용하지 않은 수직 동적 커넥터에 대한 라인 점프 방향을 지정합니다.

**Returns:**
[PageLineJumpDirX](../../com.aspose.diagram/pagelinejumpdirx)
### getPageLineJumpDirY() {#getPageLineJumpDirY--}
```
public PageLineJumpDirY getPageLineJumpDirY()
```


Specifies the minimum horizontal clearance between dynamic connectors and shapes on the drawing page.

**Returns:**
[PageLineJumpDirY](../../com.aspose.diagram/pagelinejumpdiry)
### getPageShapeSplit() {#getPageShapeSplit--}
```
public BoolValue getPageShapeSplit()
```


Indicates whether shapes on the page can be split automatically.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPlaceDepth() {#getPlaceDepth--}
```
public PlaceDepth getPlaceDepth()
```


Specifies whether placeable shapes move away when the user drags a placeable shape near another placeable shape on the drawing page.

**Returns:**
[PlaceDepth](../../com.aspose.diagram/placedepth)
### getPlaceFlip() {#getPlaceFlip--}
```
public PlaceFlip getPlaceFlip()
```


Specifies how placeable shapes flip and/or rotate on a page when shapes are laid out using the Lay Out Shapes command in Microsoft Visio. The following hexadecimal values are allowed.

**Returns:**
[PlaceFlip](../../com.aspose.diagram/placeflip)
### getPlaceStyle() {#getPlaceStyle--}
```
public PlaceStyle getPlaceStyle()
```


로컬 라우팅 스타일이 없는 드로잉 페이지의 모든 동적 커넥터에 대한 라우팅 스타일 및 방향을 지정합니다.

**Returns:**
[PlaceStyle](../../com.aspose.diagram/placestyle)
### getPlowCode() {#getPlowCode--}
```
public BoolValue getPlowCode()
```


점프를 추가하려는 동적 커넥터를 결정합니다.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getResizePage() {#getResizePage--}
```
public BoolValue getResizePage()
```


Specifies whether to enlarge the page to enclose the drawing after a user selects Lay Out Shapes (Shapes menu).

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getRouteStyle() {#getRouteStyle--}
```
public RouteStyle getRouteStyle()
```


자동으로 레이아웃되는 도면에 대해 레이아웃을 만들기 전에 도면을 분석하는 방법을 지정하고 레이아웃 유형을 결정합니다.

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


For the description of this property, please see [getDel()](../../com.aspose.diagram/pagelayout\#getDel--)

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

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

