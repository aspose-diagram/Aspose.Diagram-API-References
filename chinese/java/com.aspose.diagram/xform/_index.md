---
title: "XForm"
second_title: "Aspose.Diagram for Java API Reference"
description: "包含控制形状线条属性（如图案粗细和颜色）的元素。"
type: docs
weight: 474
url: /zh/java/com.aspose.diagram/xform/
---

**Inheritance:**
java.lang.Object
```
public class XForm
```

包含控制形状线属性的元素，例如图案、粗细和颜色。这些元素决定线端是否已格式化（例如，带有箭头），线端格式的大小，应用于线的圆角半径，以及线帽样式（圆形或方形）。
## 方法

| 方法 | 描述 |
| --- | --- |
| [deepClone()](#deepClone--) | 创建此实例的深度副本。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAngle()](#getAngle--) | 表示形状相对于其父级的当前旋转角度。 |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | 指示元素是否已在本地删除的标志。 |
| [getFlipX()](#getFlipX--) | 指示形状是否已水平翻转 |
| [getFlipY()](#getFlipY--) | 指示形状是否已垂直翻转。 |
| [getHeight()](#getHeight--) | 指定形状的高度（以绘图单位为单位）。 |
| [getLocPinX()](#getLocPinX--) | 指定形状针脚（旋转中心）相对于形状原点的 x 坐标。 |
| [getLocPinY()](#getLocPinY--) | 指定形状针脚（旋转中心）相对于形状原点的 y 坐标。 |
| [getPinPos()](#getPinPos--) | 指定形状的针脚位置 |
| [getPinX()](#getPinX--) | 指定形状针脚（旋转中心）相对于其父级原点的 x 坐标。 |
| [getPinY()](#getPinY--) | 指定形状针脚（旋转中心）相对于其父级原点的 y 坐标。 |
| [getResizeMode()](#getResizeMode--) | 指定形状在组中时的当前大小调整行为设置。 |
| [getWidth()](#getWidth--) | 包含关联形状的宽度（以绘图单位为单位）。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAngle(DoubleValue value)](#setAngle-com.aspose.diagram.DoubleValue-) | 有关此属性的描述，请参阅 [getAngle()](../../com.aspose.diagram/xform\#getAngle--) |
| [setDel(int value)](#setDel-int-) | 有关此属性的描述，请参阅 [getDel()](../../com.aspose.diagram/xform\#getDel--) |
| [setFlipX(BoolValue value)](#setFlipX-com.aspose.diagram.BoolValue-) | 有关此属性的描述，请参阅 [getFlipX()](../../com.aspose.diagram/xform\#getFlipX--) |
| [setFlipY(BoolValue value)](#setFlipY-com.aspose.diagram.BoolValue-) | 有关此属性的描述，请参阅 [getFlipY()](../../com.aspose.diagram/xform\#getFlipY--) |
| [setHeight(DoubleValue value)](#setHeight-com.aspose.diagram.DoubleValue-) | 有关此属性的描述，请参阅 [getHeight()](../../com.aspose.diagram/xform\#getHeight--) |
| [setLocPinX(DoubleValue value)](#setLocPinX-com.aspose.diagram.DoubleValue-) | 有关此属性的描述，请参阅 [getLocPinX()](../../com.aspose.diagram/xform\#getLocPinX--) |
| [setLocPinY(DoubleValue value)](#setLocPinY-com.aspose.diagram.DoubleValue-) | 有关此属性的描述，请参阅 [getLocPinY()](../../com.aspose.diagram/xform\#getLocPinY--) |
| [setPinPos(int value)](#setPinPos-int-) | 有关此属性的描述，请参阅 [getPinPos()](../../com.aspose.diagram/xform\#getPinPos--) |
| [setPinX(DoubleValue value)](#setPinX-com.aspose.diagram.DoubleValue-) | 有关此属性的描述，请参阅 [getPinX()](../../com.aspose.diagram/xform\#getPinX--) |
| [setPinY(DoubleValue value)](#setPinY-com.aspose.diagram.DoubleValue-) | 有关此属性的描述，请参阅 [getPinY()](../../com.aspose.diagram/xform\#getPinY--) |
| [setResizeMode(ResizeMode value)](#setResizeMode-com.aspose.diagram.ResizeMode-) | 有关此属性的描述，请参阅 [getResizeMode()](../../com.aspose.diagram/xform\#getResizeMode--) |
| [setWidth(DoubleValue value)](#setWidth-com.aspose.diagram.DoubleValue-) | 有关此属性的描述，请参阅 [getWidth()](../../com.aspose.diagram/xform\#getWidth--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### deepClone() {#deepClone--}
```
public Object deepClone()
```


创建此实例的深度副本。

**Returns:**
java.lang.Object -
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAngle() {#getAngle--}
```
public DoubleValue getAngle()
```


表示形状相对于其父级的当前旋转角度。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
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


指示元素是否已在本地删除的标志。值为 1 表示该元素已在本地删除。

**Returns:**
int
### getFlipX() {#getFlipX--}
```
public BoolValue getFlipX()
```


指示形状是否已水平翻转

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getFlipY() {#getFlipY--}
```
public BoolValue getFlipY()
```


指示形状是否已垂直翻转。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getHeight() {#getHeight--}
```
public DoubleValue getHeight()
```


指定形状的高度（以绘图单位为单位）。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLocPinX() {#getLocPinX--}
```
public DoubleValue getLocPinX()
```


指定形状针（旋转中心）相对于形状原点的 x 坐标。确定 LocPinX 的默认公式为：F='Width\* 0.5'。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLocPinY() {#getLocPinY--}
```
public DoubleValue getLocPinY()
```


指定形状针（旋转中心）相对于形状原点的 y 坐标。确定 LocPinY 的默认公式为：F='Height \* 0.5'。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPinPos() {#getPinPos--}
```
public int getPinPos()
```


指定形状的针脚位置

**Returns:**
int
### getPinX() {#getPinX--}
```
public DoubleValue getPinX()
```


指定形状针脚（旋转中心）相对于其父级原点的 x 坐标。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPinY() {#getPinY--}
```
public DoubleValue getPinY()
```


指定形状针脚（旋转中心）相对于其父级原点的 y 坐标。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getResizeMode() {#getResizeMode--}
```
public ResizeMode getResizeMode()
```


指定形状在组中时的当前大小调整行为设置。

**Returns:**
[ResizeMode](../../com.aspose.diagram/resizemode)
### getWidth() {#getWidth--}
```
public DoubleValue getWidth()
```


包含关联形状的宽度（以绘图单位为单位）。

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




### setAngle(DoubleValue value) {#setAngle-com.aspose.diagram.DoubleValue-}
```
public void setAngle(DoubleValue value)
```


有关此属性的描述，请参阅 [getAngle()](../../com.aspose.diagram/xform\#getAngle--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


有关此属性的描述，请参阅 [getDel()](../../com.aspose.diagram/xform\#getDel--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setFlipX(BoolValue value) {#setFlipX-com.aspose.diagram.BoolValue-}
```
public void setFlipX(BoolValue value)
```


有关此属性的描述，请参阅 [getFlipX()](../../com.aspose.diagram/xform\#getFlipX--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setFlipY(BoolValue value) {#setFlipY-com.aspose.diagram.BoolValue-}
```
public void setFlipY(BoolValue value)
```


有关此属性的描述，请参阅 [getFlipY()](../../com.aspose.diagram/xform\#getFlipY--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setHeight(DoubleValue value) {#setHeight-com.aspose.diagram.DoubleValue-}
```
public void setHeight(DoubleValue value)
```


有关此属性的描述，请参阅 [getHeight()](../../com.aspose.diagram/xform\#getHeight--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setLocPinX(DoubleValue value) {#setLocPinX-com.aspose.diagram.DoubleValue-}
```
public void setLocPinX(DoubleValue value)
```


有关此属性的描述，请参阅 [getLocPinX()](../../com.aspose.diagram/xform\#getLocPinX--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setLocPinY(DoubleValue value) {#setLocPinY-com.aspose.diagram.DoubleValue-}
```
public void setLocPinY(DoubleValue value)
```


有关此属性的描述，请参阅 [getLocPinY()](../../com.aspose.diagram/xform\#getLocPinY--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setPinPos(int value) {#setPinPos-int-}
```
public void setPinPos(int value)
```


有关此属性的描述，请参阅 [getPinPos()](../../com.aspose.diagram/xform\#getPinPos--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setPinX(DoubleValue value) {#setPinX-com.aspose.diagram.DoubleValue-}
```
public void setPinX(DoubleValue value)
```


有关此属性的描述，请参阅 [getPinX()](../../com.aspose.diagram/xform\#getPinX--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setPinY(DoubleValue value) {#setPinY-com.aspose.diagram.DoubleValue-}
```
public void setPinY(DoubleValue value)
```


有关此属性的描述，请参阅 [getPinY()](../../com.aspose.diagram/xform\#getPinY--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setResizeMode(ResizeMode value) {#setResizeMode-com.aspose.diagram.ResizeMode-}
```
public void setResizeMode(ResizeMode value)
```


有关此属性的描述，请参阅 [getResizeMode()](../../com.aspose.diagram/xform\#getResizeMode--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ResizeMode](../../com.aspose.diagram/resizemode) |  |

### setWidth(DoubleValue value) {#setWidth-com.aspose.diagram.DoubleValue-}
```
public void setWidth(DoubleValue value)
```


有关此属性的描述，请参阅 [getWidth()](../../com.aspose.diagram/xform\#getWidth--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

