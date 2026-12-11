---
title: "ShapeCollection"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "مجموعة الأشكال."
type: docs
weight: 379
url: /ar/java/com.aspose.diagram/shapecollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class ShapeCollection extends Collection<Shape>
```

مجموعة الأشكال.
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(Shape item)](#add-com.aspose.diagram.Shape-) | أضف الشكل إلى المجموعة. |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getInnerList()](#getInnerList--) |  |
| [getShape(String name)](#getShape-java.lang.String-) | يحصل على العنصر عند الاسم المحدد. |
| [getShape(long ID)](#getShape-long-) | يحصل على العنصر عند المعرف المحدد. |
| [getShapeIncludingChild(int id)](#getShapeIncludingChild-int-) | يحصل على العنصر بما في ذلك الشكل الفرعي له عند المعرف المحدد. |
| [getShapeIncludingChild(String name)](#getShapeIncludingChild-java.lang.String-) | يحصل على العنصر بما في ذلك الشكل الفرعي له عند الاسم المحدد. |
| [group(Shape[] groupItems)](#group-com.aspose.diagram.Shape---) | قم بتجميع الأشكال. |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(Shape item)](#remove-com.aspose.diagram.Shape-) | إزالة الشكل من المجموعة. |
| [removeAt(int index)](#removeAt-int-) |  |
| [removeDependsOn(Shape item)](#removeDependsOn-com.aspose.diagram.Shape-) | إزالة الأشكال بما في ذلك الأشكال التي تعتمد على DEPENDSON من المجموعة. |
| [toString()](#toString--) |  |
| [unGroup(Shape groupShape)](#unGroup-com.aspose.diagram.Shape-) | إلغاء تجميع الشكل. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### add(T o) {#add-T-}
```
public int add(T o)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(Shape item) {#add-com.aspose.diagram.Shape-}
```
public int add(Shape item)
```


أضف الشكل إلى المجموعة.

**Parameters:**
| معامل | النوع | الوصف |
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
| معامل | النوع | الوصف |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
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
### get(int index) {#get-int-}
```
public T get(int index)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| الفهرس | int |  |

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


يحصل على العنصر عند الاسم المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| name | java.lang.String |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### getShape(long ID) {#getShape-long-}
```
public Shape getShape(long ID)
```


يحصل على العنصر عند المعرف المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| ID | long |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### getShapeIncludingChild(int id) {#getShapeIncludingChild-int-}
```
public Shape getShapeIncludingChild(int id)
```


يحصل على العنصر بما في ذلك الشكل الفرعي له عند المعرف المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| id | int |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### getShapeIncludingChild(String name) {#getShapeIncludingChild-java.lang.String-}
```
public Shape getShapeIncludingChild(String name)
```


يحصل على العنصر بما في ذلك الشكل الفرعي له عند الاسم المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| name | java.lang.String |  |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - 
### group(Shape[] groupItems) {#group-com.aspose.diagram.Shape---}
```
public Shape group(Shape[] groupItems)
```


قم بتجميع الأشكال. يجب ألا يتم تجميع الشكل الموجود في groupItems. يجب أن يكون الشكل في مجموعة Shapes هذه.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| groupItems | [Shape\[\]](../../com.aspose.diagram/shape) | عناصر المجموعة. |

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
| معامل | النوع | الوصف |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| الفهرس | int |  |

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


إزالة الشكل من المجموعة.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| item | [Shape](../../com.aspose.diagram/shape) | شكل |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| الفهرس | int |  |

### removeDependsOn(Shape item) {#removeDependsOn-com.aspose.diagram.Shape-}
```
public void removeDependsOn(Shape item)
```


إزالة الأشكال بما في ذلك الأشكال التي تعتمد على DEPENDSON من المجموعة.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| item | [Shape](../../com.aspose.diagram/shape) | شكل |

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


إلغاء تجميع الشكل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| groupShape | [Shape](../../com.aspose.diagram/shape) | شكل المجموعة. |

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

