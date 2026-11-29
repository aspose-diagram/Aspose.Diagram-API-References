---
title: "PdfBookmarkEntry"
second_title: "Aspose.Diagram για Java API Reference"
description: "Το PdfBookmarkEntry είναι μια καταχώρηση στο σελιδοδείκτη pdf."
type: docs
weight: 294
url: /el/java/com.aspose.diagram/pdfbookmarkentry/
---

**Inheritance:**
java.lang.Object
```
public class PdfBookmarkEntry
```

PdfBookmarkEntry είναι μια καταχώρηση στο σελιδοδείκτη PDF. Εάν η ιδιότητα Text της τρέχουσας instance είναι null ή "", η τρέχουσα instance θα είναι κρυφή και τα παιδιά θα εισαχθούν στο τρέχον επίπεδο.

```
Diagram diagram = new Diagram("temp.vsdx");
         PdfSaveOptions options = new PdfSaveOptions();
         PdfBookmarkEntry pbeRoot = new PdfBookmarkEntry();
         pbeRoot.setText("1.vsdx");
         pbeRoot.setDestination(diagram.getPages().get(0));
         pbeRoot.setSubEntry(new ArrayList());
```
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [PdfBookmarkEntry()](#PdfBookmarkEntry--) |  |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDestination()](#getDestination--) | Η σελίδα στην οποία οδηγεί ο σύνδεσμος σελιδοδείκτη. |
| [getSubEntry()](#getSubEntry--) | Υποκαταχώρηση ενός σελιδοδείκτη. |
| [getText()](#getText--) | Τίτλος ενός σελιδοδείκτη. |
| [hashCode()](#hashCode--) |  |
| [isCollapse()](#isCollapse--) | Όταν αυτή η ιδιότητα είναι true, το bookmarkentry θα καταρρεύσει, διαφορετικά θα επεκταθεί. |
| [isOpen()](#isOpen--) | Όταν αυτή η ιδιότητα είναι true, το bookmarkentry θα επεκταθεί, διαφορετικά θα καταρρεύσει. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCollapse(boolean value)](#setCollapse-boolean-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--) |
| [setDestination(Page value)](#setDestination-com.aspose.diagram.Page-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--) |
| [setOpen(boolean value)](#setOpen-boolean-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--) |
| [setSubEntry(ArrayList value)](#setSubEntry-java.util.ArrayList-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--) |
| [setText(String value)](#setText-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--) |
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
| Παράμετρος | Τύπος | Περιγραφή |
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


Η σελίδα στην οποία οδηγεί ο σύνδεσμος σελιδοδείκτη.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getSubEntry() {#getSubEntry--}
```
public ArrayList getSubEntry()
```


Υποκαταχώρηση ενός σελιδοδείκτη.

**Returns:**
java.util.ArrayList
### getText() {#getText--}
```
public String getText()
```


Τίτλος ενός σελιδοδείκτη.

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


Όταν αυτή η ιδιότητα είναι true, το bookmarkentry θα καταρρεύσει, διαφορετικά θα επεκταθεί.

**Returns:**
boolean
### isOpen() {#isOpen--}
```
public boolean isOpen()
```


Όταν αυτή η ιδιότητα είναι true, το bookmarkentry θα επεκταθεί, διαφορετικά θα καταρρεύσει.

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


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | boolean |  |

### setDestination(Page value) {#setDestination-com.aspose.diagram.Page-}
```
public void setDestination(Page value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setOpen(boolean value) {#setOpen-boolean-}
```
public void setOpen(boolean value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | boolean |  |

### setSubEntry(ArrayList value) {#setSubEntry-java.util.ArrayList-}
```
public void setSubEntry(ArrayList value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.util.ArrayList |  |

### setText(String value) {#setText-java.lang.String-}
```
public void setText(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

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
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

