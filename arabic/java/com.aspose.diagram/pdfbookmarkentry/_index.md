---
title: "PdfBookmarkEntry"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "PdfBookmarkEntry هو إدخال في إشارة مرجعية PDF."
type: docs
weight: 294
url: /ar/java/com.aspose.diagram/pdfbookmarkentry/
---

**Inheritance:**
java.lang.Object
```
public class PdfBookmarkEntry
```

PdfBookmarkEntry هو إدخال في إشارة مرجعية PDF. إذا كانت خاصية Text للنسخة الحالية فارغة أو "", سيتم إخفاء النسخة الحالية وسيتم إدراج الأطفال في المستوى الحالي.

```
Diagram diagram = new Diagram("temp.vsdx");
         PdfSaveOptions options = new PdfSaveOptions();
         PdfBookmarkEntry pbeRoot = new PdfBookmarkEntry();
         pbeRoot.setText("1.vsdx");
         pbeRoot.setDestination(diagram.getPages().get(0));
         pbeRoot.setSubEntry(new ArrayList());
```
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [PdfBookmarkEntry()](#PdfBookmarkEntry--) |  |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDestination()](#getDestination--) | الصفحة التي يرتبط بها رابط الإشارة المرجعية. |
| [getSubEntry()](#getSubEntry--) | إدخال فرعي لإشارة مرجعية. |
| [getText()](#getText--) | عنوان إشارة مرجعية. |
| [hashCode()](#hashCode--) |  |
| [isCollapse()](#isCollapse--) | عند كون هذه الخاصية صحيحة، سيُطيّح عنصر الإشارة المرجعية، وإلا سيتوسع. |
| [isOpen()](#isOpen--) | عند كون هذه الخاصية صحيحة، سيتوسع عنصر الإشارة المرجعية، وإلا سيُطيّح. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCollapse(boolean value)](#setCollapse-boolean-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--) |
| [setDestination(Page value)](#setDestination-com.aspose.diagram.Page-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--) |
| [setOpen(boolean value)](#setOpen-boolean-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--) |
| [setSubEntry(ArrayList value)](#setSubEntry-java.util.ArrayList-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--) |
| [setText(String value)](#setText-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--) |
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
| معامل | النوع | الوصف |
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


الصفحة التي يرتبط بها رابط الإشارة المرجعية.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getSubEntry() {#getSubEntry--}
```
public ArrayList getSubEntry()
```


إدخال فرعي لإشارة مرجعية.

**Returns:**
java.util.ArrayList
### getText() {#getText--}
```
public String getText()
```


عنوان إشارة مرجعية.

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


عند كون هذه الخاصية صحيحة، سيُطيّح عنصر الإشارة المرجعية، وإلا سيتوسع.

**Returns:**
boolean
### isOpen() {#isOpen--}
```
public boolean isOpen()
```


عند كون هذه الخاصية صحيحة، سيتوسع عنصر الإشارة المرجعية، وإلا سيُطيّح.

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


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setDestination(Page value) {#setDestination-com.aspose.diagram.Page-}
```
public void setDestination(Page value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setOpen(boolean value) {#setOpen-boolean-}
```
public void setOpen(boolean value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setSubEntry(ArrayList value) {#setSubEntry-java.util.ArrayList-}
```
public void setSubEntry(ArrayList value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.util.ArrayList |  |

### setText(String value) {#setText-java.lang.String-}
```
public void setText(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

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
| معامل | النوع | الوصف |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

