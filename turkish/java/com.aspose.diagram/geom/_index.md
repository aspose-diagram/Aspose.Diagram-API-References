---
title: "Geom"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Şekli oluşturan çizgi ve yayların köşe koordinatlarını belirten öğeleri içerir."
type: docs
weight: 179
url: /tr/java/com.aspose.diagram/geom/
---

**Inheritance:**
java.lang.Object
```
public class Geom
```

Şekli oluşturan çizgi ve yayların köşe noktalarının koordinatlarını belirten öğeleri içerir. Şeklin birden fazla yolu varsa, her yol için bir Geom öğesi bulunur.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Geom()](#Geom--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCoordinateCol()](#getCoordinateCol--) | Koordinat koleksiyonu. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getIX()](#getIX--) | Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi. |
| [getNextCoordinateIX()](#getNextCoordinateIX--) | Sonraki şeklin koordinat koleksiyonu üyesi için IX değerini döndürür. |
| [getNoFill()](#getNoFill--) | Bir yolun doldurulup doldurulamayacağını belirtir. |
| [getNoLine()](#getNoLine--) | Yolun sınırı etrafında bir çizgi çizilip çizilmeyeceğini belirtir. |
| [getNoQuickDrag()](#getNoQuickDrag--) | Kullanıcı Geometri bölümünde tanımlanan doldurulmuş alana tıkladığında bir şeklin seçilip sürüklenip sürüklenemeyeceğini belirler. |
| [getNoShow()](#getNoShow--) | Bir yolun çizim sayfasında gösterilip gösterilmeyeceğini belirtir. |
| [getNoSnap()](#getNoSnap--) | Diğer şekillerin bir yola tutunup tutunmayacağını belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/geom\#getDel--) adresine bakın. |
| [setIX(int value)](#setIX-int-) | Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/geom\#getIX--) adresine bakın. |
| [setNoFill(BoolValue value)](#setNoFill-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getNoFill()](../../com.aspose.diagram/geom\#getNoFill--) adresine bakın. |
| [setNoLine(BoolValue value)](#setNoLine-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getNoLine()](../../com.aspose.diagram/geom\#getNoLine--) adresine bakın. |
| [setNoQuickDrag(BoolValue value)](#setNoQuickDrag-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getNoQuickDrag()](../../com.aspose.diagram/geom\#getNoQuickDrag--) adresine bakın. |
| [setNoShow(BoolValue value)](#setNoShow-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getNoShow()](../../com.aspose.diagram/geom\#getNoShow--) adresine bakın. |
| [setNoSnap(BoolValue value)](#setNoSnap-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen [getNoSnap()](../../com.aspose.diagram/geom\#getNoSnap--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Geom() {#Geom--}
```
public Geom()
```


Yapıcı.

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
### getCoordinateCol() {#getCoordinateCol--}
```
public CoordinateCollection getCoordinateCol()
```


Koordinat koleksiyonu. Koordinatların sırasını gösterir.

**Returns:**
[CoordinateCollection](../../com.aspose.diagram/coordinatecollection)
### getDel() {#getDel--}
```
public int getDel()
```


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getIX() {#getIX--}
```
public int getIX()
```


Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi.

**Returns:**
int
### getNextCoordinateIX() {#getNextCoordinateIX--}
```
public int getNextCoordinateIX()
```


Sonraki şeklin koordinat koleksiyonu üyesi için IX değerini döndürür.

**Returns:**
int
### getNoFill() {#getNoFill--}
```
public BoolValue getNoFill()
```


Bir yolun doldurulup doldurulamayacağını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoLine() {#getNoLine--}
```
public BoolValue getNoLine()
```


Yolun sınırı etrafında bir çizgi çizilip çizilmeyeceğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoQuickDrag() {#getNoQuickDrag--}
```
public BoolValue getNoQuickDrag()
```


Kullanıcı Geometri bölümünde tanımlanan doldurulmuş alana tıkladığında bir şeklin seçilip sürüklenip sürüklenemeyeceğini belirler.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoShow() {#getNoShow--}
```
public BoolValue getNoShow()
```


Bir yolun çizim sayfasında gösterilip gösterilmeyeceğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoSnap() {#getNoSnap--}
```
public BoolValue getNoSnap()
```


Diğer şekillerin bir yola tutunup tutunmayacağını belirtir.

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


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/geom\#getDel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/geom\#getIX--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setNoFill(BoolValue value) {#setNoFill-com.aspose.diagram.BoolValue-}
```
public void setNoFill(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getNoFill()](../../com.aspose.diagram/geom\#getNoFill--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setNoLine(BoolValue value) {#setNoLine-com.aspose.diagram.BoolValue-}
```
public void setNoLine(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getNoLine()](../../com.aspose.diagram/geom\#getNoLine--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setNoQuickDrag(BoolValue value) {#setNoQuickDrag-com.aspose.diagram.BoolValue-}
```
public void setNoQuickDrag(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getNoQuickDrag()](../../com.aspose.diagram/geom\#getNoQuickDrag--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setNoShow(BoolValue value) {#setNoShow-com.aspose.diagram.BoolValue-}
```
public void setNoShow(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getNoShow()](../../com.aspose.diagram/geom\#getNoShow--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setNoSnap(BoolValue value) {#setNoSnap-com.aspose.diagram.BoolValue-}
```
public void setNoSnap(BoolValue value)
```


Bu özelliğin açıklaması için lütfen [getNoSnap()](../../com.aspose.diagram/geom\#getNoSnap--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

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

