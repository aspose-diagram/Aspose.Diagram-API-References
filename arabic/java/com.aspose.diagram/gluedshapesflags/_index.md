---
title: "GluedShapesFlags"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحدد الثوابت التي تحدد أي الأشكال يجب إرجاعها بناءً على البُعد والاتجاه لنقاط الاتصال الملصوقة بشكل معين إلى الشكل المحدد الممرّر إلى طريقة Shape.GluedShapes."
type: docs
weight: 186
url: /ar/java/com.aspose.diagram/gluedshapesflags/
---

**Inheritance:**
java.lang.Object
```
public final class GluedShapesFlags
```

يحدد الثوابت التي تحدد أي الأشكال يجب إرجاعها، بناءً على الأبعاد واتجاه نقاط الاتصال الملصوقة بشكل معين؛ تُمرَّر إلى طريقة Shape.GluedShapes.
## حقول

| حقل | الوصف |
| --- | --- |
| [GLUED_SHAPES_ALL_1_D](#GLUED-SHAPES-ALL-1-D) | إرجاع معرّفات جميع الأشكال ذات البُعد 1-D الملصوقة بهذا الشكل. |
| [GLUED_SHAPES_ALL_2_D](#GLUED-SHAPES-ALL-2-D) | إرجاع جميع الأشكال ذات البُعد 2-D الملصوقة بهذا الشكل وجميع الأشكال ذات البُعد 2-D التي يلصق بها هذا الشكل. |
| [GLUED_SHAPES_INCOMING_1_D](#GLUED-SHAPES-INCOMING-1-D) | إرجاع معرّفات الأشكال ذات البُعد 1-D التي نقاط نهايتها ملصوقة بهذا الشكل. |
| [GLUED_SHAPES_INCOMING_2_D](#GLUED-SHAPES-INCOMING-2-D) | إذا كان الكائن المصدر شكلاً ذات البُعد 1-D، إرجاع معرّفات الشكل ذات البُعد 2-D الذي نقطة البداية ملصوقة به. |
| [GLUED_SHAPES_OUTGOING_1_D](#GLUED-SHAPES-OUTGOING-1-D) | إرجاع معرّفات الأشكال ذات البُعد 1-D التي نقاط بدايتها ملصوقة بهذا الشكل. |
| [GLUED_SHAPES_OUTGOING_2_D](#GLUED-SHAPES-OUTGOING-2-D) | إذا كان الكائن المصدر شكلاً ذات البُعد 1-D، إرجاع معرّفات الشكل ذات البُعد 2-D الذي نقطة النهاية ملصوقة به. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GLUED_SHAPES_ALL_1_D {#GLUED-SHAPES-ALL-1-D}
```
public static final int GLUED_SHAPES_ALL_1_D
```


إرجاع معرّفات جميع الأشكال ذات البُعد 1-D الملصوقة بهذا الشكل.

### GLUED_SHAPES_ALL_2_D {#GLUED-SHAPES-ALL-2-D}
```
public static final int GLUED_SHAPES_ALL_2_D
```


إرجاع جميع الأشكال ذات البُعد 2-D الملصوقة بهذا الشكل وجميع الأشكال ذات البُعد 2-D التي يلصق بها هذا الشكل.

### GLUED_SHAPES_INCOMING_1_D {#GLUED-SHAPES-INCOMING-1-D}
```
public static final int GLUED_SHAPES_INCOMING_1_D
```


إرجاع معرّفات الأشكال ذات البُعد 1-D التي نقاط نهايتها ملصوقة بهذا الشكل.

### GLUED_SHAPES_INCOMING_2_D {#GLUED-SHAPES-INCOMING-2-D}
```
public static final int GLUED_SHAPES_INCOMING_2_D
```


إذا كان الكائن المصدر شكلاً ذات البُعد 1-D، إرجاع معرّفات الشكل ذات البُعد 2-D الذي نقطة البداية ملصوقة به. إذا كان الكائن المصدر شكلاً ذات البُعد 2-D، إرجاع معرّفات الأشكال ذات البُعد 2-D الملصوقة بهذا الشكل.

### GLUED_SHAPES_OUTGOING_1_D {#GLUED-SHAPES-OUTGOING-1-D}
```
public static final int GLUED_SHAPES_OUTGOING_1_D
```


إرجاع معرّفات الأشكال ذات البُعد 1-D التي نقاط بدايتها ملصوقة بهذا الشكل.

### GLUED_SHAPES_OUTGOING_2_D {#GLUED-SHAPES-OUTGOING-2-D}
```
public static final int GLUED_SHAPES_OUTGOING_2_D
```


إذا كان الكائن المصدر شكلاً ذات البُعد 1-D، إرجاع معرّفات الشكل ذات البُعد 2-D الذي نقطة النهاية ملصوقة به. إذا كان الكائن المصدر شكلاً ذات البُعد 2-D، إرجاع معرّفات الأشكال ذات البُعد 2-D التي يلصق بها هذا الشكل.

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

