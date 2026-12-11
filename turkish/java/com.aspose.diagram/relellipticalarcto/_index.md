---
title: "RelEllipticalArcTo"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Eliptik bir yay hakkında bilgi belirten öğeleri içerir. Koordinatlar göreceli koordinatlar olarak belirtilir."
type: docs
weight: 338
url: /tr/java/com.aspose.diagram/relellipticalarcto/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.Coordinate](../../com.aspose.diagram/coordinate)
```
public class RelEllipticalArcTo extends Coordinate
```

Eliptik bir yay hakkında bilgi belirten öğeleri içerir. Koordinatlar göreceli koordinatlar olarak belirtilir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [RelEllipticalArcTo()](#RelEllipticalArcTo--) | Bir [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) sınıfının bir örneğini oluşturur. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getA()](#getA--) | Kemerin kontrol noktasının x koordinatı. |
| [getB()](#getB--) | Kemerin kontrol noktasının y koordinatı. |
| [getC()](#getC--) | Kemerin ana ekseninin, üst öğesinin x eksenine göre açısı. |
| [getClass()](#getClass--) |  |
| [getD()](#getD--) | Kemerin ana ekseninin yan eksene oranı. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getIX()](#getIX--) | Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi. |
| [getX()](#getX--) | Eliptik kemerin son köşesinin x koordinatı. |
| [getY()](#getY--) | Eliptik kemerin son köşesinin y koordinatı. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setA(DoubleValue value)](#setA-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getA()](../../com.aspose.diagram/relellipticalarcto\#getA--) adresine bakın. |
| [setB(DoubleValue value)](#setB-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getB()](../../com.aspose.diagram/relellipticalarcto\#getB--) adresine bakın. |
| [setC(DoubleValue value)](#setC-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getC()](../../com.aspose.diagram/relellipticalarcto\#getC--) adresine bakın. |
| [setD(DoubleValue value)](#setD-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getD()](../../com.aspose.diagram/relellipticalarcto\#getD--) adresine bakın. |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/relellipticalarcto\#getDel--) adresine bakın. |
| [setIX(int value)](#setIX-int-) | Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/relellipticalarcto\#getIX--) adresine bakın. |
| [setX(DoubleValue value)](#setX-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getX()](../../com.aspose.diagram/relellipticalarcto\#getX--) adresine bakın. |
| [setY(DoubleValue value)](#setY-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen [getY()](../../com.aspose.diagram/relellipticalarcto\#getY--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### RelEllipticalArcTo() {#RelEllipticalArcTo--}
```
public RelEllipticalArcTo()
```


Bir [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) sınıfının bir örneğini oluşturur.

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
### getA() {#getA--}
```
public DoubleValue getA()
```


Kemerin kontrol noktasının x koordinatı. Kontrol noktası, kemerin başlangıç ve bitiş köşeleri arasında yaklaşık yarı yarıya bir konumda en iyi yer alır. Aksi takdirde, kemer kontrol noktasından geçmek için aşırı büyük bir boyuta büyüyebilir ve öngörülemeyen sonuçlar doğurabilir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getB() {#getB--}
```
public DoubleValue getB()
```


Kemerin kontrol noktasının y koordinatı.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getC() {#getC--}
```
public DoubleValue getC()
```


Kemerin ana ekseninin, üst öğesinin x eksenine göre açısı.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getD() {#getD--}
```
public DoubleValue getD()
```


Kemerin ana ekseninin yan eksene oranı. Bu sözcüklerin yaygın anlamına rağmen, ana eksen yan eksenden büyük olmak zorunda değildir, bu yüzden bu oran 1'den büyük olmak zorunda değildir. Bu öğeyi 0'a eşit veya daha düşük ya da 1000'den büyük bir değere ayarlamak öngörülemeyen sonuçlara yol açabilir.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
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
### getX() {#getX--}
```
public DoubleValue getX()
```


Eliptik kemerin son köşesinin x koordinatı.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getY() {#getY--}
```
public DoubleValue getY()
```


Eliptik kemerin son köşesinin y koordinatı.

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




### setA(DoubleValue value) {#setA-com.aspose.diagram.DoubleValue-}
```
public void setA(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getA()](../../com.aspose.diagram/relellipticalarcto\#getA--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setB(DoubleValue value) {#setB-com.aspose.diagram.DoubleValue-}
```
public void setB(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getB()](../../com.aspose.diagram/relellipticalarcto\#getB--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setC(DoubleValue value) {#setC-com.aspose.diagram.DoubleValue-}
```
public void setC(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getC()](../../com.aspose.diagram/relellipticalarcto\#getC--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setD(DoubleValue value) {#setD-com.aspose.diagram.DoubleValue-}
```
public void setD(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getD()](../../com.aspose.diagram/relellipticalarcto\#getD--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/relellipticalarcto\#getDel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


Bu özelliğin açıklaması için lütfen [getIX()](../../com.aspose.diagram/relellipticalarcto\#getIX--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setX(DoubleValue value) {#setX-com.aspose.diagram.DoubleValue-}
```
public void setX(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getX()](../../com.aspose.diagram/relellipticalarcto\#getX--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setY(DoubleValue value) {#setY-com.aspose.diagram.DoubleValue-}
```
public void setY(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen [getY()](../../com.aspose.diagram/relellipticalarcto\#getY--) adresine bakın.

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

