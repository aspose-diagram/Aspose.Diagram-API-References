---
title: "Düzen"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Şekil yerleşimini ve bağlayıcı yönlendirme ayarlarını kontrol eden öğeleri içerir."
type: docs
weight: 225
url: /tr/java/com.aspose.diagram/layout/
---

**Inheritance:**
java.lang.Object
```
public class Layout
```

Şekil yerleşimini ve bağlayıcı yönlendirme ayarlarını kontrol eden öğeleri içerir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getConFixedCode()](#getConFixedCode--) | Bir bağlayıcının ne zaman yeniden yönlendirileceğini belirler. |
| [getConLineJumpCode()](#getConLineJumpCode--) | İki bağlayıcı kesiştiğinde bir bağlayıcının atlayıp atlamadığını belirler, |
| [getConLineJumpDirX()](#getConLineJumpDirX--) | Dinamik bağlayıcının yatay bir kesiminde gerçekleşen satır atlamaları için satır atlama yönünü belirler. |
| [getConLineJumpDirY()](#getConLineJumpDirY--) | Dinamik bağlayıcının dikey bir kesiminde gerçekleşen satır atlamaları için satır atlama yönünü belirler. |
| [getConLineJumpStyle()](#getConLineJumpStyle--) | Dinamik bağlayıcı üzerindeki satır atlamaları için satır atlama stilini belirler. |
| [getConLineRouteExt()](#getConLineRouteExt--) | Bir bağlayıcının görünümünü belirler. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getDisplayLevel()](#getDisplayLevel--) | Şekil için görüntüleme seviyesi bandını (Z-sırası gruplandırmasının göreceli aralığını) belirler. |
| [getRelationships()](#getRelationships--) | Kapsayıcılar, listeler, açıklamalar ve şekiller arasındaki ilişkileri depolar. |
| [getShapeFixedCode()](#getShapeFixedCode--) | Yerleştirilebilir bir şekil için yerleştirme davranışını belirtir. |
| [getShapePermeablePlace()](#getShapePermeablePlace--) | Kullanıcı Şekilleri Düzenle (Şekiller menüsü) seçeneğini seçtiğinde yerleştirilebilir şekillerin bir şeklin üzerine yerleştirilebilip yerleştirilemeyeceğini belirtir. |
| [getShapePermeableX()](#getShapePermeableX--) | Bir bağlayıcının bir şekil üzerinden yatay olarak yönlendirilip yönlendirilemeyeceğini belirtir. |
| [getShapePermeableY()](#getShapePermeableY--) | Bir bağlayıcının bir şekil üzerinden dikey olarak yönlendirilip yönlendirilemeyeceğini belirtir. |
| [getShapePlaceFlip()](#getShapePlaceFlip--) | Kullanıcı Lay Out Shapes (Shapes menüsü) seçtiğinde bir yerleştirilebilir şeklin sayfada nasıl döndüğünü ve/veya çevrildiğini belirtir. |
| [getShapePlaceStyle()](#getShapePlaceStyle--) | Çocuk öğeler için yerleştirme stilini belirler. |
| [getShapePlowCode()](#getShapePlowCode--) | Çizim sayfasında başka bir yerleştirilebilir şekli şeklin yakınına sürüklediğinizde yerleştirilebilir şeklin uzaklaşıp uzaklaşmayacağını belirtir. |
| [getShapeRouteStyle()](#getShapeRouteStyle--) | Çizim sayfasındaki bir bağlayıcı için yönlendirme stilini ve yönünü belirtir. |
| [getShapeSplit()](#getShapeSplit--) | Bu şeklin bölünebilir şekilleri ayırıp ayıramayacağını belirler. |
| [getShapeSplittable()](#getShapeSplittable--) | Bu 1-D şeklin bölünüp bölünemeyeceğini belirler. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/layout\#getDel--) adresine bakın. |
| [setShapePlaceStyle(ShapePlaceStyle value)](#setShapePlaceStyle-com.aspose.diagram.ShapePlaceStyle-) | Bu özelliğin açıklaması için lütfen [getShapePlaceStyle()](../../com.aspose.diagram/layout\#getShapePlaceStyle--) adresine bakın. |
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
### getConFixedCode() {#getConFixedCode--}
```
public ConFixedCode getConFixedCode()
```


Bir bağlayıcının ne zaman yeniden yönlendirileceğini belirler.

**Returns:**
[ConFixedCode](../../com.aspose.diagram/confixedcode)
### getConLineJumpCode() {#getConLineJumpCode--}
```
public ConLineJumpCode getConLineJumpCode()
```


İki bağlayıcı kesiştiğinde bir bağlayıcının atlayıp atlamadığını belirler,

**Returns:**
[ConLineJumpCode](../../com.aspose.diagram/conlinejumpcode)
### getConLineJumpDirX() {#getConLineJumpDirX--}
```
public ConLineJumpDirX getConLineJumpDirX()
```


Dinamik bağlayıcının yatay bir kesiminde gerçekleşen satır atlamaları için satır atlama yönünü belirler.

**Returns:**
[ConLineJumpDirX](../../com.aspose.diagram/conlinejumpdirx)
### getConLineJumpDirY() {#getConLineJumpDirY--}
```
public ConLineJumpDirY getConLineJumpDirY()
```


Dinamik bağlayıcının dikey bir kesiminde gerçekleşen satır atlamaları için satır atlama yönünü belirler.

**Returns:**
[ConLineJumpDirY](../../com.aspose.diagram/conlinejumpdiry)
### getConLineJumpStyle() {#getConLineJumpStyle--}
```
public ConLineJumpStyle getConLineJumpStyle()
```


Dinamik bağlayıcı üzerindeki satır atlamaları için satır atlama stilini belirler.

**Returns:**
[ConLineJumpStyle](../../com.aspose.diagram/conlinejumpstyle)
### getConLineRouteExt() {#getConLineRouteExt--}
```
public ConLineRouteExt getConLineRouteExt()
```


Bir bağlayıcının görünümünü belirler.

**Returns:**
[ConLineRouteExt](../../com.aspose.diagram/conlinerouteext)
### getDel() {#getDel--}
```
public int getDel()
```


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getDisplayLevel() {#getDisplayLevel--}
```
public IntValue getDisplayLevel()
```


Şekil için görüntüleme seviyesi bandını (Z-sırası gruplandırmasının göreceli aralığını) belirler.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getRelationships() {#getRelationships--}
```
public BoolValue getRelationships()
```


Kapsayıcılar, listeler, açıklamalar ve şekiller arasındaki ilişkileri depolar.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapeFixedCode() {#getShapeFixedCode--}
```
public ShapeFixedCode getShapeFixedCode()
```


Yerleştirilebilir bir şekil için yerleştirme davranışını belirtir.

**Returns:**
[ShapeFixedCode](../../com.aspose.diagram/shapefixedcode)
### getShapePermeablePlace() {#getShapePermeablePlace--}
```
public BoolValue getShapePermeablePlace()
```


Kullanıcı Şekilleri Düzenle (Şekiller menüsü) seçeneğini seçtiğinde yerleştirilebilir şekillerin bir şeklin üzerine yerleştirilebilip yerleştirilemeyeceğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePermeableX() {#getShapePermeableX--}
```
public BoolValue getShapePermeableX()
```


Bir bağlayıcının bir şekil üzerinden yatay olarak yönlendirilip yönlendirilemeyeceğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePermeableY() {#getShapePermeableY--}
```
public BoolValue getShapePermeableY()
```


Bir bağlayıcının bir şekil üzerinden dikey olarak yönlendirilip yönlendirilemeyeceğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePlaceFlip() {#getShapePlaceFlip--}
```
public ShapePlaceFlip getShapePlaceFlip()
```


Kullanıcı Lay Out Shapes (Shapes menüsü) seçtiğinde bir yerleştirilebilir şeklin sayfada nasıl döndüğünü ve/veya çevrildiğini belirtir.

**Returns:**
[ShapePlaceFlip](../../com.aspose.diagram/shapeplaceflip)
### getShapePlaceStyle() {#getShapePlaceStyle--}
```
public ShapePlaceStyle getShapePlaceStyle()
```


Çocuk öğeler için yerleştirme stilini belirler.

**Returns:**
[ShapePlaceStyle](../../com.aspose.diagram/shapeplacestyle)
### getShapePlowCode() {#getShapePlowCode--}
```
public ShapePlowCode getShapePlowCode()
```


Çizim sayfasında başka bir yerleştirilebilir şekli şeklin yakınına sürüklediğinizde yerleştirilebilir şeklin uzaklaşıp uzaklaşmayacağını belirtir.

**Returns:**
[ShapePlowCode](../../com.aspose.diagram/shapeplowcode)
### getShapeRouteStyle() {#getShapeRouteStyle--}
```
public ShapeRouteStyle getShapeRouteStyle()
```


Çizim sayfasındaki bir bağlayıcı için yönlendirme stilini ve yönünü belirtir.

**Returns:**
[ShapeRouteStyle](../../com.aspose.diagram/shaperoutestyle)
### getShapeSplit() {#getShapeSplit--}
```
public BoolValue getShapeSplit()
```


Bu şeklin bölünebilir şekilleri ayırıp ayıramayacağını belirler.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapeSplittable() {#getShapeSplittable--}
```
public BoolValue getShapeSplittable()
```


Bu 1-D şeklin bölünüp bölünemeyeceğini belirler.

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


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/layout\#getDel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setShapePlaceStyle(ShapePlaceStyle value) {#setShapePlaceStyle-com.aspose.diagram.ShapePlaceStyle-}
```
public void setShapePlaceStyle(ShapePlaceStyle value)
```


Bu özelliğin açıklaması için lütfen [getShapePlaceStyle()](../../com.aspose.diagram/layout\#getShapePlaceStyle--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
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

