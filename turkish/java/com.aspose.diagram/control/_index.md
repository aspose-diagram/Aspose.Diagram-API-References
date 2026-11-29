---
title: "Kontrol"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir şekil için tanımlanan her kontrol tutamacının x ve y koordinatları için öğeler ve kontrol tutamacının nasıl davranması gerektiğini belirten öğeler içerir."
type: docs
weight: 92
url: /tr/java/com.aspose.diagram/control/
---

**Inheritance:**
java.lang.Object
```
public class Control
```

Bir şekil için tanımlanan her kontrol tutamacının x ve y koordinatları için öğeleri ve kontrol tutamacının nasıl davranması gerektiğini belirten öğeleri içerir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Control()](#Control--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [canGlue()](#canGlue--) | Bir kontrol tutamacının diğer şekillere yapıştırılıp yapıştırılamayacağını belirler. |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getID()](#getID--) | Öğenin ebeveyn öğesi içindeki benzersiz kimliği. |
| [getIX()](#getIX--) | Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi. |
| [getName()](#getName--) | Öğenin adı. |
| [getNameU()](#getNameU--) | Öğenin evrensel adı. |
| [getPrompt()](#getPrompt--) | Prompt öğesi, fare işaretçisi bir şeklin kontrol tutamacının üzerine getirildiğinde araç ipucu olarak görünen açıklayıcı metni belirtir. |
| [getX()](#getX--) | Bir şeklin kontrol tutamacının konumunu gösteren x koordinatı. |
| [getXCon()](#getXCon--) | Tutamak hareket ettirildikten sonra kontrol tutamacının x koordinatının sergilediği davranış türünü belirtir. |
| [getXDyn()](#getXDyn--) | Kontrol tutamacının yerel koordinatlarda çapa noktasının x koordinatını belirtir. |
| [getY()](#getY--) | Bir şeklin kontrol tutamacının konumunu gösteren y koordinatı. |
| [getYCon()](#getYCon--) | Tutamak hareket ettirildikten sonra kontrol tutamacının x koordinatının sergilediği davranış türünü belirtir. |
| [getYDyn()](#getYDyn--) | Yerel koordinatlarda bir kontrol tutamacının bağlama noktasının y koordinatını belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCanGlue(BoolValue value)](#setCanGlue-com.aspose.diagram.BoolValue-) | Bu özelliğin açıklaması için lütfen bakınız [canGlue()](../../com.aspose.diagram/control\#canGlue--) |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen bakınız [getDel()](../../com.aspose.diagram/control\#getDel--) |
| [setID(int value)](#setID-int-) | Bu özelliğin açıklaması için lütfen bakınız [getID()](../../com.aspose.diagram/control\#getID--) |
| [setIX(int value)](#setIX-int-) | Bu özelliğin açıklaması için lütfen bakınız [getIX()](../../com.aspose.diagram/control\#getIX--) |
| [setName(String value)](#setName-java.lang.String-) | Bu özelliğin açıklaması için lütfen bakınız [getName()](../../com.aspose.diagram/control\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | Bu özelliğin açıklaması için lütfen bakınız [getNameU()](../../com.aspose.diagram/control\#getNameU--) |
| [setPrompt(Str2Value value)](#setPrompt-com.aspose.diagram.Str2Value-) | Bu özelliğin açıklaması için lütfen bakınız [getPrompt()](../../com.aspose.diagram/control\#getPrompt--) |
| [setX(DoubleValue value)](#setX-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen bakınız [getX()](../../com.aspose.diagram/control\#getX--) |
| [setXCon(ConType value)](#setXCon-com.aspose.diagram.ConType-) | Bu özelliğin açıklaması için lütfen bakınız [getXCon()](../../com.aspose.diagram/control\#getXCon--) |
| [setXDyn(DoubleValue value)](#setXDyn-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen bakınız [getXDyn()](../../com.aspose.diagram/control\#getXDyn--) |
| [setY(DoubleValue value)](#setY-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen bakınız [getY()](../../com.aspose.diagram/control\#getY--) |
| [setYCon(ConType value)](#setYCon-com.aspose.diagram.ConType-) | Bu özelliğin açıklaması için lütfen bakınız [getYCon()](../../com.aspose.diagram/control\#getYCon--) |
| [setYDyn(DoubleValue value)](#setYDyn-com.aspose.diagram.DoubleValue-) | Bu özelliğin açıklaması için lütfen bakınız [getYDyn()](../../com.aspose.diagram/control\#getYDyn--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Control() {#Control--}
```
public Control()
```


Yapıcı.

### canGlue() {#canGlue--}
```
public BoolValue canGlue()
```


Bir kontrol tutamacının diğer şekillere yapıştırılıp yapıştırılamayacağını belirler.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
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
### getID() {#getID--}
```
public int getID()
```


Öğenin ebeveyn öğesi içindeki benzersiz kimliği.

**Returns:**
int
### getIX() {#getIX--}
```
public int getIX()
```


Öğenin ebeveyn öğesi içindeki sıfır tabanlı indeksi.

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


Öğenin adı.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


Öğenin evrensel adı.

**Returns:**
java.lang.String
### getPrompt() {#getPrompt--}
```
public Str2Value getPrompt()
```


Prompt öğesi, fare işaretçisi bir şeklin kontrol tutamacının üzerine getirildiğinde araç ipucu olarak görünen açıklayıcı metni belirtir.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getX() {#getX--}
```
public DoubleValue getX()
```


Bir şeklin kontrol tutamacının konumunu gösteren x koordinatı.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getXCon() {#getXCon--}
```
public ConType getXCon()
```


Tutamak hareket ettirildikten sonra kontrol tutamacının x koordinatının sergilediği davranış türünü belirtir.

**Returns:**
[ConType](../../com.aspose.diagram/contype)
### getXDyn() {#getXDyn--}
```
public DoubleValue getXDyn()
```


Yerel koordinatlarda bir kontrol tutamacının bağlama noktasının x koordinatını belirtir. Bağlama noktası, dinamikler sırasında lastik bantlama için kullanılır.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getY() {#getY--}
```
public DoubleValue getY()
```


Bir şeklin kontrol tutamacının konumunu gösteren y koordinatı.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getYCon() {#getYCon--}
```
public ConType getYCon()
```


Tutamak hareket ettirildikten sonra kontrol tutamacının x koordinatının sergilediği davranış türünü belirtir.

**Returns:**
[ConType](../../com.aspose.diagram/contype)
### getYDyn() {#getYDyn--}
```
public DoubleValue getYDyn()
```


Yerel koordinatlarda bir kontrol tutamacının bağlama noktasının y koordinatını belirtir. Bağlama noktası, dinamikler sırasında lastik bantlama için kullanılır.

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




### setCanGlue(BoolValue value) {#setCanGlue-com.aspose.diagram.BoolValue-}
```
public void setCanGlue(BoolValue value)
```


Bu özelliğin açıklaması için lütfen bakınız [canGlue()](../../com.aspose.diagram/control\#canGlue--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


Bu özelliğin açıklaması için lütfen bakınız [getDel()](../../com.aspose.diagram/control\#getDel--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


Bu özelliğin açıklaması için lütfen bakınız [getID()](../../com.aspose.diagram/control\#getID--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


Bu özelliğin açıklaması için lütfen bakınız [getIX()](../../com.aspose.diagram/control\#getIX--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Bu özelliğin açıklaması için lütfen bakınız [getName()](../../com.aspose.diagram/control\#getName--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Bu özelliğin açıklaması için lütfen bakınız [getNameU()](../../com.aspose.diagram/control\#getNameU--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setPrompt(Str2Value value) {#setPrompt-com.aspose.diagram.Str2Value-}
```
public void setPrompt(Str2Value value)
```


Bu özelliğin açıklaması için lütfen bakınız [getPrompt()](../../com.aspose.diagram/control\#getPrompt--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Str2Value](../../com.aspose.diagram/str2value) |  |

### setX(DoubleValue value) {#setX-com.aspose.diagram.DoubleValue-}
```
public void setX(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen bakınız [getX()](../../com.aspose.diagram/control\#getX--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setXCon(ConType value) {#setXCon-com.aspose.diagram.ConType-}
```
public void setXCon(ConType value)
```


Bu özelliğin açıklaması için lütfen bakınız [getXCon()](../../com.aspose.diagram/control\#getXCon--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ConType](../../com.aspose.diagram/contype) |  |

### setXDyn(DoubleValue value) {#setXDyn-com.aspose.diagram.DoubleValue-}
```
public void setXDyn(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen bakınız [getXDyn()](../../com.aspose.diagram/control\#getXDyn--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setY(DoubleValue value) {#setY-com.aspose.diagram.DoubleValue-}
```
public void setY(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen bakınız [getY()](../../com.aspose.diagram/control\#getY--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setYCon(ConType value) {#setYCon-com.aspose.diagram.ConType-}
```
public void setYCon(ConType value)
```


Bu özelliğin açıklaması için lütfen bakınız [getYCon()](../../com.aspose.diagram/control\#getYCon--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ConType](../../com.aspose.diagram/contype) |  |

### setYDyn(DoubleValue value) {#setYDyn-com.aspose.diagram.DoubleValue-}
```
public void setYDyn(DoubleValue value)
```


Bu özelliğin açıklaması için lütfen bakınız [getYDyn()](../../com.aspose.diagram/control\#getYDyn--)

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

