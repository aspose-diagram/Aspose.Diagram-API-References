---
title: "Master"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Belge için bir master tanımlayan öğeleri içerir."
type: docs
weight: 257
url: /tr/java/com.aspose.diagram/master/
---

**Inheritance:**
java.lang.Object
```
public class Master
```

Belge için bir master tanımlayan öğeleri içerir. Master, çizimler oluşturmak için tekrar tekrar kullandığınız bir şablondaki şekildir. Bir şekli şablondan çizim sayfasına sürüklediğinizde, şekil o master'ın bir örneği haline gelir ve master'ın yerel bir kopyası belgeye dahil edilir.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Master()](#Master--) | Yapıcı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [deepClone()](#deepClone--) | Bu örneğin derin bir kopyasını oluşturur. |
| [dispose()](#dispose--) | Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAlignName()](#getAlignName--) | Şablon penceresindeki master'ın metninin sola, sağa veya ortaya hizalanıp hizalanmadığını belirtir. |
| [getBaseID()](#getBaseID--) | Belgeler arasında master'ı tanımlayan bir GUID (küresel benzersiz tanımlayıcı). |
| [getClass()](#getClass--) |  |
| [getConnects()](#getConnects--) | Bir çizimde iki şekil arasındaki her bağlantı için bir Connect öğesi içerir. |
| [getHidden()](#getHidden--) | Ana öğenin kullanıcı arayüzünde gizli olup olmadığını belirtir. |
| [getID()](#getID--) | Öğenin ebeveyn öğesi içindeki benzersiz kimliği. |
| [getIcon()](#getIcon--) | Bir belge içindeki Master veya MasterShortcut öğesi için MIME (Multipurpose Internet Mail Extensions) kodlu ikili simgeyi (.ico formatında) belirtir. |
| [getIconSize()](#getIconSize--) | Öğenin simgesinin boyutu. |
| [getIconUpdate()](#getIconUpdate--) | Simgesinin, ana öğeden otomatik olarak oluşturulup oluşturulmayacağını belirtir. |
| [getMatchByName()](#getMatchByName--) | MatchByName özniteliği, bir ana öğe örneği çizim sayfasına bırakıldığında Microsoft Visio'nun bir belge ana öğesinin zaten mevcut olup olmadığını nasıl belirleyeceğini belirler. |
| [getName()](#getName--) | Öğenin adı. |
| [getNameU()](#getNameU--) | Öğenin evrensel adı. |
| [getPageSheet()](#getPageSheet--) | Sayfa veya Master öğesi için sayfa sayfasını tanımlayan öğeleri içerir. |
| [getPatternFlags()](#getPatternFlags--) | PatternFlags özniteliği, bir ana öğenin özel bir desen olarak davranıp davranmayacağını belirler. |
| [getPrompt()](#getPrompt--) | Öğe için durum çubuğu ve araç ipucu istemi. |
| [getShapes()](#getShapes--) | Shape nesnelerinin koleksiyonu. |
| [getUniqueID()](#getUniqueID--) | Belge içinde ana öğeyi tanımlayan bir GUID. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAlignName(int value)](#setAlignName-int-) | Bu özelliğin açıklaması için lütfen [getAlignName()](../../com.aspose.diagram/master\#getAlignName--) |
| [setBaseID(UUID value)](#setBaseID-java.util.UUID-) | Bu özelliğin açıklaması için lütfen [getBaseID()](../../com.aspose.diagram/master\#getBaseID--) |
| [setHidden(int value)](#setHidden-int-) | Bu özelliğin açıklaması için lütfen [getHidden()](../../com.aspose.diagram/master\#getHidden--) |
| [setID(int value)](#setID-int-) | Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/master\#getID--) |
| [setIcon(byte[] value)](#setIcon-byte---) | Bu özelliğin açıklaması için lütfen [getIcon()](../../com.aspose.diagram/master\#getIcon--) |
| [setIconSize(int value)](#setIconSize-int-) | Bu özelliğin açıklaması için lütfen [getIconSize()](../../com.aspose.diagram/master\#getIconSize--) |
| [setIconUpdate(int value)](#setIconUpdate-int-) | Bu özelliğin açıklaması için lütfen [getIconUpdate()](../../com.aspose.diagram/master\#getIconUpdate--) |
| [setMatchByName(int value)](#setMatchByName-int-) | Bu özelliğin açıklaması için lütfen [getMatchByName()](../../com.aspose.diagram/master\#getMatchByName--) |
| [setName(String value)](#setName-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/master\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/master\#getNameU--) |
| [setPatternFlags(int value)](#setPatternFlags-int-) | Bu özelliğin açıklaması için lütfen [getPatternFlags()](../../com.aspose.diagram/master\#getPatternFlags--) |
| [setPrompt(String value)](#setPrompt-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getPrompt()](../../com.aspose.diagram/master\#getPrompt--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | Bu özelliğin açıklaması için lütfen [getUniqueID()](../../com.aspose.diagram/master\#getUniqueID--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Master() {#Master--}
```
public Master()
```


Yapıcı.

### deepClone() {#deepClone--}
```
public Object deepClone()
```


Bu örneğin derin bir kopyasını oluşturur.

**Returns:**
java.lang.Object -
### dispose() {#dispose--}
```
public void dispose()
```


Yönetilmeyen kaynakların serbest bırakılması, bırakılması veya sıfırlanmasıyla ilgili uygulama tanımlı görevleri yürütür.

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
### getAlignName() {#getAlignName--}
```
public int getAlignName()
```


Şablon penceresindeki master'ın metninin sola, sağa veya ortaya hizalanıp hizalanmadığını belirtir.

**Returns:**
int
### getBaseID() {#getBaseID--}
```
public UUID getBaseID()
```


Belgeler arasında master'ı tanımlayan bir GUID (küresel benzersiz tanımlayıcı).

**Returns:**
java.util.UUID
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnects() {#getConnects--}
```
public ConnectCollection getConnects()
```


Bir çizimde iki şekil arasındaki her bağlantı için bir Connect öğesi içerir.

**Returns:**
[ConnectCollection](../../com.aspose.diagram/connectcollection)
### getHidden() {#getHidden--}
```
public int getHidden()
```


Ana öğenin kullanıcı arayüzünde gizli olup olmadığını belirtir.

**Returns:**
int
### getID() {#getID--}
```
public int getID()
```


Öğenin ebeveyn öğesi içindeki benzersiz kimliği.

**Returns:**
int
### getIcon() {#getIcon--}
```
public byte[] getIcon()
```


Bir belge içindeki Master veya MasterShortcut öğesi için MIME (Multipurpose Internet Mail Extensions) kodlu ikili simgeyi (.ico formatında) belirtir.

**Returns:**
byte[]
### getIconSize() {#getIconSize--}
```
public int getIconSize()
```


Öğenin simgesinin boyutu.

**Returns:**
int
### getIconUpdate() {#getIconUpdate--}
```
public int getIconUpdate()
```


Simgesinin, ana öğeden otomatik olarak oluşturulup oluşturulmayacağını belirtir.

**Returns:**
int
### getMatchByName() {#getMatchByName--}
```
public int getMatchByName()
```


MatchByName özniteliği, bir ana öğe örneği çizim sayfasına bırakıldığında Microsoft Visio'nun bir belge ana öğesinin zaten mevcut olup olmadığını nasıl belirleyeceğini belirler. Bu, belge ana öğesinde yapılan değişikliklerin, örnekler bağımsız bir şablon dosyasından sürüklenmiş olsa bile, ana öğenin yeni örneklerine uygulanmasını sağlar.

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
### getPageSheet() {#getPageSheet--}
```
public PageSheet getPageSheet()
```


Sayfa veya Master öğesi için sayfa sayfasını tanımlayan öğeleri içerir.

**Returns:**
[PageSheet](../../com.aspose.diagram/pagesheet)
### getPatternFlags() {#getPatternFlags--}
```
public int getPatternFlags()
```


PatternFlags özniteliği, bir ana öğenin özel bir desen olarak davranıp davranmayacağını belirler.

**Returns:**
int
### getPrompt() {#getPrompt--}
```
public String getPrompt()
```


Öğe için durum çubuğu ve araç ipucu istemi.

**Returns:**
java.lang.String
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Shape nesnelerinin koleksiyonu.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


Belge içinde ana öğeyi tanımlayan bir GUID.

**Returns:**
java.util.UUID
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




### setAlignName(int value) {#setAlignName-int-}
```
public void setAlignName(int value)
```


Bu özelliğin açıklaması için lütfen [getAlignName()](../../com.aspose.diagram/master\#getAlignName--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setBaseID(UUID value) {#setBaseID-java.util.UUID-}
```
public void setBaseID(UUID value)
```


Bu özelliğin açıklaması için lütfen [getBaseID()](../../com.aspose.diagram/master\#getBaseID--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.util.UUID |  |

### setHidden(int value) {#setHidden-int-}
```
public void setHidden(int value)
```


Bu özelliğin açıklaması için lütfen [getHidden()](../../com.aspose.diagram/master\#getHidden--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/master\#getID--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setIcon(byte[] value) {#setIcon-byte---}
```
public void setIcon(byte[] value)
```


Bu özelliğin açıklaması için lütfen [getIcon()](../../com.aspose.diagram/master\#getIcon--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | byte[] |  |

### setIconSize(int value) {#setIconSize-int-}
```
public void setIconSize(int value)
```


Bu özelliğin açıklaması için lütfen [getIconSize()](../../com.aspose.diagram/master\#getIconSize--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setIconUpdate(int value) {#setIconUpdate-int-}
```
public void setIconUpdate(int value)
```


Bu özelliğin açıklaması için lütfen [getIconUpdate()](../../com.aspose.diagram/master\#getIconUpdate--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setMatchByName(int value) {#setMatchByName-int-}
```
public void setMatchByName(int value)
```


Bu özelliğin açıklaması için lütfen [getMatchByName()](../../com.aspose.diagram/master\#getMatchByName--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/master\#getName--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/master\#getNameU--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setPatternFlags(int value) {#setPatternFlags-int-}
```
public void setPatternFlags(int value)
```


Bu özelliğin açıklaması için lütfen [getPatternFlags()](../../com.aspose.diagram/master\#getPatternFlags--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### setPrompt(String value) {#setPrompt-java.lang.String-}
```
public void setPrompt(String value)
```


Bu özelliğin açıklaması için lütfen [getPrompt()](../../com.aspose.diagram/master\#getPrompt--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


Bu özelliğin açıklaması için lütfen [getUniqueID()](../../com.aspose.diagram/master\#getUniqueID--)

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.util.UUID |  |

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

