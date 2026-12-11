---
title: "PdfBookmarkEntry"
second_title: "Aspose.Diagram for Java API Reference"
description: "PdfBookmarkEntry — это запись в закладках PDF."
type: docs
weight: 294
url: /ru/java/com.aspose.diagram/pdfbookmarkentry/
---

**Inheritance:**
java.lang.Object
```
public class PdfBookmarkEntry
```

PdfBookmarkEntry является записью в закладке PDF. если свойство Text текущего экземпляра равно null или "", текущий экземпляр будет скрыт, а дочерние элементы будут вставлены на текущем уровне.

```
Diagram diagram = new Diagram("temp.vsdx");
         PdfSaveOptions options = new PdfSaveOptions();
         PdfBookmarkEntry pbeRoot = new PdfBookmarkEntry();
         pbeRoot.setText("1.vsdx");
         pbeRoot.setDestination(diagram.getPages().get(0));
         pbeRoot.setSubEntry(new ArrayList());
```
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PdfBookmarkEntry()](#PdfBookmarkEntry--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDestination()](#getDestination--) | Страница, к которой ведёт ссылка закладки. |
| [getSubEntry()](#getSubEntry--) | Подзапись закладки. |
| [getText()](#getText--) | Заголовок закладки. |
| [hashCode()](#hashCode--) |  |
| [isCollapse()](#isCollapse--) | Когда это свойство истинно, запись закладки будет свернута, иначе она будет развернута. |
| [isOpen()](#isOpen--) | Когда это свойство истинно, запись закладки будет развернута, иначе она будет свернута. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCollapse(boolean value)](#setCollapse-boolean-) | Для описания этого свойства, пожалуйста, см. [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--) |
| [setDestination(Page value)](#setDestination-com.aspose.diagram.Page-) | Для описания этого свойства, пожалуйста, см. [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--) |
| [setOpen(boolean value)](#setOpen-boolean-) | Для описания этого свойства, пожалуйста, см. [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--) |
| [setSubEntry(ArrayList value)](#setSubEntry-java.util.ArrayList-) | Для описания этого свойства, пожалуйста, см. [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--) |
| [setText(String value)](#setText-java.lang.String-) | Для описания этого свойства, пожалуйста, см. [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--) |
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
| Параметр | Тип | Описание |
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


Страница, к которой ведёт ссылка закладки.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getSubEntry() {#getSubEntry--}
```
public ArrayList getSubEntry()
```


Подзапись закладки.

**Returns:**
java.util.ArrayList
### getText() {#getText--}
```
public String getText()
```


Заголовок закладки.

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


Когда это свойство истинно, запись закладки будет свернута, иначе она будет развернута.

**Returns:**
boolean
### isOpen() {#isOpen--}
```
public boolean isOpen()
```


Когда это свойство истинно, запись закладки будет развернута, иначе она будет свернута.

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


Для описания этого свойства, пожалуйста, см. [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | boolean |  |

### setDestination(Page value) {#setDestination-com.aspose.diagram.Page-}
```
public void setDestination(Page value)
```


Для описания этого свойства, пожалуйста, см. [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setOpen(boolean value) {#setOpen-boolean-}
```
public void setOpen(boolean value)
```


Для описания этого свойства, пожалуйста, см. [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | boolean |  |

### setSubEntry(ArrayList value) {#setSubEntry-java.util.ArrayList-}
```
public void setSubEntry(ArrayList value)
```


Для описания этого свойства, пожалуйста, см. [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.ArrayList |  |

### setText(String value) {#setText-java.lang.String-}
```
public void setText(String value)
```


Для описания этого свойства, пожалуйста, см. [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

