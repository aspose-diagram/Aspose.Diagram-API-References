---
title: "DocumentProperty"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Özel veya yerleşik bir belge özelliğini temsil eder."
type: docs
weight: 134
url: /tr/java/com.aspose.diagram/documentproperty/
---

**Inheritance:**
java.lang.Object
```
public class DocumentProperty
```

Özel veya yerleşik bir belge özelliğini temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getName()](#getName--) | Özelliğin adını döndürür. |
| [getSource()](#getSource--) | Bağlantılı içerik kaynağı. |
| [getValue()](#getValue--) | özelliğin değeri. |
| [hashCode()](#hashCode--) |  |
| [isGeneratedName()](#isGeneratedName--) | Bu özelliğin OLE2 depolamasında bir adı yoksa ve yalnızca genel API için benzersiz bir ad oluşturulduysa true döndürür. |
| [isLinkedToContent()](#isLinkedToContent--) | Bu özelliğin içeriğe bağlı olup olmadığını gösterir |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setValue(Object value)](#setValue-java.lang.Object-) | Bu özelliğin açıklaması için lütfen [getValue()](../../com.aspose.diagram/documentproperty\#getValue--) adresine bakın |
| [toBool()](#toBool--) | Özellik değerini bool olarak döndürür. |
| [toDateTime()](#toDateTime--) | Özellik değerini yerel saat diliminde DateTime olarak döndürür. |
| [toDouble()](#toDouble--) | Özellik değerini double olarak döndürür. |
| [toInt()](#toInt--) | Özellik değerini integer olarak döndürür. |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getName() {#getName--}
```
public String getName()
```


Özelliğin adını döndürür.

**Returns:**
java.lang.String
### getSource() {#getSource--}
```
public String getSource()
```


Bağlantılı içerik kaynağı.

**Returns:**
java.lang.String
### getValue() {#getValue--}
```
public Object getValue()
```


özelliğin değeri.

**Returns:**
java.lang.Object
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isGeneratedName() {#isGeneratedName--}
```
public boolean isGeneratedName()
```


Bu özelliğin OLE2 depolamasında bir adı yoksa ve yalnızca genel API için benzersiz bir ad oluşturulduysa true döndürür.

**Returns:**
boolean
### isLinkedToContent() {#isLinkedToContent--}
```
public boolean isLinkedToContent()
```


Bu özelliğin içeriğe bağlı olup olmadığını gösterir

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setValue(Object value) {#setValue-java.lang.Object-}
```
public void setValue(Object value)
```


Bu özelliğin açıklaması için lütfen [getValue()](../../com.aspose.diagram/documentproperty\#getValue--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.Object |  |

### toBool() {#toBool--}
```
public boolean toBool()
```


Özellik değerini bool olarak döndürür.

Özellik tipi PropertyType.Boolean değilse bir istisna fırlatır.

**Returns:**
boolean
### toDateTime() {#toDateTime--}
```
public DateTime toDateTime()
```


Özellik değerini yerel saat diliminde DateTime olarak döndürür.

Özellik tipi PropertyType.Date değilse bir istisna fırlatır.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### toDouble() {#toDouble--}
```
public double toDouble()
```


Özellik değerini double olarak döndürür. Özellik tipi PropertyType.Float değilse bir istisna fırlatır.

**Returns:**
double
### toInt() {#toInt--}
```
public int toInt()
```


Özellik değerini integer olarak döndürür. Özellik tipi PropertyType.Number değilse bir istisna fırlatır.

**Returns:**
int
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

