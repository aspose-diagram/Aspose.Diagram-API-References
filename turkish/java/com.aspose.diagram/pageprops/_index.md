---
title: "PageProps"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Sayfa genişliği, yüksekliği ve ölçeği gibi sayfa özelliklerini kontrol eden hücreleri içerir."
type: docs
weight: 286
url: /tr/java/com.aspose.diagram/pageprops/
---

**Inheritance:**
java.lang.Object
```
public class PageProps
```

Sayfa genişliği, yüksekliği ve ölçeği gibi sayfa özelliklerini kontrol eden hücreleri içerir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getDrawingResizeType()](#getDrawingResizeType--) | Çizim sayfasının diyagrama sığacak şekilde otomatik olarak yeniden boyutlandırılıp boyutlandırılmayacağını belirler. |
| [getDrawingScale()](#getDrawingScale--) | Geçerli çizim ölçeğindeki çizim biriminin değerini temsil eder. |
| [getDrawingScaleType()](#getDrawingScaleType--) | Bir sayfa için kullanılacak çizim ölçeği türünü belirtir. |
| [getDrawingSizeType()](#getDrawingSizeType--) | Bir sayfanın çizim boyutunu belirtir. |
| [getInhibitSnap()](#getInhibitSnap--) | Ön plan sayfasındaki şekillerin sayfadaki diğer nesnelere ve arka plan sayfasındaki şekillere tutunup tutunmayacağını belirtir. |
| [getPageHeight()](#getPageHeight--) | Sayfanın yüksekliğini çizim birimleriyle belirtir. |
| [getPageScale()](#getPageScale--) | Geçerli çizim ölçeğindeki varsayılan sayfa biriminin değerini belirtir. |
| [getPageWidth()](#getPageWidth--) | Sayfanın genişliğini çizim birimleriyle belirtir. |
| [getShdwObliqueAngle()](#getShdwObliqueAngle--) | Varsayılan sayfa gölge türü uygulandığında eğik yön açısını belirten bir sayıyı içerir. |
| [getShdwOffsetX()](#getShdwOffsetX--) | Bir şeklin düşen gölgesinin şekilden yatay olarak ne kadar uzaklıkta olduğunu sayfa birimleriyle belirtir. |
| [getShdwOffsetY()](#getShdwOffsetY--) | Bir şeklin düşen gölgesinin şekilden dikey olarak ne kadar uzaklıkta olduğunu sayfa birimleriyle belirtir. |
| [getShdwScaleFactor()](#getShdwScaleFactor--) | Bir şeklin gölgesini büyütmek veya küçültmek için yüzdeyi belirtir. |
| [getShdwType()](#getShdwType--) | Bir sayfa için varsayılan gölge tipini gösterir. |
| [getUIVisibility()](#getUIVisibility--) | Sayfa adının kullanıcı arayüzünde (UI) gösterilip gösterilmeyeceğini belirler. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/pageprops\#getDel--) adresine bakın. |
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
### getDrawingResizeType() {#getDrawingResizeType--}
```
public DrawingResizeType getDrawingResizeType()
```


Çizim sayfasının diyagrama sığacak şekilde otomatik olarak yeniden boyutlandırılıp boyutlandırılmayacağını belirler.

**Returns:**
[DrawingResizeType](../../com.aspose.diagram/drawingresizetype)
### getDrawingScale() {#getDrawingScale--}
```
public DoubleValue getDrawingScale()
```


Geçerli çizim ölçeğindeki çizim biriminin değerini temsil eder. Sayfa için çizim ölçeği, PageScale öğesinde bulunan sayfa biriminin çizim birimine oranıdır. Bu öğenin birimleri, sayfa için varsayılan uzunluk (DL) birimlerini belirler.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDrawingScaleType() {#getDrawingScaleType--}
```
public DrawingScaleType getDrawingScaleType()
```


Bir sayfa için kullanılacak çizim ölçeği türünü belirtir.

**Returns:**
[DrawingScaleType](../../com.aspose.diagram/drawingscaletype)
### getDrawingSizeType() {#getDrawingSizeType--}
```
public DrawingSizeType getDrawingSizeType()
```


Bir sayfanın çizim boyutunu belirtir.

**Returns:**
[DrawingSizeType](../../com.aspose.diagram/drawingsizetype)
### getInhibitSnap() {#getInhibitSnap--}
```
public BoolValue getInhibitSnap()
```


Ön plan sayfasındaki şekillerin sayfadaki diğer nesnelere ve arka plan sayfasındaki şekillere tutunup tutunmayacağını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPageHeight() {#getPageHeight--}
```
public DoubleValue getPageHeight()
```


Sayfanın yüksekliğini çizim birimleriyle belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageScale() {#getPageScale--}
```
public DoubleValue getPageScale()
```


Geçerli çizim ölçeğindeki varsayılan sayfa biriminin değerini belirtir. Sayfa için çizim ölçeği, PageScale öğesindeki sayfa biriminin DrawingScale öğesinde gösterilen çizim birimine oranıdır.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageWidth() {#getPageWidth--}
```
public DoubleValue getPageWidth()
```


Sayfanın genişliğini çizim birimleriyle belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwObliqueAngle() {#getShdwObliqueAngle--}
```
public DoubleValue getShdwObliqueAngle()
```


Varsayılan sayfa gölge türü uygulandığında eğik yön açısını belirten bir sayıyı içerir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwOffsetX() {#getShdwOffsetX--}
```
public DoubleValue getShdwOffsetX()
```


Bir şeklin düşen gölgesinin şekilden yatay olarak ne kadar uzaklıkta olduğunu sayfa birimleriyle belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwOffsetY() {#getShdwOffsetY--}
```
public DoubleValue getShdwOffsetY()
```


Bir şeklin düşen gölgesinin şekilden dikey olarak ne kadar uzaklıkta olduğunu sayfa birimleriyle belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwScaleFactor() {#getShdwScaleFactor--}
```
public DoubleValue getShdwScaleFactor()
```


Bir şeklin gölgesini büyütmek veya küçültmek için yüzdeyi belirtir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getShdwType() {#getShdwType--}
```
public ShdwType getShdwType()
```


Bir sayfa için varsayılan gölge tipini gösterir.

**Returns:**
[ShdwType](../../com.aspose.diagram/shdwtype)
### getUIVisibility() {#getUIVisibility--}
```
public UIVisibility getUIVisibility()
```


Sayfa adının kullanıcı arayüzünde (UI) gösterilip gösterilmeyeceğini belirler. Bir değeri, sayfanın görünür olmadığını; sıfır değeri, sayfanın görünür olduğunu belirtir.

**Returns:**
[UIVisibility](../../com.aspose.diagram/uivisibility)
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


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/pageprops\#getDel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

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

