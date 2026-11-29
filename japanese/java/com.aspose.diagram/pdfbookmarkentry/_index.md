---
title: "PdfBookmarkEntry"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "PdfBookmarkEntry は PDF ブックマークのエントリです。"
type: docs
weight: 294
url: /ja/java/com.aspose.diagram/pdfbookmarkentry/
---

**Inheritance:**
java.lang.Object
```
public class PdfBookmarkEntry
```

PdfBookmarkEntry は PDF ブックマークのエントリです。現在のインスタンスの Text プロパティが null または \"\" の場合、現在のインスタンスは非表示になり、子要素は現在のレベルに挿入されます。

```
Diagram diagram = new Diagram("temp.vsdx");
         PdfSaveOptions options = new PdfSaveOptions();
         PdfBookmarkEntry pbeRoot = new PdfBookmarkEntry();
         pbeRoot.setText("1.vsdx");
         pbeRoot.setDestination(diagram.getPages().get(0));
         pbeRoot.setSubEntry(new ArrayList());
```
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [PdfBookmarkEntry()](#PdfBookmarkEntry--) |  |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDestination()](#getDestination--) | ブックマークリンクが指すページです。 |
| [getSubEntry()](#getSubEntry--) | ブックマークのサブエントリです。 |
| [getText()](#getText--) | ブックマークのタイトルです。 |
| [hashCode()](#hashCode--) |  |
| [isCollapse()](#isCollapse--) | このプロパティが true の場合、bookmarkentry は折りたたまれ、そうでない場合は展開されます。 |
| [isOpen()](#isOpen--) | このプロパティが true の場合、bookmarkentry は展開され、そうでない場合は折りたたまれます。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCollapse(boolean value)](#setCollapse-boolean-) | このプロパティの説明については、[isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\\#isCollapse--) を参照してください |
| [setDestination(Page value)](#setDestination-com.aspose.diagram.Page-) | このプロパティの説明については、[getDestination()](../../com.aspose.diagram/pdfbookmarkentry\\#getDestination--) を参照してください |
| [setOpen(boolean value)](#setOpen-boolean-) | このプロパティの説明については、[isOpen()](../../com.aspose.diagram/pdfbookmarkentry\\#isOpen--) を参照してください |
| [setSubEntry(ArrayList value)](#setSubEntry-java.util.ArrayList-) | このプロパティの説明については、[getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\\#getSubEntry--) を参照してください |
| [setText(String value)](#setText-java.lang.String-) | このプロパティの説明については、[getText()](../../com.aspose.diagram/pdfbookmarkentry\\#getText--) を参照してください |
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
| パラメータ | 型 | 説明 |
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


ブックマークリンクが指すページです。

**Returns:**
[Page](../../com.aspose.diagram/page)
### getSubEntry() {#getSubEntry--}
```
public ArrayList getSubEntry()
```


ブックマークのサブエントリです。

**Returns:**
java.util.ArrayList
### getText() {#getText--}
```
public String getText()
```


ブックマークのタイトルです。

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


このプロパティが true の場合、bookmarkentry は折りたたまれ、そうでない場合は展開されます。

**Returns:**
boolean
### isOpen() {#isOpen--}
```
public boolean isOpen()
```


このプロパティが true の場合、bookmarkentry は展開され、そうでない場合は折りたたまれます。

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


このプロパティの説明については、[isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\\#isCollapse--) を参照してください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | boolean |  |

### setDestination(Page value) {#setDestination-com.aspose.diagram.Page-}
```
public void setDestination(Page value)
```


このプロパティの説明については、[getDestination()](../../com.aspose.diagram/pdfbookmarkentry\\#getDestination--) を参照してください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setOpen(boolean value) {#setOpen-boolean-}
```
public void setOpen(boolean value)
```


このプロパティの説明については、[isOpen()](../../com.aspose.diagram/pdfbookmarkentry\\#isOpen--) を参照してください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | boolean |  |

### setSubEntry(ArrayList value) {#setSubEntry-java.util.ArrayList-}
```
public void setSubEntry(ArrayList value)
```


このプロパティの説明については、[getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\\#getSubEntry--) を参照してください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.util.ArrayList |  |

### setText(String value) {#setText-java.lang.String-}
```
public void setText(String value)
```


このプロパティの説明については、[getText()](../../com.aspose.diagram/pdfbookmarkentry\\#getText--) を参照してください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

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
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

