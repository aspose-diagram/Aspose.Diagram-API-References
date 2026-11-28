---
title: "DocumentPropertyCollection"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "الفئة الأساسية للمجموعات."
type: docs
weight: 135
url: /ar/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

الفئة الأساسية للمجموعات.
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [clear()](#clear--) | يزيل جميع الخصائص من المجموعة. |
| [contains(String name)](#contains-java.lang.String-) | يرجع true إذا كانت خاصية بالاسم المحدد موجودة في المجموعة. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | يرجع كائن [DocumentProperty](../../com.aspose.diagram/documentproperty) حسب الفهرس. |
| [get(String name)](#get-java.lang.String-) | يرجع كائن [DocumentProperty](../../com.aspose.diagram/documentproperty) حسب اسم الخاصية. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | يحصل على عدد العناصر في المجموعة. |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | يحصل على فهرس خاصية حسب الاسم. |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | يزيل خاصية في الفهرس المحدد. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


يزيل جميع الخصائص من المجموعة.

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


يرجع true إذا كانت خاصية بالاسم المحدد موجودة في المجموعة.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| name | java.lang.String | اسم الخاصية غير حساس لحالة الأحرف. |

**Returns:**
boolean - True إذا كانت الخاصية موجودة في المجموعة؛ false خلاف ذلك.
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
public DocumentProperty get(int index)
```


يرجع كائن [DocumentProperty](../../com.aspose.diagram/documentproperty) حسب الفهرس.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| index | int | فهرس يبدأ من الصفر لـ [DocumentProperty](../../com.aspose.diagram/documentproperty) المراد استرجاعه. |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


يرجع كائن [DocumentProperty](../../com.aspose.diagram/documentproperty) حسب اسم الخاصية.

يرجع null إذا لم يتم العثور على خاصية بالاسم المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| name | java.lang.String | اسم الخاصية غير حساس لحالة الأحرف المراد استرجاعه. |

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


يحصل على عدد العناصر في المجموعة.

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


يحصل على فهرس خاصية حسب الاسم.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| name | java.lang.String | اسم الخاصية غير حساس لحالة الأحرف. |

**Returns:**
int - الفهرس يبدأ من الصفر. قيمة سلبية إذا لم يتم العثور.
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


يزيل خاصية في الفهرس المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| الفهرس | int | الفهرس يبدأ من الصفر. |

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

