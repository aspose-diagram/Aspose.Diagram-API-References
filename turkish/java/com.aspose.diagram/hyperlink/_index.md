---
title: "Hyperlink"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir şekil veya çizim sayfası ile başka bir çizim sayfası, başka bir dosya veya bir web sitesi arasında birden çok geçiş oluşturmak için öğeler içerir."
type: docs
weight: 203
url: /tr/java/com.aspose.diagram/hyperlink/
---

**Inheritance:**
java.lang.Object
```
public class Hyperlink
```

Bir şekil veya çizim sayfası ile başka bir çizim sayfası, başka bir dosya veya bir web sitesi arasında birden fazla geçiş oluşturmak için öğeleri içerir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Hyperlink()](#Hyperlink--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAddress()](#getAddress--) | Atlanacak URL adresini, DOS dosya adını veya UNC yolunu belirtir. |
| [getClass()](#getClass--) |  |
| [getDefault()](#getDefault--) | Bir şekil veya sayfa için varsayılan köprüyi (hyperlink) belirtir. |
| [getDel()](#getDel--) | Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. |
| [getDescription()](#getDescription--) | Description öğesi, köprüyü (hyperlink) tanımlayan bir metin dizesi içerir. |
| [getExtraInfo()](#getExtraInfo--) | Bir URL'yi çözümlemek için kullanılacak bilgileri, örneğin bir görüntü haritasının koordinatlarını içerir. |
| [getFrame()](#getFrame--) | Microsoft Visio bir konteyner uygulamasında etkin belge olarak açıldığında hedeflenecek çerçevenin adını içerir. |
| [getID()](#getID--) | Öğenin ebeveyn öğesi içindeki benzersiz kimliği. |
| [getInvisible()](#getInvisible--) | Invisible öğesi, bir şekil veya sayfa için kısayol menüsünde köprünün (hyperlink) görünüp görünmeyeceğini gösterir. |
| [getName()](#getName--) | Öğenin adı. |
| [getNameU()](#getNameU--) | Öğenin evrensel adı. |
| [getNewWindow()](#getNewWindow--) | Microsoft Visio'nun bir köprüyü (hyperlink) izleyerek bir web sayfası veya başka bir Visio belgesi açtığında yeni bir konumda pencere açıp açmayacağını belirtir. |
| [getSortKey()](#getSortKey--) | Invisible öğesi, bir şekil veya sayfa için kısayol menüsünde köprünün (hyperlink) görünüp görünmeyeceğini gösterir. |
| [getSubAddress()](#getSubAddress--) | Hedef belge içinde bağlanılacak konumu belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/hyperlink\#getDel--) adresine bakın. |
| [setID(int value)](#setID-int-) | Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/hyperlink\#getID--) adresine bakın. |
| [setName(String value)](#setName-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/hyperlink\#getName--) adresine bakın. |
| [setNameU(String value)](#setNameU-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/hyperlink\#getNameU--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Hyperlink() {#Hyperlink--}
```
public Hyperlink()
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
### getAddress() {#getAddress--}
```
public Str2Value getAddress()
```


Atlanacak URL adresini, DOS dosya adını veya UNC yolunu belirtir.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefault() {#getDefault--}
```
public BoolValue getDefault()
```


Bir şekil veya sayfa için varsayılan köprüyi (hyperlink) belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getDel() {#getDel--}
```
public int getDel()
```


Öğenin yerel olarak silinip silinmediğini gösteren bir bayrak. 1 değeri, öğenin yerel olarak silindiğini gösterir.

**Returns:**
int
### getDescription() {#getDescription--}
```
public Str2Value getDescription()
```


Description öğesi, köprüyü (hyperlink) tanımlayan bir metin dizesi içerir.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getExtraInfo() {#getExtraInfo--}
```
public Str2Value getExtraInfo()
```


Bir URL'yi çözümlemek için kullanılacak bilgileri, örneğin bir görüntü haritasının koordinatlarını içerir. Örneğin, x=41 y=7 bir görüntü haritasının koordinatlarını belirtir.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getFrame() {#getFrame--}
```
public Str2Value getFrame()
```


Microsoft Visio bir konteyner uygulamasında etkin belge olarak açıldığında hedeflenecek çerçevenin adını içerir. Varsayılan değer boş bir dizedir.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getID() {#getID--}
```
public int getID()
```


Öğenin ebeveyn öğesi içindeki benzersiz kimliği.

**Returns:**
int
### getInvisible() {#getInvisible--}
```
public BoolValue getInvisible()
```


Invisible öğesi, bir şekil veya sayfa için kısayol menüsünde köprünün (hyperlink) görünüp görünmeyeceğini gösterir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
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
### getNewWindow() {#getNewWindow--}
```
public BoolValue getNewWindow()
```


Microsoft Visio'nun bir köprüyü (hyperlink) izleyerek bir web sayfası veya başka bir Visio belgesi açtığında yeni bir konumda pencere açıp açmayacağını belirtir.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getSortKey() {#getSortKey--}
```
public Str2Value getSortKey()
```


Invisible öğesi, bir şekil veya sayfa için kısayol menüsünde köprünün (hyperlink) görünüp görünmeyeceğini gösterir.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getSubAddress() {#getSubAddress--}
```
public Str2Value getSubAddress()
```


Hedef belge içinde bağlanılacak konumu belirtir.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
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


Bu özelliğin açıklaması için lütfen [getDel()](../../com.aspose.diagram/hyperlink\#getDel--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/hyperlink\#getID--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/hyperlink\#getName--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/hyperlink\#getNameU--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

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

