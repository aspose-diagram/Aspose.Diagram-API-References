---
title: "Dolgu"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Şekil ve şeklin gölgesi için desen ön plan rengi ve arka plan rengi dahil olmak üzere mevcut dolgu biçimlendirme değerlerini içerir."
type: docs
weight: 163
url: /tr/java/com.aspose.diagram/fill/
---

**Inheritance:**
java.lang.Object
```
public class Fill
```

Şeklin ve şeklin gölgesinin mevcut dolgu biçimlendirme değerlerini, desen, ön plan rengi ve arka plan rengi dahil, içerir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getFillBkgnd()](#getFillBkgnd--) | Şeklin dolgu deseninin arka planı için kullanılan rengi belirtir. |
| [getFillBkgndTrans()](#getFillBkgndTrans--) | Şeklin dolgu deseninin arka plan (dolgu) rengi için şeffaflık seviyesini, 0 (tamamen opak) ile 1 (tamamen şeffaf) arasında belirtir. |
| [getFillForegnd()](#getFillForegnd--) | Şeklin dolgu deseninin ön plan (çizgi) rengi için kullanılan rengi belirtir. |
| [getFillForegndTrans()](#getFillForegndTrans--) | Şeklin dolgu deseninin ön plan (dolgu) rengi için şeffaflık seviyesini, 0 (tamamen opak) ile 1 (tamamen şeffaf) arasında belirtir. |
| [getFillPattern()](#getFillPattern--) | Şekil için dolgu desenini belirtir. |
| [getGradientFill()](#getGradientFill--) | Şekil için mevcut degrade dolgu biçimlendirme değerlerini içerir |
| [getShapeShdwBlur()](#getShapeShdwBlur--) | Bir şeklin gölge bulanıklık boyutunu belirtir. |
| [getShapeShdwObliqueAngle()](#getShapeShdwObliqueAngle--) | Bir şeklin gölgesinin eğik yön açısını belirtir. |
| [getShapeShdwOffsetX()](#getShapeShdwOffsetX--) | Bir şeklin gölgesinin şekilden yatay olarak kaydırıldığı mesafeyi sayfa birimlerinde belirler. |
| [getShapeShdwOffsetY()](#getShapeShdwOffsetY--) | Bir şeklin gölgesinin şekilden dikey olarak kaydırıldığı mesafeyi sayfa birimlerinde belirler. |
| [getShapeShdwScaleFactor()](#getShapeShdwScaleFactor--) | Bir şeklin gölgesinin büyütülebileceği veya küçültülebileceği yüzdeyi belirtir. |
| [getShapeShdwShow()](#getShapeShdwShow--) | Bir şekil için gölge tipini belirtir. |
| [getShapeShdwType()](#getShapeShdwType--) | Bir şekil için gölge tipini belirtir. |
| [getShdwBkgnd()](#getShdwBkgnd--) | Şeklin düşen gölge dolgu deseninin arka plan (dolgu) için kullanılan rengi belirtir. |
| [getShdwBkgndTrans()](#getShdwBkgndTrans--) | Şeklin düşen gölge dolgu deseninin arka plan (dolgu) için şeffaflık seviyesini, 0.0 (tamamen opak) ile 1.0 (tamamen şeffaf) arasında belirtir. |
| [getShdwForegnd()](#getShdwForegnd--) | Şeklin düşen gölge dolgu deseninin ön plan (çizgi) için kullanılan rengi belirtir. |
| [getShdwForegndTrans()](#getShdwForegndTrans--) | Şeklin düşen gölge dolgu deseninin ön plan (çizgi) için şeffaflık seviyesini, 0.0 (tamamen opak) ile 1.0 (tamamen şeffaf) arasında belirtir. |
| [getShdwPattern()](#getShdwPattern--) | Bir şeklin gölgesi için dolgu desenini belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/fill\#getDel--) adresine bakın. |
| [setFillBkgnd(ColorValue value)](#setFillBkgnd-com.aspose.diagram.ColorValue-) | Bu özelliğin açıklaması için lütfen [getFillBkgnd()](../../com.aspose.diagram/fill\#getFillBkgnd--) adresine bakın. |
| [setFillBkgndTrans(DoubleValue value)](#setFillBkgndTrans-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getFillBkgndTrans()](../../com.aspose.diagram/fill\#getFillBkgndTrans--) adresine bakın. |
| [setFillForegnd(ColorValue value)](#setFillForegnd-com.aspose.diagram.ColorValue-) | Bu özelliğin açıklaması için lütfen [getFillForegnd()](../../com.aspose.diagram/fill\#getFillForegnd--) adresine bakın. |
| [setFillForegndTrans(DoubleValue value)](#setFillForegndTrans-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getFillForegndTrans()](../../com.aspose.diagram/fill\#getFillForegndTrans--) adresine bakın. |
| [setFillPattern(IntValue value)](#setFillPattern-com.aspose.diagram.IntValue-) | Bu özelliğin açıklaması için lütfen [getFillPattern()](../../com.aspose.diagram/fill\#getFillPattern--) adresine bakın. |
| [setShapeShdwBlur(DoubleValue value)](#setShapeShdwBlur-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getShapeShdwBlur()](../../com.aspose.diagram/fill\#getShapeShdwBlur--) adresine bakın. |
| [setShapeShdwObliqueAngle(DoubleValue value)](#setShapeShdwObliqueAngle-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getShapeShdwObliqueAngle()](../../com.aspose.diagram/fill\#getShapeShdwObliqueAngle--) adresine bakın. |
| [setShapeShdwOffsetX(DoubleValue value)](#setShapeShdwOffsetX-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getShapeShdwOffsetX()](../../com.aspose.diagram/fill\#getShapeShdwOffsetX--) adresine bakın. |
| [setShapeShdwOffsetY(DoubleValue value)](#setShapeShdwOffsetY-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getShapeShdwOffsetY()](../../com.aspose.diagram/fill\#getShapeShdwOffsetY--) adresine bakın. |
| [setShapeShdwScaleFactor(DoubleValue value)](#setShapeShdwScaleFactor-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getShapeShdwScaleFactor()](../../com.aspose.diagram/fill\#getShapeShdwScaleFactor--) adresine bakın. |
| [setShapeShdwShow(ShapeShdwShow value)](#setShapeShdwShow-com.aspose.diagram.ShapeShdwShow-) | Bu özelliğin açıklaması için lütfen [getShapeShdwShow()](../../com.aspose.diagram/fill\#getShapeShdwShow--) adresine bakın. |
| [setShapeShdwType(ShapeShdwType value)](#setShapeShdwType-com.aspose.diagram.ShapeShdwType-) | Bu özelliğin açıklaması için lütfen [getShapeShdwType()](../../com.aspose.diagram/fill\#getShapeShdwType--) adresine bakın. |
| [setShdwBkgnd(ColorValue value)](#setShdwBkgnd-com.aspose.diagram.ColorValue-) | Bu özelliğin açıklaması için lütfen [getShdwBkgnd()](../../com.aspose.diagram/fill\#getShdwBkgnd--) adresine bakın. |
| [setShdwBkgndTrans(DoubleValue value)](#setShdwBkgndTrans-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getShdwBkgndTrans()](../../com.aspose.diagram/fill\#getShdwBkgndTrans--) adresine bakın. |
| [setShdwForegnd(ColorValue value)](#setShdwForegnd-com.aspose.diagram.ColorValue-) | Bu özelliğin açıklaması için lütfen [getShdwForegnd()](../../com.aspose.diagram/fill\#getShdwForegnd--) adresine bakın. |
| [setShdwForegndTrans(DoubleValue value)](#setShdwForegndTrans-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getShdwForegndTrans()](../../com.aspose.diagram/fill\#getShdwForegndTrans--) adresine bakın. |
| [setShdwPattern(IntValue value)](#setShdwPattern-com.aspose.diagram.IntValue-) | Bu özelliğin açıklaması için lütfen bakınız [getShdwPattern()](../../com.aspose.diagram/fill\#getShdwPattern--) |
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


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getFillBkgnd() {#getFillBkgnd--}
```
public ColorValue getFillBkgnd()
```


Şeklin dolgu deseninin arka planı için kullanılan rengi belirtir.

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getFillBkgndTrans() {#getFillBkgndTrans--}
```
public DoubleValue getFillBkgndTrans()
```


Şeklin dolgu deseninin arka plan (dolgu) rengi için şeffaflık seviyesini, 0 (tamamen opak) ile 1 (tamamen şeffaf) arasında belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getFillForegnd() {#getFillForegnd--}
```
public ColorValue getFillForegnd()
```


Şeklin dolgu deseninin ön plan (çizgi) rengi için kullanılan rengi belirtir.

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getFillForegndTrans() {#getFillForegndTrans--}
```
public DoubleValue getFillForegndTrans()
```


Şeklin dolgu deseninin ön plan (dolgu) rengi için şeffaflık seviyesini, 0 (tamamen opak) ile 1 (tamamen şeffaf) arasında belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getFillPattern() {#getFillPattern--}
```
public IntValue getFillPattern()
```


Şekil için dolgu desenini belirtir.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getGradientFill() {#getGradientFill--}
```
public GradientFill getGradientFill()
```


Şekil için mevcut degrade dolgu biçimlendirme değerlerini içerir

**Returns:**
[GradientFill](../../com.aspose.diagram/gradientfill)
### getShapeShdwBlur() {#getShapeShdwBlur--}
```
public DoubleValue getShapeShdwBlur()
```


Bir şeklin gölge bulanıklık boyutunu belirtir. Şu anda bulanıklık çizemiyor, ancak vsdx dosyasından ayrıştırabilir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShapeShdwObliqueAngle() {#getShapeShdwObliqueAngle--}
```
public DoubleValue getShapeShdwObliqueAngle()
```


Bir şeklin gölgesinin eğik yön açısını belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShapeShdwOffsetX() {#getShapeShdwOffsetX--}
```
public DoubleValue getShapeShdwOffsetX()
```


Bir şeklin gölgesinin şekilden yatay olarak kaydırıldığı mesafeyi sayfa birimlerinde belirler.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShapeShdwOffsetY() {#getShapeShdwOffsetY--}
```
public DoubleValue getShapeShdwOffsetY()
```


Bir şeklin gölgesinin şekilden dikey olarak kaydırıldığı mesafeyi sayfa birimlerinde belirler.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShapeShdwScaleFactor() {#getShapeShdwScaleFactor--}
```
public DoubleValue getShapeShdwScaleFactor()
```


Bir şeklin gölgesinin büyütülebileceği veya küçültülebileceği yüzdeyi belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShapeShdwShow() {#getShapeShdwShow--}
```
public ShapeShdwShow getShapeShdwShow()
```


Bir şekil için gölge tipini belirtir.

**Returns:**
[ShapeShdwShow](../../com.aspose.diagram/shapeshdwshow)
### getShapeShdwType() {#getShapeShdwType--}
```
public ShapeShdwType getShapeShdwType()
```


Bir şekil için gölge tipini belirtir.

**Returns:**
[ShapeShdwType](../../com.aspose.diagram/shapeshdwtype)
### getShdwBkgnd() {#getShdwBkgnd--}
```
public ColorValue getShdwBkgnd()
```


Şeklin düşen gölge dolgu deseninin arka plan (dolgu) için kullanılan rengi belirtir.

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getShdwBkgndTrans() {#getShdwBkgndTrans--}
```
public DoubleValue getShdwBkgndTrans()
```


Şeklin düşen gölge dolgu deseninin arka plan (dolgu) için şeffaflık seviyesini, 0.0 (tamamen opak) ile 1.0 (tamamen şeffaf) arasında belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwForegnd() {#getShdwForegnd--}
```
public ColorValue getShdwForegnd()
```


Şeklin düşen gölge dolgu deseninin ön plan (çizgi) için kullanılan rengi belirtir.

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getShdwForegndTrans() {#getShdwForegndTrans--}
```
public DoubleValue getShdwForegndTrans()
```


Şeklin düşen gölge dolgu deseninin ön plan (çizgi) için şeffaflık seviyesini, 0.0 (tamamen opak) ile 1.0 (tamamen şeffaf) arasında belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwPattern() {#getShdwPattern--}
```
public IntValue getShdwPattern()
```


Bir şeklin gölgesi için dolgu desenini belirtir.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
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


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/fill\#getDel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setFillBkgnd(ColorValue value) {#setFillBkgnd-com.aspose.diagram.ColorValue-}
```
public void setFillBkgnd(ColorValue value)
```


Bu özelliğin açıklaması için lütfen [getFillBkgnd()](../../com.aspose.diagram/fill\#getFillBkgnd--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setFillBkgndTrans(DoubleValue value) {#setFillBkgndTrans-com.aspose.diagram.DoubleValue-}
```
public void setFillBkgndTrans(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getFillBkgndTrans()](../../com.aspose.diagram/fill\#getFillBkgndTrans--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setFillForegnd(ColorValue value) {#setFillForegnd-com.aspose.diagram.ColorValue-}
```
public void setFillForegnd(ColorValue value)
```


Bu özelliğin açıklaması için lütfen [getFillForegnd()](../../com.aspose.diagram/fill\#getFillForegnd--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setFillForegndTrans(DoubleValue value) {#setFillForegndTrans-com.aspose.diagram.DoubleValue-}
```
public void setFillForegndTrans(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getFillForegndTrans()](../../com.aspose.diagram/fill\#getFillForegndTrans--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setFillPattern(IntValue value) {#setFillPattern-com.aspose.diagram.IntValue-}
```
public void setFillPattern(IntValue value)
```


Bu özelliğin açıklaması için lütfen [getFillPattern()](../../com.aspose.diagram/fill\#getFillPattern--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setShapeShdwBlur(DoubleValue value) {#setShapeShdwBlur-com.aspose.diagram.DoubleValue-}
```
public void setShapeShdwBlur(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getShapeShdwBlur()](../../com.aspose.diagram/fill\#getShapeShdwBlur--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setShapeShdwObliqueAngle(DoubleValue value) {#setShapeShdwObliqueAngle-com.aspose.diagram.DoubleValue-}
```
public void setShapeShdwObliqueAngle(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getShapeShdwObliqueAngle()](../../com.aspose.diagram/fill\#getShapeShdwObliqueAngle--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setShapeShdwOffsetX(DoubleValue value) {#setShapeShdwOffsetX-com.aspose.diagram.DoubleValue-}
```
public void setShapeShdwOffsetX(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getShapeShdwOffsetX()](../../com.aspose.diagram/fill\#getShapeShdwOffsetX--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setShapeShdwOffsetY(DoubleValue value) {#setShapeShdwOffsetY-com.aspose.diagram.DoubleValue-}
```
public void setShapeShdwOffsetY(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getShapeShdwOffsetY()](../../com.aspose.diagram/fill\#getShapeShdwOffsetY--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setShapeShdwScaleFactor(DoubleValue value) {#setShapeShdwScaleFactor-com.aspose.diagram.DoubleValue-}
```
public void setShapeShdwScaleFactor(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getShapeShdwScaleFactor()](../../com.aspose.diagram/fill\#getShapeShdwScaleFactor--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setShapeShdwShow(ShapeShdwShow value) {#setShapeShdwShow-com.aspose.diagram.ShapeShdwShow-}
```
public void setShapeShdwShow(ShapeShdwShow value)
```


Bu özelliğin açıklaması için lütfen [getShapeShdwShow()](../../com.aspose.diagram/fill\#getShapeShdwShow--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ShapeShdwShow](../../com.aspose.diagram/shapeshdwshow) |  |

### setShapeShdwType(ShapeShdwType value) {#setShapeShdwType-com.aspose.diagram.ShapeShdwType-}
```
public void setShapeShdwType(ShapeShdwType value)
```


Bu özelliğin açıklaması için lütfen [getShapeShdwType()](../../com.aspose.diagram/fill\#getShapeShdwType--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ShapeShdwType](../../com.aspose.diagram/shapeshdwtype) |  |

### setShdwBkgnd(ColorValue value) {#setShdwBkgnd-com.aspose.diagram.ColorValue-}
```
public void setShdwBkgnd(ColorValue value)
```


Bu özelliğin açıklaması için lütfen [getShdwBkgnd()](../../com.aspose.diagram/fill\#getShdwBkgnd--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setShdwBkgndTrans(DoubleValue value) {#setShdwBkgndTrans-com.aspose.diagram.DoubleValue-}
```
public void setShdwBkgndTrans(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getShdwBkgndTrans()](../../com.aspose.diagram/fill\#getShdwBkgndTrans--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setShdwForegnd(ColorValue value) {#setShdwForegnd-com.aspose.diagram.ColorValue-}
```
public void setShdwForegnd(ColorValue value)
```


Bu özelliğin açıklaması için lütfen [getShdwForegnd()](../../com.aspose.diagram/fill\#getShdwForegnd--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setShdwForegndTrans(DoubleValue value) {#setShdwForegndTrans-com.aspose.diagram.DoubleValue-}
```
public void setShdwForegndTrans(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getShdwForegndTrans()](../../com.aspose.diagram/fill\#getShdwForegndTrans--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setShdwPattern(IntValue value) {#setShdwPattern-com.aspose.diagram.IntValue-}
```
public void setShdwPattern(IntValue value)
```


Bu özelliğin açıklaması için lütfen bakınız [getShdwPattern()](../../com.aspose.diagram/fill\#getShdwPattern--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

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

