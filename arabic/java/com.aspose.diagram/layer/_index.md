---
title: "طبقة"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحتوي على عناصر تعرف طبقة واحدة وخصائصها لصفحة."
type: docs
weight: 222
url: /ar/java/com.aspose.diagram/layer/
---

**Inheritance:**
java.lang.Object
```
public class Layer
```

يحتوي على عناصر تعرف طبقة واحدة وخصائصها لصفحة.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Layer()](#Layer--) | المُنشئ. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActive()](#getActive--) | يحدد ما إذا كانت الطبقة نشطة. |
| [getClass()](#getClass--) |  |
| [getColor()](#getColor--) | فهرس اللون في جدول الألوان المستخدم لعرض الطبقة أو قيمة RGB تحدد لونًا مخصصًا غير موجود في جدول الألوان (على سبيل المثال، \#ff9900). |
| [getColorTrans()](#getColorTrans--) | يحدد درجة الشفافية للون نص الطبقة أو الشكل، من 0 (معتم تمامًا) إلى 1 (شفاف تمامًا). |
| [getDel()](#getDel--) | علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. |
| [getGlue()](#getGlue--) | يحدد ما إذا كان يمكن لصق الأشكال التي تنتمي إلى الطبقة. |
| [getIX()](#getIX--) | فهرس العنصر داخل العنصر الأصل بدءًا من الصفر. |
| [getLock()](#getLock--) | يحدد ما إذا كانت الأشكال التابعة للطبقة مقفلة من الاختيار أو التعديل. |
| [getName()](#getName--) | عنصر الاسم يحدد اسم الطبقة. |
| [getNameUniv()](#getNameUniv--) | يحدد الاسم العام للطبقة. |
| [getPrint()](#getPrint--) | يحدد ما إذا كانت الأشكال التابعة للطبقة تُطبع عند طباعة الرسم. |
| [getSnap()](#getSnap--) | يحدد ما إذا كان بإمكان الأشكال الأخرى الانجذاب إلى الأشكال المخصصة للطبقة. |
| [getStatus()](#getStatus--) | يحدد ما إذا كانت الطبقة طبقة صالحة للمستند. |
| [getVisible()](#getVisible--) | يحدد ما إذا كانت الأشكال التابعة للطبقة مرئية على صفحة الرسم. |
| [hashCode()](#hashCode--) |  |
| [isColorChecked()](#isColorChecked--) | علامة تشير إلى ما إذا تم فحص العنصر محليًا. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setColorChecked(int value)](#setColorChecked-int-) | للتفصيل حول هذه الخاصية، يرجى الاطلاع على [isColorChecked()](../../com.aspose.diagram/layer\#isColorChecked--) |
| [setDel(int value)](#setDel-int-) | للتفصيل حول هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/layer\#getDel--) |
| [setIX(int value)](#setIX-int-) | للتفصيل حول هذه الخاصية، يرجى الاطلاع على [getIX()](../../com.aspose.diagram/layer\#getIX--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Layer() {#Layer--}
```
public Layer()
```


المُنشئ.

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
### getActive() {#getActive--}
```
public BoolValue getActive()
```


يحدد ما إذا كانت الطبقة نشطة. تُعيَّن الأشكال التي لم تُخصص مسبقًا للطبقات إلى الطبقة (الطبقات) النشطة عند إسقاطها على صفحة الرسم.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColor() {#getColor--}
```
public ColorValue getColor()
```


فهرس اللون في جدول الألوان المستخدم لعرض الطبقة أو قيمة RGB تحدد لونًا مخصصًا غير موجود في جدول الألوان (على سبيل المثال، \#ff9900).

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getColorTrans() {#getColorTrans--}
```
public DoubleValue getColorTrans()
```


يحدد درجة الشفافية للون نص الطبقة أو الشكل، من 0 (معتم تمامًا) إلى 1 (شفاف تمامًا).

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDel() {#getDel--}
```
public int getDel()
```


علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. القيمة 1 تشير إلى أن العنصر تم حذفه محليًا.

**Returns:**
int
### getGlue() {#getGlue--}
```
public BoolValue getGlue()
```


يحدد ما إذا كان يمكن لصق الأشكال التي تنتمي إلى الطبقة.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getIX() {#getIX--}
```
public int getIX()
```


فهرس العنصر داخل العنصر الأصل بدءًا من الصفر.

**Returns:**
int
### getLock() {#getLock--}
```
public BoolValue getLock()
```


يحدد ما إذا كانت الأشكال التابعة للطبقة مقفلة من الاختيار أو التعديل.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getName() {#getName--}
```
public Str2Value getName()
```


عنصر الاسم يحدد اسم الطبقة.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getNameUniv() {#getNameUniv--}
```
public Str2Value getNameUniv()
```


يحدد الاسم العام للطبقة.

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getPrint() {#getPrint--}
```
public BoolValue getPrint()
```


يحدد ما إذا كانت الأشكال التابعة للطبقة تُطبع عند طباعة الرسم.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getSnap() {#getSnap--}
```
public BoolValue getSnap()
```


يحدد ما إذا كان بإمكان الأشكال الأخرى الانجذاب إلى الأشكال المخصصة للطبقة. يمكن للأشكال المخصصة للطبقة الانجذاب إلى أشكال أخرى، لكن لا يمكن للأشكال الأخرى الانجذاب إليها.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getStatus() {#getStatus--}
```
public BoolValue getStatus()
```


يحدد ما إذا كانت الطبقة طبقة صالحة للمستند.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getVisible() {#getVisible--}
```
public BoolValue getVisible()
```


يحدد ما إذا كانت الأشكال التابعة للطبقة مرئية على صفحة الرسم.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isColorChecked() {#isColorChecked--}
```
public int isColorChecked()
```


علامة تشير إلى ما إذا تم فحص العنصر محليًا. القيمة 1 تعني أن العنصر تم فحصه محليًا.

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




### setColorChecked(int value) {#setColorChecked-int-}
```
public void setColorChecked(int value)
```


للتفصيل حول هذه الخاصية، يرجى الاطلاع على [isColorChecked()](../../com.aspose.diagram/layer\#isColorChecked--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


للتفصيل حول هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/layer\#getDel--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


للتفصيل حول هذه الخاصية، يرجى الاطلاع على [getIX()](../../com.aspose.diagram/layer\#getIX--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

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

