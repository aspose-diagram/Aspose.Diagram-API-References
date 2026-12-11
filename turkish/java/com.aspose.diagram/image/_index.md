---
title: "Görüntü"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir bitmap için gama, parlaklık, kontrast, bulanıklaştırma, keskinleştirme, gürültü giderme ve şeffaflık değerlerini içerir."
type: docs
weight: 206
url: /tr/java/com.aspose.diagram/image/
---

**Inheritance:**
java.lang.Object
```
public class Image
```

Bir bitmap için gama, parlaklık, kontrast, bulanıklık, keskinleştirme, gürültü giderme ve şeffaflık değerlerini içerir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBlur()](#getBlur--) | Bir bitmap görüntüyü bulanıklaştırır veya yumuşatır. |
| [getBrightness()](#getBrightness--) | Bir bitmap görüntünün parlaklığını ayarlar. |
| [getClass()](#getClass--) |  |
| [getContrast()](#getContrast--) | Bir bitmap görüntünün kontrastını belirtir. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getDenoise()](#getDenoise--) | Bir bitmap görüntüden gürültüyü (rastgele dağıtılmış renk seviyelerine sahip pikseller) kaldırır. |
| [getGamma()](#getGamma--) | Bir görüntünün yoğunluğunu belirli bir çıkış cihazı için, örneğin bir monitör veya tarayıcı, ayarlar veya düzeltir. |
| [getSharpen()](#getSharpen--) | Bir bitmap görüntüyü keskinleştirme miktarını belirtir. |
| [getTransparency()](#getTransparency--) | Bir katman renginin şeffaflık seviyesini, 0 (opak) ile 1 (tamamen şeffaf) arasında belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/image\#getDel--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getBlur() {#getBlur--}
```
public DoubleValue getBlur()
```


Bir bitmap görüntüyü bulanıklaştırır veya yumuşatır. Blur öğesi 0 ile 1 arasında bir değer içerir; varsayılan değer 0'dır.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getBrightness() {#getBrightness--}
```
public DoubleValue getBrightness()
```


Bir bitmap görüntünün parlaklığını ayarlar. Brightness öğesi 0 ile 1 arasında bir değer içerir; varsayılan değer 0,5'tir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getContrast() {#getContrast--}
```
public DoubleValue getContrast()
```


Bir bitmap görüntünün kontrastını belirtir. Contrast öğesi 0 ile 1 arasında bir değer içerir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDel() {#getDel--}
```
public int getDel()
```


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getDenoise() {#getDenoise--}
```
public DoubleValue getDenoise()
```


Bir bitmap görüntüden gürültüyü (rastgele dağıtılmış renk seviyelerine sahip pikseller) kaldırır.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getGamma() {#getGamma--}
```
public DoubleValue getGamma()
```


Bir görüntünün yoğunluğunu belirli bir çıkış cihazı için, örneğin bir monitör veya tarayıcı, ayarlar veya düzeltir. Varsayılan değer 1'dir (düzeltme yok.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getSharpen() {#getSharpen--}
```
public DoubleValue getSharpen()
```


Bir bitmap görüntüyü keskinleştirmek için miktarı belirtir. Bir görüntüyü keskinleştirmek, komşu piksellerin kontrastını artırarak odaklamasını sağlar.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getTransparency() {#getTransparency--}
```
public DoubleValue getTransparency()
```


Bir katman renginin şeffaflık seviyesini, 0 (opak) ile 1 (tamamen şeffaf) arasında belirtir.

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


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/image\#getDel--) adresine bakın.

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

