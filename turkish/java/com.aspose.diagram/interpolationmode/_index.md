---
title: "InterpolationMode"
second_title: "Aspose.Diagram for Java API Referansı"
description: "InterpolationMode sayımı, görüntüler ölçeklendirildiğinde veya döndürüldüğünde kullanılan algoritmayı belirtir."
type: docs
weight: 216
url: /tr/java/com.aspose.diagram/interpolationmode/
---

**Inheritance:**
java.lang.Object
```
public final class InterpolationMode
```

InterpolationMode sayımı, görüntüler ölçeklendirildiğinde veya döndürüldüğünde kullanılan algoritmayı belirtir.
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [BICUBIC](#BICUBIC) | Bikübik enterpolasyonu belirtir. |
| [BILINEAR](#BILINEAR) | Bilineer enterpolasyonu belirtir. |
| [DEFAULT](#DEFAULT) | Varsayılan modu belirtir. |
| [HIGH](#HIGH) | Yüksek kaliteli enterpolasyonu belirtir. |
| [HIGH_QUALITY_BICUBIC](#HIGH-QUALITY-BICUBIC) | Yüksek kaliteli, bikübik enterpolasyonu belirtir. |
| [HIGH_QUALITY_BILINEAR](#HIGH-QUALITY-BILINEAR) | Yüksek kaliteli, bilinear enterpolasyonu belirtir. |
| [INVALID](#INVALID) | QualityMode sayımının Invalid öğesine eşittir. |
| [LOW](#LOW) | Düşük kaliteli enterpolasyonu belirtir. |
| [NEAREST_NEIGHBOR](#NEAREST-NEIGHBOR) | En yakın komşu enterpolasyonunu belirtir. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### BICUBIC {#BICUBIC}
```
public static final int BICUBIC
```


Bikübik enterpolasyonu belirtir. Ön filtreleme yapılmaz. Bu mod, bir görüntüyü orijinal boyutunun %25'inden daha küçük bir boyuta küçültmek için uygun değildir.

### BILINEAR {#BILINEAR}
```
public static final int BILINEAR
```


Bilineer enterpolasyonu belirtir. Ön filtreleme yapılmaz. Bu mod, bir görüntüyü orijinal boyutunun %50'sinden daha küçük bir boyuta küçültmek için uygun değildir.

### DEFAULT {#DEFAULT}
```
public static final int DEFAULT
```


Varsayılan modu belirtir.

### HIGH {#HIGH}
```
public static final int HIGH
```


Yüksek kaliteli enterpolasyonu belirtir.

### HIGH_QUALITY_BICUBIC {#HIGH-QUALITY-BICUBIC}
```
public static final int HIGH_QUALITY_BICUBIC
```


Yüksek kaliteli, bikübik enterpolasyonu belirtir. Yüksek kaliteli küçültme sağlamak için ön filtreleme uygulanır. Bu mod, en yüksek kaliteye sahip dönüştürülmüş görüntüleri üretir.

### HIGH_QUALITY_BILINEAR {#HIGH-QUALITY-BILINEAR}
```
public static final int HIGH_QUALITY_BILINEAR
```


Yüksek kaliteli, ikili interpolasyon belirtir. Yüksek kaliteli küçültmeyi sağlamak için ön filtreleme uygulanır.

### INVALID {#INVALID}
```
public static final int INVALID
```


QualityMode sayımının Invalid öğesine eşittir.

### LOW {#LOW}
```
public static final int LOW
```


Düşük kaliteli enterpolasyonu belirtir.

### NEAREST_NEIGHBOR {#NEAREST-NEIGHBOR}
```
public static final int NEAREST_NEIGHBOR
```


En yakın komşu enterpolasyonunu belirtir.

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

