---
title: "TextBlock"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحتوي على عناصر تحدد هوامش المحاذاة ومواقع التبويب الافتراضية للنص في كتلة نص الشكل."
type: docs
weight: 423
url: /ar/java/com.aspose.diagram/textblock/
---

**Inheritance:**
java.lang.Object
```
public class TextBlock
```

يحتوي على عناصر تحدد المحاذاة والهوامش ومواقع إيقاف التبويب الافتراضية للنص في كتلة نص الشكل.
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [deepClone()](#deepClone--) | ينشئ نسخة عميقة من هذا المثيل. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBottomMargin()](#getBottomMargin--) | يحدد المسافة بين الحد السفلي لكتلة النص وآخر سطر نص تحتويه. |
| [getClass()](#getClass--) |  |
| [getDefaultTabStop()](#getDefaultTabStop--) | يحدد الفاصل الزمني للتبويبات الافتراضية في كتلة النص. |
| [getDel()](#getDel--) | علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. |
| [getLeftMargin()](#getLeftMargin--) | يحدد المسافة بين الحد الأيسر لكتلة النص والنص الذي تحتويه. |
| [getRightMargin()](#getRightMargin--) | يحدد المسافة بين الحد الأيمن لكتلة النص والنص الذي تحتويه. |
| [getTextBkgnd()](#getTextBkgnd--) | يحدد لون خلفية النص لشكل. |
| [getTextBkgndTrans()](#getTextBkgndTrans--) | يحدد مستوى الشفافية للون خلفية كتلة نص الشكل، من 0 (معتم تمامًا) إلى 1 (شفاف تمامًا). |
| [getTextDirection()](#getTextDirection--) | يحدد اتجاه الأحرف في كتلة النص. |
| [getTopMargin()](#getTopMargin--) | يحدد المسافة بين الحد العلوي لكتلة النص والسطر الأول من النص الذي تحتويه. |
| [getVerticalAlign()](#getVerticalAlign--) | يحدد محاذاة النص العمودية داخل كتلة النص. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBottomMargin(DoubleValue value)](#setBottomMargin-com.aspose.diagram.DoubleValue-) | لوصف هذه الخاصية، يرجى الاطلاع على [getBottomMargin()](../../com.aspose.diagram/textblock\#getBottomMargin--) |
| [setDefaultTabStop(DoubleValue value)](#setDefaultTabStop-com.aspose.diagram.DoubleValue-) | لوصف هذه الخاصية، يرجى الاطلاع على [getDefaultTabStop()](../../com.aspose.diagram/textblock\#getDefaultTabStop--) |
| [setDel(int value)](#setDel-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/textblock\#getDel--) |
| [setLeftMargin(DoubleValue value)](#setLeftMargin-com.aspose.diagram.DoubleValue-) | لوصف هذه الخاصية، يرجى الاطلاع على [getLeftMargin()](../../com.aspose.diagram/textblock\#getLeftMargin--) |
| [setRightMargin(DoubleValue value)](#setRightMargin-com.aspose.diagram.DoubleValue-) | لوصف هذه الخاصية، يرجى الاطلاع على [getRightMargin()](../../com.aspose.diagram/textblock\#getRightMargin--) |
| [setTextBkgnd(ColorValue value)](#setTextBkgnd-com.aspose.diagram.ColorValue-) | لوصف هذه الخاصية، يرجى الاطلاع على [getTextBkgnd()](../../com.aspose.diagram/textblock\#getTextBkgnd--) |
| [setTextBkgndTrans(DoubleValue value)](#setTextBkgndTrans-com.aspose.diagram.DoubleValue-) | لوصف هذه الخاصية، يرجى الاطلاع على [getTextBkgndTrans()](../../com.aspose.diagram/textblock\#getTextBkgndTrans--) |
| [setTextDirection(TextDirection value)](#setTextDirection-com.aspose.diagram.TextDirection-) | لوصف هذه الخاصية، يرجى الاطلاع على [getTextDirection()](../../com.aspose.diagram/textblock\#getTextDirection--) |
| [setTopMargin(DoubleValue value)](#setTopMargin-com.aspose.diagram.DoubleValue-) | لوصف هذه الخاصية، يرجى الاطلاع على [getTopMargin()](../../com.aspose.diagram/textblock\#getTopMargin--) |
| [setVerticalAlign(VerticalAlign value)](#setVerticalAlign-com.aspose.diagram.VerticalAlign-) | لوصف هذه الخاصية، يرجى الاطلاع على [getVerticalAlign()](../../com.aspose.diagram/textblock\#getVerticalAlign--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getBottomMargin() {#getBottomMargin--}
```
public DoubleValue getBottomMargin()
```


يحدد المسافة بين الحد السفلي لكتلة النص والسطر الأخير من النص الذي تحتويه. القيمة الافتراضية هي 4 نقطة. هذه القيمة مستقلة عن مقياس الرسم. إذا تم تحجيم الرسم، يبقى الهامش السفلي كما هو.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultTabStop() {#getDefaultTabStop--}
```
public DoubleValue getDefaultTabStop()
```


يحدد الفاصل الزمني للتبويبات الافتراضية في كتلة النص.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDel() {#getDel--}
```
public int getDel()
```


علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. القيمة 1 تشير إلى أن العنصر تم حذفه محليًا.

**Returns:**
int
### getLeftMargin() {#getLeftMargin--}
```
public DoubleValue getLeftMargin()
```


يحدد المسافة بين الحد الأيسر لكتلة النص والنص الذي تحتويه. هذه القيمة مستقلة عن مقياس الرسم. إذا تم تحجيم الرسم، يبقى الهامش الأيسر كما هو.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getRightMargin() {#getRightMargin--}
```
public DoubleValue getRightMargin()
```


يحدد المسافة بين الحد الأيمن لكتلة النص والنص الذي تحتويه. هذه القيمة مستقلة عن مقياس الرسم. إذا تم تحجيم الرسم، يبقى الهامش الأيمن كما هو.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getTextBkgnd() {#getTextBkgnd--}
```
public ColorValue getTextBkgnd()
```


يحدد لون خلفية النص لشكل.

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getTextBkgndTrans() {#getTextBkgndTrans--}
```
public DoubleValue getTextBkgndTrans()
```


يحدد مستوى الشفافية للون خلفية كتلة نص الشكل، من 0 (معتم تمامًا) إلى 1 (شفاف تمامًا).

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getTextDirection() {#getTextDirection--}
```
public TextDirection getTextDirection()
```


يحدد اتجاه الأحرف في كتلة النص.

**Returns:**
[TextDirection](../../com.aspose.diagram/textdirection)
### getTopMargin() {#getTopMargin--}
```
public DoubleValue getTopMargin()
```


يحدد المسافة بين الحد العلوي لكتلة النص والسطر الأول من النص الذي تحتويه.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getVerticalAlign() {#getVerticalAlign--}
```
public VerticalAlign getVerticalAlign()
```


يحدد محاذاة النص العمودية داخل كتلة النص.

**Returns:**
[VerticalAlign](../../com.aspose.diagram/verticalalign)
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




### setBottomMargin(DoubleValue value) {#setBottomMargin-com.aspose.diagram.DoubleValue-}
```
public void setBottomMargin(DoubleValue value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getBottomMargin()](../../com.aspose.diagram/textblock\#getBottomMargin--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDefaultTabStop(DoubleValue value) {#setDefaultTabStop-com.aspose.diagram.DoubleValue-}
```
public void setDefaultTabStop(DoubleValue value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getDefaultTabStop()](../../com.aspose.diagram/textblock\#getDefaultTabStop--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/textblock\#getDel--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setLeftMargin(DoubleValue value) {#setLeftMargin-com.aspose.diagram.DoubleValue-}
```
public void setLeftMargin(DoubleValue value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getLeftMargin()](../../com.aspose.diagram/textblock\#getLeftMargin--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setRightMargin(DoubleValue value) {#setRightMargin-com.aspose.diagram.DoubleValue-}
```
public void setRightMargin(DoubleValue value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getRightMargin()](../../com.aspose.diagram/textblock\#getRightMargin--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setTextBkgnd(ColorValue value) {#setTextBkgnd-com.aspose.diagram.ColorValue-}
```
public void setTextBkgnd(ColorValue value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getTextBkgnd()](../../com.aspose.diagram/textblock\#getTextBkgnd--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setTextBkgndTrans(DoubleValue value) {#setTextBkgndTrans-com.aspose.diagram.DoubleValue-}
```
public void setTextBkgndTrans(DoubleValue value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getTextBkgndTrans()](../../com.aspose.diagram/textblock\#getTextBkgndTrans--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setTextDirection(TextDirection value) {#setTextDirection-com.aspose.diagram.TextDirection-}
```
public void setTextDirection(TextDirection value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getTextDirection()](../../com.aspose.diagram/textblock\#getTextDirection--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [TextDirection](../../com.aspose.diagram/textdirection) |  |

### setTopMargin(DoubleValue value) {#setTopMargin-com.aspose.diagram.DoubleValue-}
```
public void setTopMargin(DoubleValue value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getTopMargin()](../../com.aspose.diagram/textblock\#getTopMargin--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setVerticalAlign(VerticalAlign value) {#setVerticalAlign-com.aspose.diagram.VerticalAlign-}
```
public void setVerticalAlign(VerticalAlign value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getVerticalAlign()](../../com.aspose.diagram/textblock\#getVerticalAlign--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [VerticalAlign](../../com.aspose.diagram/verticalalign) |  |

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

