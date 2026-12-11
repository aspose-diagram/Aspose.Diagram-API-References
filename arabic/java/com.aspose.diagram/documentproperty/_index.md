---
title: "DocumentProperty"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يمثل خاصية مستند مخصصة أو مدمجة."
type: docs
weight: 134
url: /ar/java/com.aspose.diagram/documentproperty/
---

**Inheritance:**
java.lang.Object
```
public class DocumentProperty
```

يمثل خاصية مستند مخصصة أو مدمجة.
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getName()](#getName--) | يرجع اسم الخاصية. |
| [getSource()](#getSource--) | مصدر المحتوى المرتبط. |
| [getValue()](#getValue--) | قيمة الخاصية. |
| [hashCode()](#hashCode--) |  |
| [isGeneratedName()](#isGeneratedName--) | يرجع true إذا لم تكن لهذه الخاصية اسم في تخزين OLE2 وتم إنشاء اسم فريد فقط لواجهة برمجة التطبيقات العامة. |
| [isLinkedToContent()](#isLinkedToContent--) | يشير إلى ما إذا كانت هذه الخاصية مرتبطة بالمحتوى |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setValue(Object value)](#setValue-java.lang.Object-) | لوصف هذه الخاصية، يرجى الاطلاع على [getValue()](../../com.aspose.diagram/documentproperty\#getValue--) |
| [toBool()](#toBool--) | يعيد قيمة الخاصية كقيمة منطقية. |
| [toDateTime()](#toDateTime--) | يعيد قيمة الخاصية كـ DateTime في المنطقة الزمنية المحلية. |
| [toDouble()](#toDouble--) | يعيد قيمة الخاصية كقيمة مزدوجة. |
| [toInt()](#toInt--) | يعيد قيمة الخاصية كعدد صحيح. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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


يرجع اسم الخاصية.

**Returns:**
java.lang.String
### getSource() {#getSource--}
```
public String getSource()
```


مصدر المحتوى المرتبط.

**Returns:**
java.lang.String
### getValue() {#getValue--}
```
public Object getValue()
```


قيمة الخاصية.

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


يرجع true إذا لم تكن لهذه الخاصية اسم في تخزين OLE2 وتم إنشاء اسم فريد فقط لواجهة برمجة التطبيقات العامة.

**Returns:**
boolean
### isLinkedToContent() {#isLinkedToContent--}
```
public boolean isLinkedToContent()
```


يشير إلى ما إذا كانت هذه الخاصية مرتبطة بالمحتوى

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


لوصف هذه الخاصية، يرجى الاطلاع على [getValue()](../../com.aspose.diagram/documentproperty\#getValue--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.Object |  |

### toBool() {#toBool--}
```
public boolean toBool()
```


يعيد قيمة الخاصية كقيمة منطقية.

يرمي استثناءً إذا لم يكن نوع الخاصية PropertyType.Boolean.

**Returns:**
boolean
### toDateTime() {#toDateTime--}
```
public DateTime toDateTime()
```


يعيد قيمة الخاصية كـ DateTime في المنطقة الزمنية المحلية.

يرمي استثناءً إذا لم يكن نوع الخاصية PropertyType.Date.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### toDouble() {#toDouble--}
```
public double toDouble()
```


يعيد قيمة الخاصية كقيمة مزدوجة. يرمي استثناءً إذا لم يكن نوع الخاصية PropertyType.Float.

**Returns:**
double
### toInt() {#toInt--}
```
public int toInt()
```


يعيد قيمة الخاصية كعدد صحيح. يرمي استثناءً إذا لم يكن نوع الخاصية PropertyType.Number.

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

