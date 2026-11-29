---
title: "PdfBookmarkEntry"
second_title: "Aspose.Diagram voor Java API-referentie"
description: "PdfBookmarkEntry is een item in een pdf‑bladwijzer."
type: docs
weight: 294
url: /nl/java/com.aspose.diagram/pdfbookmarkentry/
---

**Inheritance:**
java.lang.Object
```
public class PdfBookmarkEntry
```

PdfBookmarkEntry is een entry in pdf-bladwijzer. Als de Text-eigenschap van de huidige instantie null of "", is de huidige instantie verborgen en worden kinderen ingevoegd op het huidige niveau.

```
Diagram diagram = new Diagram("temp.vsdx");
         PdfSaveOptions options = new PdfSaveOptions();
         PdfBookmarkEntry pbeRoot = new PdfBookmarkEntry();
         pbeRoot.setText("1.vsdx");
         pbeRoot.setDestination(diagram.getPages().get(0));
         pbeRoot.setSubEntry(new ArrayList());
```
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [PdfBookmarkEntry()](#PdfBookmarkEntry--) |  |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDestination()](#getDestination--) | De pagina waarnaar de bladwijzerlink verwijst. |
| [getSubEntry()](#getSubEntry--) | SubEntry van een bladwijzer. |
| [getText()](#getText--) | Titel van een bladwijzer. |
| [hashCode()](#hashCode--) |  |
| [isCollapse()](#isCollapse--) | Wanneer deze eigenschap true is, zal de bookmarkentry inklappen, anders zal deze uitvouwen. |
| [isOpen()](#isOpen--) | Wanneer deze eigenschap true is, zal de bookmarkentry uitvouwen, anders zal deze inklappen. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCollapse(boolean value)](#setCollapse-boolean-) | Voor de beschrijving van deze eigenschap, zie [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--) |
| [setDestination(Page value)](#setDestination-com.aspose.diagram.Page-) | Voor de beschrijving van deze eigenschap, zie [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--) |
| [setOpen(boolean value)](#setOpen-boolean-) | Voor de beschrijving van deze eigenschap, zie [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--) |
| [setSubEntry(ArrayList value)](#setSubEntry-java.util.ArrayList-) | Voor de beschrijving van deze eigenschap, zie [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--) |
| [setText(String value)](#setText-java.lang.String-) | Voor de beschrijving van deze eigenschap, zie [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--) |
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
| Parameter | Type | Beschrijving |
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


De pagina waarnaar de bladwijzerlink verwijst.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getSubEntry() {#getSubEntry--}
```
public ArrayList getSubEntry()
```


SubEntry van een bladwijzer.

**Returns:**
java.util.ArrayList
### getText() {#getText--}
```
public String getText()
```


Titel van een bladwijzer.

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


Wanneer deze eigenschap true is, zal de bookmarkentry inklappen, anders zal deze uitvouwen.

**Returns:**
boolean
### isOpen() {#isOpen--}
```
public boolean isOpen()
```


Wanneer deze eigenschap true is, zal de bookmarkentry uitvouwen, anders zal deze inklappen.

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


Voor de beschrijving van deze eigenschap, zie [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | boolean |  |

### setDestination(Page value) {#setDestination-com.aspose.diagram.Page-}
```
public void setDestination(Page value)
```


Voor de beschrijving van deze eigenschap, zie [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setOpen(boolean value) {#setOpen-boolean-}
```
public void setOpen(boolean value)
```


Voor de beschrijving van deze eigenschap, zie [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | boolean |  |

### setSubEntry(ArrayList value) {#setSubEntry-java.util.ArrayList-}
```
public void setSubEntry(ArrayList value)
```


Voor de beschrijving van deze eigenschap, zie [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.util.ArrayList |  |

### setText(String value) {#setText-java.lang.String-}
```
public void setText(String value)
```


Voor de beschrijving van deze eigenschap, zie [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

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
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

