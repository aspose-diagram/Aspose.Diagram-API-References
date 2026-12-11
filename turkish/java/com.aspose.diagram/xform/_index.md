---
title: "XForm"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir şeklin desen kalınlığı ve renk gibi çizgi özelliklerini kontrol eden öğeleri içerir."
type: docs
weight: 474
url: /tr/java/com.aspose.diagram/xform/
---

**Inheritance:**
java.lang.Object
```
public class XForm
```

Bir şeklin çizgi özelliklerini kontrol eden öğeleri içerir, örneğin desen, kalınlık ve renk. Bu öğeler, çizgi uçlarının biçimlendirilip biçimlendirilmediğini (örneğin bir ok başı ile), çizgi ucu biçimlerinin boyutunu, çizgiye uygulanan yuvarlama çemberinin yarıçapını ve çizgi uç stili (yuvarlak veya kare) belirler.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAngle()](#getAngle--) | Şeklin ebeveyniyle ilişkili mevcut dönüş açısını temsil eder. |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getFlipX()](#getFlipX--) | Şeklin yatay olarak çevrilip çevrilmediğini gösterir |
| [getFlipY()](#getFlipY--) | Şeklin dikey olarak çevrilip çevrilmediğini gösterir. |
| [getHeight()](#getHeight--) | Şeklin yüksekliğini çizim birimlerinde belirtir. |
| [getLocPinX()](#getLocPinX--) | Şeklin kökenine göre şeklin piminin (dönme merkezi) x koordinatını belirtir. |
| [getLocPinY()](#getLocPinY--) | Şeklin kökenine göre şeklin piminin (dönme merkezi) y koordinatını belirtir. |
| [getPinPos()](#getPinPos--) | Şeklin pim konumunu belirtir |
| [getPinX()](#getPinX--) | Ebeveynin kökenine göre şeklin piminin (dönme merkezi) x koordinatını belirtir. |
| [getPinY()](#getPinY--) | Ebeveynin kökenine göre şeklin piminin (dönme merkezi) y koordinatını belirtir. |
| [getResizeMode()](#getResizeMode--) | Şeklin bir grup içinde bulunduğunda geçerli yeniden boyutlandırma davranışı ayarını belirtir. |
| [getWidth()](#getWidth--) | İlgili şeklin genişliğini çizim birimlerinde içerir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAngle(DoubleValue value)](#setAngle-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getAngle()](../../com.aspose.diagram/xform\#getAngle--) |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/xform\#getDel--) |
| [setFlipX(BoolValue value)](#setFlipX-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getFlipX()](../../com.aspose.diagram/xform\#getFlipX--) |
| [setFlipY(BoolValue value)](#setFlipY-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getFlipY()](../../com.aspose.diagram/xform\#getFlipY--) |
| [setHeight(DoubleValue value)](#setHeight-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getHeight()](../../com.aspose.diagram/xform\#getHeight--) |
| [setLocPinX(DoubleValue value)](#setLocPinX-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getLocPinX()](../../com.aspose.diagram/xform\#getLocPinX--) |
| [setLocPinY(DoubleValue value)](#setLocPinY-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getLocPinY()](../../com.aspose.diagram/xform\#getLocPinY--) |
| [setPinPos(int value)](#setPinPos-int-) | Bu özelliğin açıklaması için lütfen [getPinPos()](../../com.aspose.diagram/xform\#getPinPos--) |
| [setPinX(DoubleValue value)](#setPinX-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getPinX()](../../com.aspose.diagram/xform\#getPinX--) |
| [setPinY(DoubleValue value)](#setPinY-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getPinY()](../../com.aspose.diagram/xform\#getPinY--) adresine bakın. |
| [setResizeMode(ResizeMode value)](#setResizeMode-com.aspose.diagram.ResizeMode-) | Bu özelliğin açıklaması için lütfen [getResizeMode()](../../com.aspose.diagram/xform\#getResizeMode--) adresine bakın. |
| [setWidth(DoubleValue value)](#setWidth-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getWidth()](../../com.aspose.diagram/xform\#getWidth--) adresine bakın. |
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
### getAngle() {#getAngle--}
```
public DoubleValue getAngle()
```


Şeklin ebeveyniyle ilişkili mevcut dönüş açısını temsil eder.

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


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getFlipX() {#getFlipX--}
```
public BoolValue getFlipX()
```


Şeklin yatay olarak çevrilip çevrilmediğini gösterir

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getFlipY() {#getFlipY--}
```
public BoolValue getFlipY()
```


Şeklin dikey olarak çevrilip çevrilmediğini gösterir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getHeight() {#getHeight--}
```
public DoubleValue getHeight()
```


Şeklin yüksekliğini çizim birimlerinde belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLocPinX() {#getLocPinX--}
```
public DoubleValue getLocPinX()
```


Şeklin kökenine göre şeklin piminin (dönme merkezi) x koordinatını belirtir. LocPinX'i belirlemek için varsayılan formül: F='Width\* 0.5'.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLocPinY() {#getLocPinY--}
```
public DoubleValue getLocPinY()
```


Şeklin kökenine göre şeklin piminin (dönme merkezi) y koordinatını belirtir. LocPinY'i belirlemek için varsayılan formül: F='Height \* 0.5'.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPinPos() {#getPinPos--}
```
public int getPinPos()
```


Şeklin pim konumunu belirtir

**Returns:**
int
### getPinX() {#getPinX--}
```
public DoubleValue getPinX()
```


Ebeveynin kökenine göre şeklin piminin (dönme merkezi) x koordinatını belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPinY() {#getPinY--}
```
public DoubleValue getPinY()
```


Ebeveynin kökenine göre şeklin piminin (dönme merkezi) y koordinatını belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getResizeMode() {#getResizeMode--}
```
public ResizeMode getResizeMode()
```


Şeklin bir grup içinde bulunduğunda geçerli yeniden boyutlandırma davranışı ayarını belirtir.

**Returns:**
[ResizeMode](../../com.aspose.diagram/resizemode)
### getWidth() {#getWidth--}
```
public DoubleValue getWidth()
```


İlgili şeklin genişliğini çizim birimlerinde içerir.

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


Bu özelliğin açıklaması için lütfen [getAngle()](../../com.aspose.diagram/xform\#getAngle--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/xform\#getDel--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setFlipX(BoolValue value) {#setFlipX-com.aspose.diagram.BoolValue-}
```
public void setFlipX(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getFlipX()](../../com.aspose.diagram/xform\#getFlipX--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setFlipY(BoolValue value) {#setFlipY-com.aspose.diagram.BoolValue-}
```
public void setFlipY(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getFlipY()](../../com.aspose.diagram/xform\#getFlipY--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setHeight(DoubleValue value) {#setHeight-com.aspose.diagram.DoubleValue-}
```
public void setHeight(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getHeight()](../../com.aspose.diagram/xform\#getHeight--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setLocPinX(DoubleValue value) {#setLocPinX-com.aspose.diagram.DoubleValue-}
```
public void setLocPinX(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getLocPinX()](../../com.aspose.diagram/xform\#getLocPinX--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setLocPinY(DoubleValue value) {#setLocPinY-com.aspose.diagram.DoubleValue-}
```
public void setLocPinY(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getLocPinY()](../../com.aspose.diagram/xform\#getLocPinY--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setPinPos(int value) {#setPinPos-int-}
```
public void setPinPos(int value)
```


Bu özelliğin açıklaması için lütfen [getPinPos()](../../com.aspose.diagram/xform\#getPinPos--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPinX(DoubleValue value) {#setPinX-com.aspose.diagram.DoubleValue-}
```
public void setPinX(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getPinX()](../../com.aspose.diagram/xform\#getPinX--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setPinY(DoubleValue value) {#setPinY-com.aspose.diagram.DoubleValue-}
```
public void setPinY(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getPinY()](../../com.aspose.diagram/xform\#getPinY--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setResizeMode(ResizeMode value) {#setResizeMode-com.aspose.diagram.ResizeMode-}
```
public void setResizeMode(ResizeMode value)
```


Bu özelliğin açıklaması için lütfen [getResizeMode()](../../com.aspose.diagram/xform\#getResizeMode--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ResizeMode](../../com.aspose.diagram/resizemode) |  |

### setWidth(DoubleValue value) {#setWidth-com.aspose.diagram.DoubleValue-}
```
public void setWidth(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getWidth()](../../com.aspose.diagram/xform\#getWidth--) adresine bakın.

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

