---
title: "InterpolationMode"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "تحدد تعداد InterpolationMode الخوارزمية المستخدمة عند تحجيم الصور أو تدويرها."
type: docs
weight: 216
url: /ar/java/com.aspose.diagram/interpolationmode/
---

**Inheritance:**
java.lang.Object
```
public final class InterpolationMode
```

تحدد تعداد InterpolationMode الخوارزمية المستخدمة عند تحجيم الصور أو تدويرها.
## حقول

| حقل | الوصف |
| --- | --- |
| [BICUBIC](#BICUBIC) | يحدد الاستيفاء الثنائي المكعب. |
| [BILINEAR](#BILINEAR) | يحدد الاستيفاء الثنائي الخطي. |
| [DEFAULT](#DEFAULT) | يحدد الوضع الافتراضي. |
| [HIGH](#HIGH) | يحدد الاستيفاء عالي الجودة. |
| [HIGH_QUALITY_BICUBIC](#HIGH-QUALITY-BICUBIC) | يحدد الاستيفاء عالي الجودة، المكعب الثنائي. |
| [HIGH_QUALITY_BILINEAR](#HIGH-QUALITY-BILINEAR) | يحدد الاستيفاء عالي الجودة، الثنائي الخطي. |
| [INVALID](#INVALID) | ما يعادل العنصر Invalid في تعداد QualityMode. |
| [LOW](#LOW) | يحدد الاستيفاء منخفض الجودة. |
| [NEAREST_NEIGHBOR](#NEAREST-NEIGHBOR) | يحدد الاستيفاء بأقرب جار. |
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
### BICUBIC {#BICUBIC}
```
public static final int BICUBIC
```


يحدد الاستيفاء المكعب الثنائي. لا يتم إجراء أي تصفية مسبقة. هذا الوضع غير مناسب لتقليص صورة إلى أقل من 25٪ من حجمها الأصلي.

### BILINEAR {#BILINEAR}
```
public static final int BILINEAR
```


يحدد الاستيفاء الثنائي الخطي. لا يتم إجراء أي تصفية مسبقة. هذا الوضع غير مناسب لتقليص صورة إلى أقل من 50٪ من حجمها الأصلي.

### DEFAULT {#DEFAULT}
```
public static final int DEFAULT
```


يحدد الوضع الافتراضي.

### HIGH {#HIGH}
```
public static final int HIGH
```


يحدد الاستيفاء عالي الجودة.

### HIGH_QUALITY_BICUBIC {#HIGH-QUALITY-BICUBIC}
```
public static final int HIGH_QUALITY_BICUBIC
```


يحدد الاستيفاء عالي الجودة، المكعب الثنائي. يتم إجراء تصفية مسبقة لضمان تقليص عالي الجودة. هذا الوضع ينتج أعلى جودة للصور المحوَّلة.

### HIGH_QUALITY_BILINEAR {#HIGH-QUALITY-BILINEAR}
```
public static final int HIGH_QUALITY_BILINEAR
```


يحدد الاستيفاء الثنائي الخطي عالي الجودة. يتم تنفيذ الترشيح المسبق لضمان تصغير عالي الجودة.

### INVALID {#INVALID}
```
public static final int INVALID
```


ما يعادل العنصر Invalid في تعداد QualityMode.

### LOW {#LOW}
```
public static final int LOW
```


يحدد الاستيفاء منخفض الجودة.

### NEAREST_NEIGHBOR {#NEAREST-NEIGHBOR}
```
public static final int NEAREST_NEIGHBOR
```


يحدد الاستيفاء بأقرب جار.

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

