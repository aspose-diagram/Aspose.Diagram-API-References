---
title: "Layer"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir sayfa için tek bir katmanı ve özelliklerini tanımlayan öğeleri içerir."
type: docs
weight: 222
url: /tr/java/com.aspose.diagram/layer/
---

**Inheritance:**
java.lang.Object
```
public class Layer
```

Bir sayfa için tek bir katmanı ve özelliklerini tanımlayan öğeleri içerir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Layer()](#Layer--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActive()](#getActive--) | Bir katmanın etkin olup olmadığını belirtir. |
| [getClass()](#getClass--) |  |
| [getColor()](#getColor--) | Renk tablosunda katmanı görüntülemek için kullanılan rengin indeksi veya renk tablosunda bulunmayan özel bir rengi belirten bir RGB değeri (örneğin, \#ff9900 ). katmanı görüntüle |
| [getColorTrans()](#getColorTrans--) | Bir katmanın veya şeklin metin renginin şeffaflık derecesini belirler; 0 (tamamen opak) ile 1 (tamamen şeffaf) arasında. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getGlue()](#getGlue--) | Katmana ait şekillerin yapıştırılıp yapıştırılamayacağını belirtir. |
| [getIX()](#getIX--) | Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi. |
| [getLock()](#getLock--) | Katmana ait şekillerin seçilmesi veya düzenlenmesi engellenecek şekilde kilitlenip kilitlenmediğini belirtir. |
| [getName()](#getName--) | Name öğesi bir katmanın adını belirtir. |
| [getNameUniv()](#getNameUniv--) | Bir katmanın evrensel adını belirtir. |
| [getPrint()](#getPrint--) | Katmana ait şekillerin çizim yazdırıldığında yazdırılıp yazdırılmayacağını belirtir. |
| [getSnap()](#getSnap--) | Diğer şekillerin katmana atanan şekillere tutunup tutunamayacağını belirtir. |
| [getStatus()](#getStatus--) | Katmanın bir belge için geçerli bir katman olup olmadığını belirtir. |
| [getVisible()](#getVisible--) | Katmana ait şekillerin çizim sayfasında görünür olup olmadığını belirtir. |
| [hashCode()](#hashCode--) |  |
| [isColorChecked()](#isColorChecked--) | Öğenin yerel olarak kontrol edilip edilmediğini gösteren bir işaret. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setColorChecked(int value)](#setColorChecked-int-) | Bu özelliğin açıklaması için lütfen [isColorChecked()](../../com.aspose.diagram/layer\#isColorChecked--) adresine bakın. |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/layer\#getDel--) adresine bakın. |
| [setIX(int value)](#setIX-int-) | Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/layer\#getIX--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Layer() {#Layer--}
```
public Layer()
```


Yapıcı.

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
### getActive() {#getActive--}
```
public BoolValue getActive()
```


Bir katmanın etkin olup olmadığını belirtir. Katmanlara önceden atanmemiş şekiller, çizim sayfasına bırakıldığında etkin katman(lar)a atanır.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColor() {#getColor--}
```
public ColorValue getColor()
```


Renk tablosunda katmanı görüntülemek için kullanılan rengin indeksi veya renk tablosunda bulunmayan özel bir rengi belirten bir RGB değeri (örneğin, \#ff9900 ). katmanı görüntüle

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getColorTrans() {#getColorTrans--}
```
public DoubleValue getColorTrans()
```


Bir katmanın veya şeklin metin renginin şeffaflık derecesini belirler; 0 (tamamen opak) ile 1 (tamamen şeffaf) arasında.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDel() {#getDel--}
```
public int getDel()
```


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getGlue() {#getGlue--}
```
public BoolValue getGlue()
```


Katmana ait şekillerin yapıştırılıp yapıştırılamayacağını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getIX() {#getIX--}
```
public int getIX()
```


Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi.

**Returns:**
int
### getLock() {#getLock--}
```
public BoolValue getLock()
```


Katmana ait şekillerin seçilmesi veya düzenlenmesi engellenecek şekilde kilitlenip kilitlenmediğini belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getName() {#getName--}
```
public Str2Value getName()
```


Name öğesi bir katmanın adını belirtir.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getNameUniv() {#getNameUniv--}
```
public Str2Value getNameUniv()
```


Bir katmanın evrensel adını belirtir.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getPrint() {#getPrint--}
```
public BoolValue getPrint()
```


Katmana ait şekillerin çizim yazdırıldığında yazdırılıp yazdırılmayacağını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getSnap() {#getSnap--}
```
public BoolValue getSnap()
```


Diğer şekillerin katmana atanan şekillere tutunup tutunamayacağını belirtir. Katmana atanan şekiller diğer şekillere tutunabilir, ancak diğer şekiller onlara tutunamaz.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getStatus() {#getStatus--}
```
public BoolValue getStatus()
```


Katmanın bir belge için geçerli bir katman olup olmadığını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getVisible() {#getVisible--}
```
public BoolValue getVisible()
```


Katmana ait şekillerin çizim sayfasında görünür olup olmadığını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isColorChecked() {#isColorChecked--}
```
public int isColorChecked()
```


Öğenin yerel olarak kontrol edilip edilmediğini gösteren bir işaret. 1 değeri, öğenin yerel olarak kontrol edildiğini gösterir.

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




### setColorChecked(int value) {#setColorChecked-int-}
```
public void setColorChecked(int value)
```


Bu özelliğin açıklaması için lütfen [isColorChecked()](../../com.aspose.diagram/layer\#isColorChecked--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/layer\#getDel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/layer\#getIX--) adresine bakın.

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

