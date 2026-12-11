---
title: "Line"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir şekil hakkında genel konumlandırma bilgilerini belirten öğeleri içerir."
type: docs
weight: 231
url: /tr/java/com.aspose.diagram/line/
---

**Inheritance:**
java.lang.Object
```
public class Line
```

Bir şekil hakkında genel konumlandırma bilgilerini belirten öğeleri içerir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBeginArrow()](#getBeginArrow--) | Indicates whether a line has an arrowhead or other line end format at its first vertex. |
| [getBeginArrowSize()](#getBeginArrowSize--) | Determines the size of the arrowhead at the beginning of the line. |
| [getClass()](#getClass--) |  |
| [getCompoundType()](#getCompoundType--) | Specifies the line CompoundType of the shape. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getEndArrow()](#getEndArrow--) | Indicates whether a line has an arrowhead or other line-end format at its last vertex. |
| [getEndArrowSize()](#getEndArrowSize--) | Specifies the size of the arrowhead at the end of the line. |
| [getGradientLine()](#getGradientLine--) | Contains the current gradient line formatting values for the shape |
| [getLineCap()](#getLineCap--) | Specifies whether a line has rounded or square line ends. |
| [getLineColor()](#getLineColor--) | Specifies the line color of the shape. |
| [getLineColorTrans()](#getLineColorTrans--) | Bir şeklin çizgi renginin şeffaflık seviyesini, 0 (opak) ile 1 (tamamen şeffaf) arasında belirtir. |
| [getLinePattern()](#getLinePattern--) | Şeklin çizgi desenini belirtir |
| [getLineWeight()](#getLineWeight--) | Bir şeklin çizgi kalınlığını belirtir. |
| [getRounding()](#getRounding--) | Bir yolun iki ardışık segmentinin buluştuğu yerde uygulanan yuvarlama yayının yarıçapını belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBeginArrow(IntValue value)](#setBeginArrow-com.aspose.diagram.IntValue-) | Bu özelliğin açıklaması için lütfen [getBeginArrow()](../../com.aspose.diagram/line\#getBeginArrow--) adresine bakın |
| [setBeginArrowSize(ArrowSize value)](#setBeginArrowSize-com.aspose.diagram.ArrowSize-) | Bu özelliğin açıklaması için lütfen [getBeginArrowSize()](../../com.aspose.diagram/line\#getBeginArrowSize--) adresine bakın |
| [setCompoundType(CompoundType value)](#setCompoundType-com.aspose.diagram.CompoundType-) | Bu özelliğin açıklaması için lütfen [getCompoundType()](../../com.aspose.diagram/line\#getCompoundType--) adresine bakın |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/line\#getDel--) adresine bakın |
| [setEndArrow(IntValue value)](#setEndArrow-com.aspose.diagram.IntValue-) | Bu özelliğin açıklaması için lütfen [getEndArrow()](../../com.aspose.diagram/line\#getEndArrow--) adresine bakın |
| [setEndArrowSize(ArrowSize value)](#setEndArrowSize-com.aspose.diagram.ArrowSize-) | Bu özelliğin açıklaması için lütfen [getEndArrowSize()](../../com.aspose.diagram/line\#getEndArrowSize--) adresine bakın |
| [setLineCap(BoolValue value)](#setLineCap-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getLineCap()](../../com.aspose.diagram/line\#getLineCap--) adresine bakın |
| [setLineColor(ColorValue value)](#setLineColor-com.aspose.diagram.ColorValue-) | Bu özelliğin açıklaması için lütfen [getLineColor()](../../com.aspose.diagram/line\#getLineColor--) adresine bakın |
| [setLineColorTrans(DoubleValue value)](#setLineColorTrans-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getLineColorTrans()](../../com.aspose.diagram/line\#getLineColorTrans--) adresine bakın |
| [setLinePattern(LinePattern value)](#setLinePattern-com.aspose.diagram.LinePattern-) | Bu özelliğin açıklaması için lütfen [getLinePattern()](../../com.aspose.diagram/line\#getLinePattern--) adresine bakın |
| [setLineWeight(DoubleValue value)](#setLineWeight-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getLineWeight()](../../com.aspose.diagram/line\#getLineWeight--) adresine bakın |
| [setRounding(DoubleValue value)](#setRounding-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getRounding()](../../com.aspose.diagram/line\#getRounding--) adresine bakın |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Bu örneğin derin bir kopyasını oluşturur.

**Returns:**
java.lang.Object -
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getBeginArrow() {#getBeginArrow--}
```
public IntValue getBeginArrow()
```


Bir çizginin ilk köşesinde ok ucu veya başka bir çizgi uç formatı olup olmadığını gösterir. 0 ile 45 arasında bir sayı girin veya özel bir çizgi ucu adıyla USE işlevini kullanın.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getBeginArrowSize() {#getBeginArrowSize--}
```
public ArrowSize getBeginArrowSize()
```


Çizginin başlangıcındaki ok ucunun boyutunu belirler. 0 ile 6 arasında bir sayı girin.

**Returns:**
[ArrowSize](../../com.aspose.diagram/arrowsize)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompoundType() {#getCompoundType--}
```
public CompoundType getCompoundType()
```


Specifies the line CompoundType of the shape.

**Returns:**
[CompoundType](../../com.aspose.diagram/compoundtype)
### getDel() {#getDel--}
```
public int getDel()
```


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getEndArrow() {#getEndArrow--}
```
public IntValue getEndArrow()
```


Indicates whether a line has an arrowhead or other line-end format at its last vertex.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getEndArrowSize() {#getEndArrowSize--}
```
public ArrowSize getEndArrowSize()
```


Specifies the size of the arrowhead at the end of the line.

**Returns:**
[ArrowSize](../../com.aspose.diagram/arrowsize)
### getGradientLine() {#getGradientLine--}
```
public GradientFill getGradientLine()
```


Contains the current gradient line formatting values for the shape

**Returns:**
[GradientFill](../../com.aspose.diagram/gradientfill)
### getLineCap() {#getLineCap--}
```
public BoolValue getLineCap()
```


Specifies whether a line has rounded or square line ends.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLineColor() {#getLineColor--}
```
public ColorValue getLineColor()
```


Specifies the line color of the shape.

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getLineColorTrans() {#getLineColorTrans--}
```
public DoubleValue getLineColorTrans()
```


Bir şeklin çizgi renginin şeffaflık seviyesini, 0 (opak) ile 1 (tamamen şeffaf) arasında belirtir. Varsayılan değer 0'dır.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLinePattern() {#getLinePattern--}
```
public LinePattern getLinePattern()
```


Şeklin çizgi desenini belirtir

**Returns:**
[LinePattern](../../com.aspose.diagram/linepattern)
### getLineWeight() {#getLineWeight--}
```
public DoubleValue getLineWeight()
```


Bir şeklin çizgi kalınlığını belirtir. Çizgi kalınlığı, çizimin ölçeğinden bağımsızdır. Çizim ölçeklendirildiğinde, çizgi kalınlığı aynı kalır.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getRounding() {#getRounding--}
```
public DoubleValue getRounding()
```


Bir yolun iki ardışık segmentinin buluştuğu yerde uygulanan yuvarlama yayının yarıçapını belirtir. Örneğin, yuvarlama bir dikdörtgene yuvarlatılmış köşeler vermek için kullanılabilir.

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




### setBeginArrow(IntValue value) {#setBeginArrow-com.aspose.diagram.IntValue-}
```
public void setBeginArrow(IntValue value)
```


Bu özelliğin açıklaması için lütfen [getBeginArrow()](../../com.aspose.diagram/line\#getBeginArrow--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setBeginArrowSize(ArrowSize value) {#setBeginArrowSize-com.aspose.diagram.ArrowSize-}
```
public void setBeginArrowSize(ArrowSize value)
```


Bu özelliğin açıklaması için lütfen [getBeginArrowSize()](../../com.aspose.diagram/line\#getBeginArrowSize--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ArrowSize](../../com.aspose.diagram/arrowsize) |  |

### setCompoundType(CompoundType value) {#setCompoundType-com.aspose.diagram.CompoundType-}
```
public void setCompoundType(CompoundType value)
```


Bu özelliğin açıklaması için lütfen [getCompoundType()](../../com.aspose.diagram/line\#getCompoundType--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [CompoundType](../../com.aspose.diagram/compoundtype) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/line\#getDel--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setEndArrow(IntValue value) {#setEndArrow-com.aspose.diagram.IntValue-}
```
public void setEndArrow(IntValue value)
```


Bu özelliğin açıklaması için lütfen [getEndArrow()](../../com.aspose.diagram/line\#getEndArrow--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setEndArrowSize(ArrowSize value) {#setEndArrowSize-com.aspose.diagram.ArrowSize-}
```
public void setEndArrowSize(ArrowSize value)
```


Bu özelliğin açıklaması için lütfen [getEndArrowSize()](../../com.aspose.diagram/line\#getEndArrowSize--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ArrowSize](../../com.aspose.diagram/arrowsize) |  |

### setLineCap(BoolValue value) {#setLineCap-com.aspose.diagram.BoolValue-}
```
public void setLineCap(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getLineCap()](../../com.aspose.diagram/line\#getLineCap--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setLineColor(ColorValue value) {#setLineColor-com.aspose.diagram.ColorValue-}
```
public void setLineColor(ColorValue value)
```


Bu özelliğin açıklaması için lütfen [getLineColor()](../../com.aspose.diagram/line\#getLineColor--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setLineColorTrans(DoubleValue value) {#setLineColorTrans-com.aspose.diagram.DoubleValue-}
```
public void setLineColorTrans(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getLineColorTrans()](../../com.aspose.diagram/line\#getLineColorTrans--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setLinePattern(LinePattern value) {#setLinePattern-com.aspose.diagram.LinePattern-}
```
public void setLinePattern(LinePattern value)
```


Bu özelliğin açıklaması için lütfen [getLinePattern()](../../com.aspose.diagram/line\#getLinePattern--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [LinePattern](../../com.aspose.diagram/linepattern) |  |

### setLineWeight(DoubleValue value) {#setLineWeight-com.aspose.diagram.DoubleValue-}
```
public void setLineWeight(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getLineWeight()](../../com.aspose.diagram/line\#getLineWeight--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setRounding(DoubleValue value) {#setRounding-com.aspose.diagram.DoubleValue-}
```
public void setRounding(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getRounding()](../../com.aspose.diagram/line\#getRounding--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

