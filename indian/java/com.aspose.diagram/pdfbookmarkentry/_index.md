---
title: "PdfBookmarkEntry"
second_title: "Aspose.Diagram for Java API Reference"
description: "PdfBookmarkEntry पीडीएफ बुकमार्क में एक प्रविष्टि है।"
type: docs
weight: 294
url: /hi/java/com.aspose.diagram/pdfbookmarkentry/
---

**Inheritance:**
java.lang.Object
```
public class PdfBookmarkEntry
```

PdfBookmarkEntry पीडीएफ बुकमार्क में एक प्रविष्टि है। यदि वर्तमान इंस्टेंस की Text प्रॉपर्टी null या "" है, तो वर्तमान इंस्टेंस छिपा दिया जाएगा और बच्चों को वर्तमान स्तर पर सम्मिलित किया जाएगा।

```
Diagram diagram = new Diagram("temp.vsdx");
         PdfSaveOptions options = new PdfSaveOptions();
         PdfBookmarkEntry pbeRoot = new PdfBookmarkEntry();
         pbeRoot.setText("1.vsdx");
         pbeRoot.setDestination(diagram.getPages().get(0));
         pbeRoot.setSubEntry(new ArrayList());
```
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [PdfBookmarkEntry()](#PdfBookmarkEntry--) |  |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDestination()](#getDestination--) | पृष्ठ जिस पर बुकमार्क लिंक है। |
| [getSubEntry()](#getSubEntry--) | बुकमार्क की सबएंट्री। |
| [getText()](#getText--) | बुकमार्क का शीर्षक। |
| [hashCode()](#hashCode--) |  |
| [isCollapse()](#isCollapse--) | जब यह प्रॉपर्टी true हो, तो बुकमार्कएंट्री संकुचित हो जाएगी, अन्यथा यह विस्तारित होगी। |
| [isOpen()](#isOpen--) | जब यह प्रॉपर्टी true हो, तो बुकमार्कएंट्री विस्तारित होगी, अन्यथा यह संकुचित हो जाएगी। |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCollapse(boolean value)](#setCollapse-boolean-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--) |
| [setDestination(Page value)](#setDestination-com.aspose.diagram.Page-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--) |
| [setOpen(boolean value)](#setOpen-boolean-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--) |
| [setSubEntry(ArrayList value)](#setSubEntry-java.util.ArrayList-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--) |
| [setText(String value)](#setText-java.lang.String-) | इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--) |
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
| पैरामीटर | टाइप | विवरण |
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


पृष्ठ जिस पर बुकमार्क लिंक है।

**Returns:**
[Page](../../com.aspose.diagram/page)
### getSubEntry() {#getSubEntry--}
```
public ArrayList getSubEntry()
```


बुकमार्क की सबएंट्री।

**Returns:**
java.util.ArrayList
### getText() {#getText--}
```
public String getText()
```


बुकमार्क का शीर्षक।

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


जब यह प्रॉपर्टी true हो, तो बुकमार्कएंट्री संकुचित हो जाएगी, अन्यथा यह विस्तारित होगी।

**Returns:**
boolean
### isOpen() {#isOpen--}
```
public boolean isOpen()
```


जब यह प्रॉपर्टी true हो, तो बुकमार्कएंट्री विस्तारित होगी, अन्यथा यह संकुचित हो जाएगी।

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


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [isCollapse()](../../com.aspose.diagram/pdfbookmarkentry\#isCollapse--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | boolean |  |

### setDestination(Page value) {#setDestination-com.aspose.diagram.Page-}
```
public void setDestination(Page value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getDestination()](../../com.aspose.diagram/pdfbookmarkentry\#getDestination--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setOpen(boolean value) {#setOpen-boolean-}
```
public void setOpen(boolean value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [isOpen()](../../com.aspose.diagram/pdfbookmarkentry\#isOpen--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | boolean |  |

### setSubEntry(ArrayList value) {#setSubEntry-java.util.ArrayList-}
```
public void setSubEntry(ArrayList value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getSubEntry()](../../com.aspose.diagram/pdfbookmarkentry\#getSubEntry--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.util.ArrayList |  |

### setText(String value) {#setText-java.lang.String-}
```
public void setText(String value)
```


इस प्रॉपर्टी का विवरण देखने के लिए, कृपया देखें [getText()](../../com.aspose.diagram/pdfbookmarkentry\#getText--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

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
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

