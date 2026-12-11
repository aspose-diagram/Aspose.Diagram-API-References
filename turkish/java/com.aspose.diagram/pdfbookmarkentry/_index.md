---
title: "PdfBookmarkEntry"
second_title: "Aspose.Diagram for Java API Referansı"
description: "PdfBookmarkEntry, pdf yer imlerinde bir giriştir."
type: docs
weight: 294
url: /tr/java/com.aspose.diagram/pdfbookmarkentry/
---

**Inheritance:**
java.lang.Object
```
public class PdfBookmarkEntry
```

PdfBookmarkEntry, pdf yer iminde bir giriştir. Eğer mevcut örneğin Text özelliği null ya da "", mevcut örnek gizlenecek ve alt öğeler mevcut seviyeye eklenecektir.

```
Diagram diagram = new Diagram("temp.vsdx");
         PdfSaveOptions options = new PdfSaveOptions();
         PdfBookmarkEntry pbeRoot = new PdfBookmarkEntry();
         pbeRoot.setText("1.vsdx");
         pbeRoot.setDestination(diagram.getPages().get(0));
         pbeRoot.setSubEntry(new ArrayList());
```
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [PdfBookmarkEntry()](#PdfBookmarkEntry--) |  |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDestination()](#getDestination--) | Yer imi bağlantısının yönlendirildiği sayfa. |
| [getSubEntry()](#getSubEntry--) | Bir yer iminin alt girişi. |
| [getText()](#getText--) | Bir yer iminin başlığı. |
| [hashCode()](#hashCode--) |  |
| [isCollapse()](#isCollapse--) | Bu özellik true olduğunda, bookmarkentry daralır, aksi takdirde genişler. |
| [isOpen()](#isOpen--) | Bu özellik true olduğunda, bookmarkentry genişler, aksi takdirde daralır. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCollapse(boolean value)](#setCollapse-boolean-) | Bu özelliğin açıklaması için lütfen [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--) adresine bakın |
| [setDestination(Page value)](#setDestination-com.aspose.diagram.Page-) | Bu özelliğin açıklaması için lütfen [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--) adresine bakın |
| [setOpen(boolean value)](#setOpen-boolean-) | Bu özelliğin açıklaması için lütfen [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--) adresine bakın |
| [setSubEntry(ArrayList value)](#setSubEntry-java.util.ArrayList-) | Bu özelliğin açıklaması için lütfen [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--) adresine bakın |
| [setText(String value)](#setText-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--) adresine bakın |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PdfBookmarkEntry() {#PdfBookmarkEntry--}
```
public PdfBookmarkEntry()
```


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
### getDestination() {#getDestination--}
```
public Page getDestination()
```


Yer imi bağlantısının yönlendirildiği sayfa.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getSubEntry() {#getSubEntry--}
```
public ArrayList getSubEntry()
```


Bir yer iminin alt girişi.

**Returns:**
java.util.ArrayList
### getText() {#getText--}
```
public String getText()
```


Bir yer iminin başlığı.

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isCollapse() {#isCollapse--}
```
public boolean isCollapse()
```


Bu özellik true olduğunda, bookmarkentry daralır, aksi takdirde genişler.

**Returns:**
boolean
### isOpen() {#isOpen--}
```
public boolean isOpen()
```


Bu özellik true olduğunda, bookmarkentry genişler, aksi takdirde daralır.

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




### setCollapse(boolean value) {#setCollapse-boolean-}
```
public void setCollapse(boolean value)
```


Bu özelliğin açıklaması için lütfen [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setDestination(Page value) {#setDestination-com.aspose.diagram.Page-}
```
public void setDestination(Page value)
```


Bu özelliğin açıklaması için lütfen [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setOpen(boolean value) {#setOpen-boolean-}
```
public void setOpen(boolean value)
```


Bu özelliğin açıklaması için lütfen [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setSubEntry(ArrayList value) {#setSubEntry-java.util.ArrayList-}
```
public void setSubEntry(ArrayList value)
```


Bu özelliğin açıklaması için lütfen [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--) adresine bakın

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.util.ArrayList |  |

### setText(String value) {#setText-java.lang.String-}
```
public void setText(String value)
```


Bu özelliğin açıklaması için lütfen [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--) adresine bakın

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

