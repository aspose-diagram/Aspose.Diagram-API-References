---
title: "PdfBookmarkEntry"
second_title: "Aspose.Diagram for Java API Reference"
description: "PdfBookmarkEntry 是 PDF 书签中的一个条目。"
type: docs
weight: 294
url: /zh/java/com.aspose.diagram/pdfbookmarkentry/
---

**Inheritance:**
java.lang.Object
```
public class PdfBookmarkEntry
```

PdfBookmarkEntry 是 PDF 书签中的一个条目。如果当前实例的 Text 属性为 null 或 ""，则当前实例将被隐藏，子项将插入到当前层级。

```
Diagram diagram = new Diagram("temp.vsdx");
         PdfSaveOptions options = new PdfSaveOptions();
         PdfBookmarkEntry pbeRoot = new PdfBookmarkEntry();
         pbeRoot.setText("1.vsdx");
         pbeRoot.setDestination(diagram.getPages().get(0));
         pbeRoot.setSubEntry(new ArrayList());
```
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [PdfBookmarkEntry()](#PdfBookmarkEntry--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDestination()](#getDestination--) | 书签链接指向的页面。 |
| [getSubEntry()](#getSubEntry--) | 书签的子条目。 |
| [getText()](#getText--) | 书签的标题。 |
| [hashCode()](#hashCode--) |  |
| [isCollapse()](#isCollapse--) | 当此属性为 true 时，bookmarkentry 将折叠，否则将展开。 |
| [isOpen()](#isOpen--) | 当此属性为 true 时，bookmarkentry 将展开，否则将折叠。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCollapse(boolean value)](#setCollapse-boolean-) | 有关此属性的描述，请参阅 [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--) |
| [setDestination(Page value)](#setDestination-com.aspose.diagram.Page-) | 有关此属性的描述，请参阅 [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--) |
| [setOpen(boolean value)](#setOpen-boolean-) | 有关此属性的描述，请参阅 [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--) |
| [setSubEntry(ArrayList value)](#setSubEntry-java.util.ArrayList-) | 有关此属性的描述，请参阅 [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--) |
| [setText(String value)](#setText-java.lang.String-) | 有关此属性的描述，请参阅 [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--) |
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
| 参数 | 类型 | 描述 |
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


书签链接指向的页面。

**Returns:**
[Page](../../com.aspose.diagram/page)
### getSubEntry() {#getSubEntry--}
```
public ArrayList getSubEntry()
```


书签的子条目。

**Returns:**
java.util.ArrayList
### getText() {#getText--}
```
public String getText()
```


书签的标题。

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


当此属性为 true 时，bookmarkentry 将折叠，否则将展开。

**Returns:**
boolean
### isOpen() {#isOpen--}
```
public boolean isOpen()
```


当此属性为 true 时，bookmarkentry 将展开，否则将折叠。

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


有关此属性的描述，请参阅 [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | boolean |  |

### setDestination(Page value) {#setDestination-com.aspose.diagram.Page-}
```
public void setDestination(Page value)
```


有关此属性的描述，请参阅 [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setOpen(boolean value) {#setOpen-boolean-}
```
public void setOpen(boolean value)
```


有关此属性的描述，请参阅 [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | boolean |  |

### setSubEntry(ArrayList value) {#setSubEntry-java.util.ArrayList-}
```
public void setSubEntry(ArrayList value)
```


有关此属性的描述，请参阅 [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.ArrayList |  |

### setText(String value) {#setText-java.lang.String-}
```
public void setText(String value)
```


有关此属性的描述，请参阅 [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

