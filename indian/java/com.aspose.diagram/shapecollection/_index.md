---
title: "ShapeCollection"
second_title: "Aspose.Diagram for Java API Reference"
description: "आकारों का संग्रह।"
type: docs
weight: 379
url: /hi/java/com.aspose.diagram/shapecollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class ShapeCollection extends Collection<Shape>
```

आकारों का संग्रह।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(Shape item)](#add-com.aspose.diagram.Shape-) | संग्रह में आकार जोड़ें। |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getInnerList()](#getInnerList--) |  |
| [getShape(String name)](#getShape-java.lang.String-) | निर्दिष्ट नाम पर तत्व प्राप्त करता है। |
| [getShape(long ID)](#getShape-long-) | निर्दिष्ट ID पर तत्व प्राप्त करता है। |
| [getShapeIncludingChild(int id)](#getShapeIncludingChild-int-) | निर्दिष्ट आईडी पर उसका चाइल्ड आकार सहित तत्व प्राप्त करता है। |
| [getShapeIncludingChild(String name)](#getShapeIncludingChild-java.lang.String-) | निर्दिष्ट नाम पर उसका चाइल्ड आकार सहित तत्व प्राप्त करता है। |
| [group(Shape[] groupItems)](#group-com.aspose.diagram.Shape---) | आकारों को समूहित करें। |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(Shape item)](#remove-com.aspose.diagram.Shape-) | संग्रह से आकार को हटाएँ। |
| [removeAt(int index)](#removeAt-int-) |  |
| [removeDependsOn(Shape item)](#removeDependsOn-com.aspose.diagram.Shape-) | संग्रह से DEPENDSON आकार सहित सभी आकारों को हटाएँ। |
| [toString()](#toString--) |  |
| [unGroup(Shape groupShape)](#unGroup-com.aspose.diagram.Shape-) | आकार को अनसमूहित करें। |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### add(T o) {#add-T-}
```
public int add(T o)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(Shape item) {#add-com.aspose.diagram.Shape-}
```
public int add(Shape item)
```


संग्रह में आकार जोड़ें।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| item | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
int - ID
### clear() {#clear--}
```
public void clear()
```




### contains(Object o) {#contains-java.lang.Object-}
```
public boolean contains(Object o)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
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
public T get(int index)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| इंडेक्स | int |  |

**Returns:**
T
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




**Returns:**
int
### getInnerList() {#getInnerList--}
```
public ArrayList<T> getInnerList()
```




**Returns:**
java.util.ArrayList<T>
### getShape(String name) {#getShape-java.lang.String-}
```
public Shape getShape(String name)
```


निर्दिष्ट नाम पर तत्व प्राप्त करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| name | java.lang.String |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### getShape(long ID) {#getShape-long-}
```
public Shape getShape(long ID)
```


निर्दिष्ट ID पर तत्व प्राप्त करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| ID | long |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### getShapeIncludingChild(int id) {#getShapeIncludingChild-int-}
```
public Shape getShapeIncludingChild(int id)
```


निर्दिष्ट आईडी पर उसका चाइल्ड आकार सहित तत्व प्राप्त करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| id | int |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### getShapeIncludingChild(String name) {#getShapeIncludingChild-java.lang.String-}
```
public Shape getShapeIncludingChild(String name)
```


निर्दिष्ट नाम पर उसका चाइल्ड आकार सहित तत्व प्राप्त करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| name | java.lang.String |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### group(Shape[] groupItems) {#group-com.aspose.diagram.Shape---}
```
public Shape group(Shape[] groupItems)
```


आकारों को समूहित करें। groupItems में मौजूद आकार को समूहित नहीं किया जाना चाहिए। आकार इस Shapes संग्रह में होना चाहिए।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| groupItems | [Shape\[\]](../../com.aspose.diagram/shape) | समूह आइटम। |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Return the group shape.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(Object o) {#indexOf-java.lang.Object-}
```
public int indexOf(Object o)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| इंडेक्स | int |  |

**Returns:**
boolean
### iterator() {#iterator--}
```
public Iterator<T> iterator()
```




**Returns:**
java.util.Iterator<T>
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(Shape item) {#remove-com.aspose.diagram.Shape-}
```
public void remove(Shape item)
```


संग्रह से आकार को हटाएँ।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| item | [Shape](../../com.aspose.diagram/shape) | आकार |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| इंडेक्स | int |  |

### removeDependsOn(Shape item) {#removeDependsOn-com.aspose.diagram.Shape-}
```
public void removeDependsOn(Shape item)
```


संग्रह से DEPENDSON आकार सहित सभी आकारों को हटाएँ।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| item | [Shape](../../com.aspose.diagram/shape) | आकार |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### unGroup(Shape groupShape) {#unGroup-com.aspose.diagram.Shape-}
```
public void unGroup(Shape groupShape)
```


आकार को अनसमूहित करें।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| groupShape | [Shape](../../com.aspose.diagram/shape) | समूह आकार। |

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

