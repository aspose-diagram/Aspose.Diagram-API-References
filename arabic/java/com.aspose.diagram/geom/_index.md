---
title: "Geom"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحتوي على عناصر تحدد إحداثيات رؤوس الخطوط والأقواس التي تشكل الشكل."
type: docs
weight: 179
url: /ar/java/com.aspose.diagram/geom/
---

**Inheritance:**
java.lang.Object
```
public class Geom
```

يحتوي على عناصر تحدد إحداثيات رؤوس الخطوط والأقواس التي تشكل الشكل. إذا كان الشكل يحتوي على أكثر من مسار واحد، فهناك عنصر Geom لكل مسار.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Geom()](#Geom--) | المُنشئ. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [deepClone()](#deepClone--) | ينشئ نسخة عميقة من هذا المثيل. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCoordinateCol()](#getCoordinateCol--) | مجموعة من الإحداثيات. |
| [getDel()](#getDel--) | علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. |
| [getIX()](#getIX--) | فهرس العنصر داخل العنصر الأصل بدءًا من الصفر. |
| [getNextCoordinateIX()](#getNextCoordinateIX--) | إرجاع قيمة IX لعضو مجموعة إحداثيات الشكل التالي. |
| [getNoFill()](#getNoFill--) | يحدد ما إذا كان يمكن تعبئة المسار. |
| [getNoLine()](#getNoLine--) | يحدد ما إذا كان يتم رسم خط حول حدود المسار. |
| [getNoQuickDrag()](#getNoQuickDrag--) | يحدد ما إذا كان يمكن تحديد الشكل أو سحبه عندما ينقر المستخدم على المنطقة المملوءة المحددة في قسم الهندسة. |
| [getNoShow()](#getNoShow--) | يحدد ما إذا كان يتم عرض المسار على صفحة الرسم. |
| [getNoSnap()](#getNoSnap--) | يحدد ما إذا كانت الأشكال الأخرى تنغلق إلى مسار. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/geom\#getDel--) |
| [setIX(int value)](#setIX-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIX()](../../com.aspose.diagram/geom\#getIX--) |
| [setNoFill(BoolValue value)](#setNoFill-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoFill()](../../com.aspose.diagram/geom\#getNoFill--) |
| [setNoLine(BoolValue value)](#setNoLine-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoLine()](../../com.aspose.diagram/geom\#getNoLine--) |
| [setNoQuickDrag(BoolValue value)](#setNoQuickDrag-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoQuickDrag()](../../com.aspose.diagram/geom\#getNoQuickDrag--) |
| [setNoShow(BoolValue value)](#setNoShow-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoShow()](../../com.aspose.diagram/geom\#getNoShow--) |
| [setNoSnap(BoolValue value)](#setNoSnap-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoSnap()](../../com.aspose.diagram/geom\#getNoSnap--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Geom() {#Geom--}
```
public Geom()
```


المُنشئ.

### deepClone() {#deepClone--}
```
public Object deepClone()
```


ينشئ نسخة عميقة من هذا المثيل.

**Returns:**
java.lang.Object -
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
### getCoordinateCol() {#getCoordinateCol--}
```
public CoordinateCollection getCoordinateCol()
```


مجموعة من الإحداثيات. تُظهر تسلسل الإحداثيات.

**Returns:**
[CoordinateCollection](../../com.aspose.diagram/coordinatecollection)
### getDel() {#getDel--}
```
public int getDel()
```


علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. القيمة 1 تشير إلى أن العنصر تم حذفه محليًا.

**Returns:**
int
### getIX() {#getIX--}
```
public int getIX()
```


فهرس العنصر داخل العنصر الأصل بدءًا من الصفر.

**Returns:**
int
### getNextCoordinateIX() {#getNextCoordinateIX--}
```
public int getNextCoordinateIX()
```


إرجاع قيمة IX لعضو مجموعة إحداثيات الشكل التالي.

**Returns:**
int
### getNoFill() {#getNoFill--}
```
public BoolValue getNoFill()
```


يحدد ما إذا كان يمكن تعبئة المسار.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoLine() {#getNoLine--}
```
public BoolValue getNoLine()
```


يحدد ما إذا كان يتم رسم خط حول حدود المسار.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoQuickDrag() {#getNoQuickDrag--}
```
public BoolValue getNoQuickDrag()
```


يحدد ما إذا كان يمكن تحديد الشكل أو سحبه عندما ينقر المستخدم على المنطقة المملوءة المحددة في قسم الهندسة.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoShow() {#getNoShow--}
```
public BoolValue getNoShow()
```


يحدد ما إذا كان يتم عرض المسار على صفحة الرسم.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoSnap() {#getNoSnap--}
```
public BoolValue getNoSnap()
```


يحدد ما إذا كانت الأشكال الأخرى تنغلق إلى مسار.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/geom\#getDel--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIX()](../../com.aspose.diagram/geom\#getIX--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setNoFill(BoolValue value) {#setNoFill-com.aspose.diagram.BoolValue-}
```
public void setNoFill(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoFill()](../../com.aspose.diagram/geom\#getNoFill--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setNoLine(BoolValue value) {#setNoLine-com.aspose.diagram.BoolValue-}
```
public void setNoLine(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoLine()](../../com.aspose.diagram/geom\#getNoLine--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setNoQuickDrag(BoolValue value) {#setNoQuickDrag-com.aspose.diagram.BoolValue-}
```
public void setNoQuickDrag(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoQuickDrag()](../../com.aspose.diagram/geom\#getNoQuickDrag--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setNoShow(BoolValue value) {#setNoShow-com.aspose.diagram.BoolValue-}
```
public void setNoShow(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoShow()](../../com.aspose.diagram/geom\#getNoShow--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setNoSnap(BoolValue value) {#setNoSnap-com.aspose.diagram.BoolValue-}
```
public void setNoSnap(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNoSnap()](../../com.aspose.diagram/geom\#getNoSnap--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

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

