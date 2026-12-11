---
title: "DocumentProperty"
second_title: "Aspose.Diagram for Java API Reference"
description: "एक कस्टम या निर्मित दस्तावेज़ गुण का प्रतिनिधित्व करता है।"
type: docs
weight: 134
url: /hi/java/com.aspose.diagram/documentproperty/
---

**Inheritance:**
java.lang.Object
```
public class DocumentProperty
```

एक कस्टम या निर्मित दस्तावेज़ गुण का प्रतिनिधित्व करता है।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getName()](#getName--) | प्रॉपर्टी का नाम लौटाता है। |
| [getSource()](#getSource--) | लिंक्ड कंटेंट स्रोत। |
| [getValue()](#getValue--) | प्रॉपर्टी का मान। |
| [hashCode()](#hashCode--) |  |
| [isGeneratedName()](#isGeneratedName--) | यदि इस प्रॉपर्टी का OLE2 स्टोरेज में कोई नाम नहीं है और सार्वजनिक API के लिए केवल एक अनूठा नाम उत्पन्न किया गया है तो true लौटाता है। |
| [isLinkedToContent()](#isLinkedToContent--) | यह दर्शाता है कि यह प्रॉपर्टी सामग्री से जुड़ी है या नहीं |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setValue(Object value)](#setValue-java.lang.Object-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getValue()](../../com.aspose.diagram/documentproperty\#getValue--) |
| [toBool()](#toBool--) | प्रॉपर्टी मान को बूल के रूप में लौटाता है। |
| [toDateTime()](#toDateTime--) | प्रॉपर्टी मान को स्थानीय टाइमज़ोन में DateTime के रूप में लौटाता है। |
| [toDouble()](#toDouble--) | प्रॉपर्टी मान को डबल के रूप में लौटाता है। |
| [toInt()](#toInt--) | प्रॉपर्टी मान को इंटीजर के रूप में लौटाता है। |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getName() {#getName--}
```
public String getName()
```


प्रॉपर्टी का नाम लौटाता है।

**Returns:**
java.lang.String
### getSource() {#getSource--}
```
public String getSource()
```


लिंक्ड कंटेंट स्रोत।

**Returns:**
java.lang.String
### getValue() {#getValue--}
```
public Object getValue()
```


प्रॉपर्टी का मान।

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


यदि इस प्रॉपर्टी का OLE2 स्टोरेज में कोई नाम नहीं है और सार्वजनिक API के लिए केवल एक अनूठा नाम उत्पन्न किया गया है तो true लौटाता है।

**Returns:**
boolean
### isLinkedToContent() {#isLinkedToContent--}
```
public boolean isLinkedToContent()
```


यह दर्शाता है कि यह प्रॉपर्टी सामग्री से जुड़ी है या नहीं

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


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getValue()](../../com.aspose.diagram/documentproperty\#getValue--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.Object |  |

### toBool() {#toBool--}
```
public boolean toBool()
```


प्रॉपर्टी मान को बूल के रूप में लौटाता है।

यदि प्रॉपर्टी प्रकार PropertyType.Boolean नहीं है तो एक अपवाद फेंकता है।

**Returns:**
boolean
### toDateTime() {#toDateTime--}
```
public DateTime toDateTime()
```


प्रॉपर्टी मान को स्थानीय टाइमज़ोन में DateTime के रूप में लौटाता है।

यदि प्रॉपर्टी प्रकार PropertyType.Date नहीं है तो एक अपवाद फेंकता है।

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### toDouble() {#toDouble--}
```
public double toDouble()
```


प्रॉपर्टी मान को डबल के रूप में लौटाता है। यदि प्रॉपर्टी प्रकार PropertyType.Float नहीं है तो एक अपवाद फेंकता है।

**Returns:**
double
### toInt() {#toInt--}
```
public int toInt()
```


प्रॉपर्टी मान को इंटीजर के रूप में लौटाता है। यदि प्रॉपर्टी प्रकार PropertyType.Number नहीं है तो एक अपवाद फेंकता है।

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

