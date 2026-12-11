---
title: "DocumentSheet"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Bir belgenin ShapeSheet yapısını belirtir."
type: docs
weight: 137
url: /tr/java/com.aspose.diagram/documentsheet/
---

**Inheritance:**
java.lang.Object
```
public class DocumentSheet
```

Bir belgenin ShapeSheet yapısını belirtir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAnnotations()](#getAnnotations--) | Bir belge sayfasına eklenen yorumlar hakkında bilgi içeren öğeleri barındırır. |
| [getClass()](#getClass--) |  |
| [getConnectionABCDs()](#getConnectionABCDs--) | ConnectionABCD öğelerinin bir koleksiyonunu içerir. |
| [getConnections()](#getConnections--) | Connection öğelerinin bir koleksiyonunu içerir. |
| [getDocProps()](#getDocProps--) | Belgenin önizleme kalitesini, kapsamını ve çıktı formatını kontrol eden öğeleri içerir. |
| [getFillStyle()](#getFillStyle--) | Bu stilin dolgu biçimlendirmesini devraldığı StyleSheet öğesi. |
| [getForeign()](#getForeign--) | Microsoft Visio belgesinde kullanılan başka bir programdan bir nesnenin genişlik ve yüksekliğini belirten öğeleri içerir. |
| [getForeignData()](#getForeignData--) | Windows metafile, bitmap veya OLE verisi gibi resim verilerinin MIME (Multipurpose Internet Mail Extensions) kodlu BLOB'unu içerir. |
| [getHyperlinks()](#getHyperlinks--) | Hyperlink öğelerinin bir koleksiyonunu içerir. |
| [getLineStyle()](#getLineStyle--) | Bu stilin çizgi biçimlendirmesini devraldığı StyleSheet öğesi. |
| [getName()](#getName--) | Öğenin adı. |
| [getNameU()](#getNameU--) | Öğenin evrensel adı. |
| [getProps()](#getProps--) | Prop öğelerinin bir koleksiyonunu içerir. |
| [getReviewers()](#getReviewers--) | Bir belge inceleyicisi hakkında tanımlayıcı bilgileri içeren öğeleri içerir. |
| [getScratchs()](#getScratchs--) | Scratch öğelerinin bir koleksiyonunu içerir. |
| [getTextStyle()](#getTextStyle--) | Bu stilin metin biçimlendirmesini devraldığı StyleSheet öğesi. |
| [getUniqueID()](#getUniqueID--) | Şekli tanımlayan bir GUID (küresel benzersiz tanımlayıcı). |
| [getUsers()](#getUsers--) | User öğelerinin bir koleksiyonunu içerir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | Bu özelliğin açıklaması için lütfen [getFillStyle()](../../com.aspose.diagram/documentsheet\#getFillStyle--) adresine bakın |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | Bu özelliğin açıklaması için lütfen [getLineStyle()](../../com.aspose.diagram/documentsheet\#getLineStyle--) adresine bakın |
| [setName(String value)](#setName-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/documentsheet\#getName--) adresine bakın |
| [setNameU(String value)](#setNameU-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/documentsheet\#getNameU--) adresine bakın |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | Bu özelliğin açıklaması için lütfen [getTextStyle()](../../com.aspose.diagram/documentsheet\#getTextStyle--) adresine bakın |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | Bu özelliğin açıklaması için lütfen [getUniqueID()](../../com.aspose.diagram/documentsheet\#getUniqueID--) adresine bakın |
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
### getAnnotations() {#getAnnotations--}
```
public AnnotationCollection getAnnotations()
```


Bir belge sayfasına eklenen yorumlar hakkında bilgi içeren öğeleri barındırır.

**Returns:**
[AnnotationCollection](../../com.aspose.diagram/annotationcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


ConnectionABCD öğelerinin bir koleksiyonunu içerir.

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


Connection öğelerinin bir koleksiyonunu içerir.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getDocProps() {#getDocProps--}
```
public DocProps getDocProps()
```


Belgenin önizleme kalitesini, kapsamını ve çıktı formatını kontrol eden öğeleri içerir.

**Returns:**
[DocProps](../../com.aspose.diagram/docprops)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


Bu stilin dolgu biçimlendirmesini devraldığı StyleSheet öğesi.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


Microsoft Visio belgesinde kullanılan başka bir programdan bir nesnenin genişlik ve yüksekliğini belirten öğeleri içerir. Ayrıca nesnenin görüntüsünün kenarları içinde ne kadar kaydırıldığını belirten öğeleri de içerir.

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


Windows metafile, bitmap veya OLE verisi gibi resim verilerinin MIME (Multipurpose Internet Mail Extensions) kodlu BLOB'unu içerir.

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


Hyperlink öğelerinin bir koleksiyonunu içerir.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


Bu stilin çizgi biçimlendirmesini devraldığı StyleSheet öğesi.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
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
### getProps() {#getProps--}
```
public PropCollection getProps()
```


Prop öğelerinin bir koleksiyonunu içerir.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getReviewers() {#getReviewers--}
```
public ReviewerCollection getReviewers()
```


Bir belge inceleyicisi hakkında tanımlayıcı bilgileri içeren öğeleri içerir.

**Returns:**
[ReviewerCollection](../../com.aspose.diagram/reviewercollection)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


Scratch öğelerinin bir koleksiyonunu içerir.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


Bu stilin metin biçimlendirmesini devraldığı StyleSheet öğesi.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


Şekli tanımlayan bir GUID (küresel benzersiz tanımlayıcı).

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


User öğelerinin bir koleksiyonunu içerir.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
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




### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


Bu özelliğin açıklaması için lütfen [getFillStyle()](../../com.aspose.diagram/documentsheet\#getFillStyle--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


Bu özelliğin açıklaması için lütfen [getLineStyle()](../../com.aspose.diagram/documentsheet\#getLineStyle--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/documentsheet\#getName--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


Bu özelliğin açıklaması için lütfen [getNameU()](../../com.aspose.diagram/documentsheet\#getNameU--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


Bu özelliğin açıklaması için lütfen [getTextStyle()](../../com.aspose.diagram/documentsheet\#getTextStyle--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


Bu özelliğin açıklaması için lütfen [getUniqueID()](../../com.aspose.diagram/documentsheet\#getUniqueID--) adresine bakın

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

