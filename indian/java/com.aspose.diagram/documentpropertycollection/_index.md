---
title: "DocumentPropertyCollection"
second_title: "Aspose.Diagram for Java API Reference"
description: "संग्रहों के लिए आधार वर्ग।"
type: docs
weight: 135
url: /hi/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

संग्रहों के लिए आधार वर्ग।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [clear()](#clear--) | संग्रह से सभी प्रॉपर्टी हटाता है। |
| [contains(String name)](#contains-java.lang.String-) | यदि निर्दिष्ट नाम वाली प्रॉपर्टी संग्रह में मौजूद है तो true लौटाता है। |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | इंडेक्स द्वारा एक [DocumentProperty](../../com.aspose.diagram/documentproperty) ऑब्जेक्ट लौटाता है। |
| [get(String name)](#get-java.lang.String-) | प्रॉपर्टी के नाम द्वारा एक [DocumentProperty](../../com.aspose.diagram/documentproperty) ऑब्जेक्ट लौटाता है। |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | संग्रह में आइटमों की संख्या प्राप्त करता है। |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | नाम द्वारा प्रॉपर्टी का इंडेक्स प्राप्त करता है। |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | निर्दिष्ट इंडेक्स पर प्रॉपर्टी हटाता है। |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


संग्रह से सभी प्रॉपर्टी हटाता है।

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


यदि निर्दिष्ट नाम वाली प्रॉपर्टी संग्रह में मौजूद है तो true लौटाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| name | java.lang.String | प्रॉपर्टी का केस-इंसेंसिटिव नाम। |

**Returns:**
boolean - यदि प्रॉपर्टी संग्रह में मौजूद है तो True; अन्यथा false।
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
### get(int index) {#get-int-}
```
public DocumentProperty get(int index)
```


इंडेक्स द्वारा एक [DocumentProperty](../../com.aspose.diagram/documentproperty) ऑब्जेक्ट लौटाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| index | int | [DocumentProperty](../../com.aspose.diagram/documentproperty) को प्राप्त करने का शून्य-आधारित इंडेक्स। |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


प्रॉपर्टी के नाम द्वारा एक [DocumentProperty](../../com.aspose.diagram/documentproperty) ऑब्जेक्ट लौटाता है।

यदि निर्दिष्ट नाम वाली प्रॉपर्टी नहीं मिलती है तो null लौटाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| name | java.lang.String | प्राप्त करने के लिए प्रॉपर्टी का केस-इंसेंसिटिव नाम। |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCount() {#getCount--}
```
public int getCount()
```


संग्रह में आइटमों की संख्या प्राप्त करता है।

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(String name) {#indexOf-java.lang.String-}
```
public int indexOf(String name)
```


नाम द्वारा प्रॉपर्टी का इंडेक्स प्राप्त करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| name | java.lang.String | प्रॉपर्टी का केस-इंसेंसिटिव नाम। |

**Returns:**
int - शून्य-आधारित इंडेक्स। यदि नहीं मिला तो नकारात्मक मान।
### iterator() {#iterator--}
```
public Iterator iterator()
```




**Returns:**
java.util.Iterator - 
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```


निर्दिष्ट इंडेक्स पर प्रॉपर्टी हटाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| इंडेक्स | int | शून्य-आधारित इंडेक्स। |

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

