---
title: "PrintProps"
second_title: "Aspose.Diagram for Java API Reference"
description: "Contains elements that control how the drawing page is formatted appears on the printer page."
type: docs
weight: 327
url: /ko/java/com.aspose.diagram/printprops/
---

**Inheritance:**
java.lang.Object
```
public class PrintProps
```

프린터 페이지에 인쇄 페이지가 어떻게 형식화(표시)되는지를 제어하는 요소를 포함합니다.
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [deepClone()](#deepClone--) | Creates deep copy of this instance. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCenterX()](#getCenterX--) | Determines whether the drawing page is centered horizontally on the printed page. |
| [getCenterY()](#getCenterY--) | Determines whether the drawing page is centered vertically on the printed page. |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | 요소가 로컬에서 삭제되었는지 여부를 나타내는 플래그. |
| [getOnPage()](#getOnPage--) | Indicates whether the drawing is printed on a specific number of printer pages. |
| [getPageBottomMargin()](#getPageBottomMargin--) | Specifies the margin at the bottom of the printed page. |
| [getPageLeftMargin()](#getPageLeftMargin--) | Specifies the margin at the left of the printed page. |
| [getPageRightMargin()](#getPageRightMargin--) | Specifies the margin at the right of the printed page. |
| [getPageTopMargin()](#getPageTopMargin--) | Specifies the margin at the top of the printer page. |
| [getPagesX()](#getPagesX--) | Determines the number of printer pages on which to fit the drawing page horizontally. |
| [getPagesY()](#getPagesY--) | Determines the number of printer pages on which to fit the drawing page vertically. |
| [getPaperKind()](#getPaperKind--) | Specifies the type of paper on which to print the page. |
| [getPaperSource()](#getPaperSource--) | Determines the paper source for the page. |
| [getPrintGrid()](#getPrintGrid--) | Specifies whether to print the grid when printing a document page. |
| [getPrintPageOrientation()](#getPrintPageOrientation--) | 페이지가 세로 방향으로 인쇄되는지 가로 방향으로 인쇄되는지 결정합니다. |
| [getScaleX()](#getScaleX--) | Specifies the percentage of magnification of the drawing page on the printer page, in the x (horizontal) direction. |
| [getScaleY()](#getScaleY--) | Specifies the percentage of magnification of the drawing page on the printer page, in the y (vertical) direction. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | For the description of this property, please see [getDel()](../../com.aspose.diagram/printprops\#getDel--) |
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
### getCenterX() {#getCenterX--}
```
public BoolValue getCenterX()
```


Determines whether the drawing page is centered horizontally on the printed page.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getCenterY() {#getCenterY--}
```
public BoolValue getCenterY()
```


Determines whether the drawing page is centered vertically on the printed page.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDel() {#getDel--}
```
public int getDel()
```


요소가 로컬에서 삭제되었는지 여부를 나타내는 플래그. 값이 1이면 요소가 로컬에서 삭제된 것입니다.

**Returns:**
int
### getOnPage() {#getOnPage--}
```
public BoolValue getOnPage()
```


Indicates whether the drawing is printed on a specific number of printer pages.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPageBottomMargin() {#getPageBottomMargin--}
```
public DoubleValue getPageBottomMargin()
```


Specifies the margin at the bottom of the printed page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageLeftMargin() {#getPageLeftMargin--}
```
public DoubleValue getPageLeftMargin()
```


Specifies the margin at the left of the printed page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageRightMargin() {#getPageRightMargin--}
```
public DoubleValue getPageRightMargin()
```


Specifies the margin at the right of the printed page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageTopMargin() {#getPageTopMargin--}
```
public DoubleValue getPageTopMargin()
```


Specifies the margin at the top of the printer page.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPagesX() {#getPagesX--}
```
public IntValue getPagesX()
```


Determines the number of printer pages on which to fit the drawing page horizontally.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getPagesY() {#getPagesY--}
```
public IntValue getPagesY()
```


Determines the number of printer pages on which to fit the drawing page vertically.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getPaperKind() {#getPaperKind--}
```
public IntValue getPaperKind()
```


Specifies the type of paper on which to print the page.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getPaperSource() {#getPaperSource--}
```
public IntValue getPaperSource()
```


Determines the paper source for the page.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getPrintGrid() {#getPrintGrid--}
```
public BoolValue getPrintGrid()
```


Specifies whether to print the grid when printing a document page.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPrintPageOrientation() {#getPrintPageOrientation--}
```
public PrintPageOrientation getPrintPageOrientation()
```


페이지가 세로 방향으로 인쇄되는지 가로 방향으로 인쇄되는지 결정합니다.

**Returns:**
[PrintPageOrientation](../../com.aspose.diagram/printpageorientation)
### getScaleX() {#getScaleX--}
```
public DoubleValue getScaleX()
```


Specifies the percentage of magnification of the drawing page on the printer page, in the x (horizontal) direction.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getScaleY() {#getScaleY--}
```
public DoubleValue getScaleY()
```


Specifies the percentage of magnification of the drawing page on the printer page, in the y (vertical) direction.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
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


For the description of this property, please see [getDel()](../../com.aspose.diagram/printprops\#getDel--)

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

