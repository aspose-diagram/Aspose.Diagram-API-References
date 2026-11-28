---
title: "Char"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحتوي على سمات التنسيق لنص الأشكال مثل لون الخط، نمط النص، الحالة، الموضع بالنسبة إلى الخط الأساسي، وحجم النقطة."
type: docs
weight: 47
url: /ar/java/com.aspose.diagram/char/
---

**Inheritance:**
java.lang.Object
```
public class Char
```

يحتوي على سمات التنسيق لنص الشكل، مثل الخط، اللون، نمط النص، الحالة، الموضع بالنسبة إلى الخط الأساسي، وحجم النقطة.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Char()](#Char--) | المُنشئ. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [deepClone()](#deepClone--) | ينشئ نسخة عميقة من هذا المثيل. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAsianFont()](#getAsianFont--) | يحدد رقم المعرف للخط المستخدم لتنسيق النص الذي يحتوي على أحرف آسيوية. |
| [getAsianFontName()](#getAsianFontName--) | يحدد اسم الخط الآسيوي للخط المستخدم لتنسيق النص. يُستخدم في Visio 2013. |
| [getCase()](#getCase--) | يحدد حالة نص الشكل. |
| [getClass()](#getClass--) |  |
| [getColor()](#getColor--) | عند وجوده داخل عنصر Char، عنصر Color. |
| [getColorTrans()](#getColorTrans--) | يحدد درجة الشفافية للون نص الطبقة أو الشكل، من 0 (معتم تمامًا) إلى 1 (شفاف تمامًا). |
| [getComplexScriptFont()](#getComplexScriptFont--) | يحتوي على رقم الخط المستخدم لتنسيق النص المكوّن من أحرف نصية معقدة. |
| [getComplexScriptFontName()](#getComplexScriptFontName--) | حدد اسم الخط ComplexScript للخط المستخدم لتنسيق النص. يُستخدم في Visio 2013 |
| [getComplexScriptSize()](#getComplexScriptSize--) | حجم الخط المستخدم لتنسيق النص المكوّن من أحرف نص معقد. |
| [getDblUnderline()](#getDblUnderline--) | يحدد ما إذا كان نطاق النص يحتوي على خط سفلي مزدوج. |
| [getDel()](#getDel--) | علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. |
| [getDoubleStrikethrough()](#getDoubleStrikethrough--) | يحدد ما إذا كان النص مُنسقًا كخط مزدوج فوقه. |
| [getFont()](#getFont--) | يحدد رقم المعرف للخط المستخدم لتنسيق النص. |
| [getFontName()](#getFontName--) | حدد اسم الخط للخط المستخدم لتنسيق النص. يُستخدم في Visio 2013 |
| [getFontScale()](#getFontScale--) | يحدد عرض الخط. |
| [getHighlight()](#getHighlight--) | حدد التمييز. |
| [getIX()](#getIX--) | فهرس العنصر داخل العنصر الأصل بدءًا من الصفر. |
| [getLangID()](#getLangID--) | يشير إلى معرف اللغة (LCID) للغة التي تم إدخال صيغة الخلية أو النص أو الخاصية المخصصة أو التعليق بها. |
| [getLetterspace()](#getLetterspace--) | يحدد مقدار المسافة بين حرفين أو أكثر. |
| [getLocale()](#getLocale--) | حدد إعدادات اللغة لتشغيل النص لأغراض التدقيق الإملائي. |
| [getLocalizeFont()](#getLocalizeFont--) | يحدد ما إذا كان نص الشكل يجب أن يُعرب (يُترجم إلى لغة أخرى). |
| [getOverline()](#getOverline--) | يحدد ما إذا كان النص يحتوي على خط فوقه. |
| [getPerpendicular()](#getPerpendicular--) | حدد ما إذا كان حقل النص يظهر عموديًا على النص الآخر في كتلة النص. |
| [getPos()](#getPos--) | يحدد موضع نص الشكل بالنسبة إلى الخط الأساسي. |
| [getRTLText()](#getRTLText--) | يحدد ما إذا كان اتجاه النص لتشغيل الأحرف الحالي من اليسار إلى اليمين أو من اليمين إلى اليسار. |
| [getSize()](#getSize--) | يحدد حجم النص في كتلة نص الشكل. |
| [getStrikethru()](#getStrikethru--) | يحدد ما إذا كان النص مُنسقًا كخط فوقه. |
| [getStyle()](#getStyle--) | يحدد تنسيق الأحرف المطبق على نطاق من النص في كتلة النص الخاصة بالشكل. |
| [getUseVertical()](#getUseVertical--) | يحدد ما إذا كان تشغيل الأحرف عموديًا أو أفقيًا. |
| [hashCode()](#hashCode--) |  |
| [isBold()](#isBold--) | يشير إلى ما إذا كان الخط عريضًا. |
| [isDoubleStrikethrough()](#isDoubleStrikethrough--) | يشير إلى ما إذا كان الخط doubleStrikethrough. |
| [isDoubleUnderline()](#isDoubleUnderline--) | يشير إلى ما إذا كان الخط مزدوج التحتي. |
| [isItalic()](#isItalic--) | يشير إلى ما إذا كان الخط مائلًا. |
| [isStrikethrough()](#isStrikethrough--) | يشير إلى ما إذا كان الخط مشطوبًا. |
| [isSubscript()](#isSubscript--) | يشير إلى ما إذا كان الخط نصًا سفليًا. |
| [isSuperscript()](#isSuperscript--) | يشير إلى ما إذا كان الخط نصًا علويًا. |
| [isUnderline()](#isUnderline--) | يشير إلى ما إذا كان الخط تحتيًا. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAsianFont(IntValue value)](#setAsianFont-com.aspose.diagram.IntValue-) | لوصف هذه الخاصية، يرجى الاطلاع على [getAsianFont()](../../com.aspose.diagram/char\#getAsianFont--) |
| [setAsianFontName(StrValue value)](#setAsianFontName-com.aspose.diagram.StrValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getAsianFontName()](../../com.aspose.diagram/char\#getAsianFontName--) |
| [setCase(Case value)](#setCase-com.aspose.diagram.Case-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getCase()](../../com.aspose.diagram/char\#getCase--) |
| [setColor(ColorValue value)](#setColor-com.aspose.diagram.ColorValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getColor()](../../com.aspose.diagram/char\#getColor--) |
| [setColorTrans(DoubleValue value)](#setColorTrans-com.aspose.diagram.DoubleValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getColorTrans()](../../com.aspose.diagram/char\#getColorTrans--) |
| [setComplexScriptFont(IntValue value)](#setComplexScriptFont-com.aspose.diagram.IntValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getComplexScriptFont()](../../com.aspose.diagram/char\#getComplexScriptFont--) |
| [setComplexScriptFontName(StrValue value)](#setComplexScriptFontName-com.aspose.diagram.StrValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getComplexScriptFontName()](../../com.aspose.diagram/char\#getComplexScriptFontName--) |
| [setComplexScriptSize(DoubleValue value)](#setComplexScriptSize-com.aspose.diagram.DoubleValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getComplexScriptSize()](../../com.aspose.diagram/char\#getComplexScriptSize--) |
| [setDblUnderline(BoolValue value)](#setDblUnderline-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getDblUnderline()](../../com.aspose.diagram/char\#getDblUnderline--) |
| [setDel(int value)](#setDel-int-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getDel()](../../com.aspose.diagram/char\#getDel--) |
| [setDoubleStrikethrough(BoolValue value)](#setDoubleStrikethrough-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getDoubleStrikethrough()](../../com.aspose.diagram/char\#getDoubleStrikethrough--) |
| [setFont(IntValue value)](#setFont-com.aspose.diagram.IntValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getFont()](../../com.aspose.diagram/char\#getFont--) |
| [setFontName(StrValue value)](#setFontName-com.aspose.diagram.StrValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getFontName()](../../com.aspose.diagram/char\#getFontName--) |
| [setFontScale(DoubleValue value)](#setFontScale-com.aspose.diagram.DoubleValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getFontScale()](../../com.aspose.diagram/char\#getFontScale--) |
| [setHighlight(BoolValue value)](#setHighlight-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getHighlight()](../../com.aspose.diagram/char\#getHighlight--) |
| [setIX(int value)](#setIX-int-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getIX()](../../com.aspose.diagram/char\#getIX--) |
| [setLangID(IntValue value)](#setLangID-com.aspose.diagram.IntValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getLangID()](../../com.aspose.diagram/char\#getLangID--) |
| [setLetterspace(DoubleValue value)](#setLetterspace-com.aspose.diagram.DoubleValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getLetterspace()](../../com.aspose.diagram/char\#getLetterspace--) |
| [setLocale(StrValue value)](#setLocale-com.aspose.diagram.StrValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getLocale()](../../com.aspose.diagram/char\#getLocale--) |
| [setLocalizeFont(LocalizeFont value)](#setLocalizeFont-com.aspose.diagram.LocalizeFont-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getLocalizeFont()](../../com.aspose.diagram/char\#getLocalizeFont--) |
| [setOverline(BoolValue value)](#setOverline-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getOverline()](../../com.aspose.diagram/char\#getOverline--) |
| [setPerpendicular(StrValue value)](#setPerpendicular-com.aspose.diagram.StrValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getPerpendicular()](../../com.aspose.diagram/char\#getPerpendicular--) |
| [setPos(Pos value)](#setPos-com.aspose.diagram.Pos-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getPos()](../../com.aspose.diagram/char\#getPos--) |
| [setRTLText(BoolValue value)](#setRTLText-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getRTLText()](../../com.aspose.diagram/char\#getRTLText--) |
| [setSize(DoubleValue value)](#setSize-com.aspose.diagram.DoubleValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getSize()](../../com.aspose.diagram/char\#getSize--) |
| [setStrikethru(BoolValue value)](#setStrikethru-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى مراجعة [getStrikethru()](../../com.aspose.diagram/char\#getStrikethru--) |
| [setStyle(Style value)](#setStyle-com.aspose.diagram.Style-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getStyle()](../../com.aspose.diagram/char\#getStyle--) |
| [setUseVertical(BoolValue value)](#setUseVertical-com.aspose.diagram.BoolValue-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getUseVertical()](../../com.aspose.diagram/char\#getUseVertical--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Char() {#Char--}
```
public Char()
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
### getAsianFont() {#getAsianFont--}
```
public IntValue getAsianFont()
```


يحدد رقم المعرف للخط المستخدم لتنسيق النص الذي يحتوي على أحرف آسيوية.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getAsianFontName() {#getAsianFontName--}
```
public StrValue getAsianFontName()
```


يحدد اسم الخط الآسيوي للخط المستخدم لتنسيق النص. يُستخدم في Visio 2013.

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getCase() {#getCase--}
```
public Case getCase()
```


يحدد حالة نص الشكل.

**Returns:**
[Case](../../com.aspose.diagram/case)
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


عند وجوده داخل عنصر Char، عنصر Color.

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getColorTrans() {#getColorTrans--}
```
public DoubleValue getColorTrans()
```


يحدد درجة الشفافية للون نص الطبقة أو الشكل، من 0 (معتم تمامًا) إلى 1 (شفاف تمامًا).

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getComplexScriptFont() {#getComplexScriptFont--}
```
public IntValue getComplexScriptFont()
```


يحتوي على رقم الخط المستخدم لتنسيق النص المكوّن من أحرف نصية معقدة. النصوص المعقدة هي لغات تتطلب ربط الأحرف أو تشكيلها، مثل اللغات من اليمين إلى اليسار (العربية، الفارسية، العبرية، والأردية) والعديد من لغات جنوب آسيا.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getComplexScriptFontName() {#getComplexScriptFontName--}
```
public StrValue getComplexScriptFontName()
```


حدد اسم الخط ComplexScript للخط المستخدم لتنسيق النص. يُستخدم في Visio 2013

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getComplexScriptSize() {#getComplexScriptSize--}
```
public DoubleValue getComplexScriptSize()
```


حجم الخط المستخدم لتنسيق النص المكوّن من أحرف نصية معقدة. النصوص المعقدة هي لغات تتطلب ربط الأحرف أو تشكيلها، مثل اللغات من اليمين إلى اليسار (العربية، الفارسية، العبرية، والأردية) والعديد من لغات جنوب آسيا.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDblUnderline() {#getDblUnderline--}
```
public BoolValue getDblUnderline()
```


يحدد ما إذا كان نطاق النص يحتوي على خط سفلي مزدوج.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getDel() {#getDel--}
```
public int getDel()
```


علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. القيمة 1 تشير إلى أن العنصر تم حذفه محليًا.

**Returns:**
int
### getDoubleStrikethrough() {#getDoubleStrikethrough--}
```
public BoolValue getDoubleStrikethrough()
```


يحدد ما إذا كان النص مُنسقًا كخط مزدوج فوقه.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getFont() {#getFont--}
```
public IntValue getFont()
```


يحدد رقم المعرف للخط المستخدم لتنسيق النص.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getFontName() {#getFontName--}
```
public StrValue getFontName()
```


حدد اسم الخط للخط المستخدم لتنسيق النص. يُستخدم في Visio 2013

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getFontScale() {#getFontScale--}
```
public DoubleValue getFontScale()
```


يحدد عرض الخط.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getHighlight() {#getHighlight--}
```
public BoolValue getHighlight()
```


حدد التمييز.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getIX() {#getIX--}
```
public int getIX()
```


فهرس العنصر داخل العنصر الأصل بدءًا من الصفر.

**Returns:**
int
### getLangID() {#getLangID--}
```
public IntValue getLangID()
```


يشير إلى معرف اللغة (LCID) للغة التي تم إدخال صيغة الخلية أو النص أو الخاصية المخصصة أو التعليق بها. للحصول على قائمة باللغات المدعومة من تطبيقات Microsoft Office ومعرفات اللغات المقابلة لها، راجع عنصر DocLangID.

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getLetterspace() {#getLetterspace--}
```
public DoubleValue getLetterspace()
```


يحدد مقدار المسافة بين حرفين أو أكثر. يمكن إضافة أو حذف المسافة بزيادات قدرها 1/20 من النقطة.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLocale() {#getLocale--}
```
public StrValue getLocale()
```


حدد إعدادات اللغة لتشغيل النص لأغراض التدقيق الإملائي.

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getLocalizeFont() {#getLocalizeFont--}
```
public LocalizeFont getLocalizeFont()
```


يحدد ما إذا كان نص الشكل يجب أن يُعرب (يُترجم إلى لغة أخرى).

**Returns:**
[LocalizeFont](../../com.aspose.diagram/localizefont)
### getOverline() {#getOverline--}
```
public BoolValue getOverline()
```


يحدد ما إذا كان النص يحتوي على خط فوقه.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPerpendicular() {#getPerpendicular--}
```
public StrValue getPerpendicular()
```


حدد ما إذا كان حقل النص يظهر عموديًا على النص الآخر في كتلة النص.

**Returns:**
[StrValue](../../com.aspose.diagram/strvalue)
### getPos() {#getPos--}
```
public Pos getPos()
```


يحدد موضع نص الشكل بالنسبة إلى الخط الأساسي.

**Returns:**
[Pos](../../com.aspose.diagram/pos)
### getRTLText() {#getRTLText--}
```
public BoolValue getRTLText()
```


يحدد ما إذا كان اتجاه النص لتشغيل الأحرف الحالي من اليسار إلى اليمين أو من اليمين إلى اليسار.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getSize() {#getSize--}
```
public DoubleValue getSize()
```


يحدد حجم النص في كتلة نص الشكل.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getStrikethru() {#getStrikethru--}
```
public BoolValue getStrikethru()
```


يحدد ما إذا كان النص مُنسقًا كخط فوقه.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getStyle() {#getStyle--}
```
public Style getStyle()
```


يحدد تنسيق الأحرف المطبق على نطاق من النص في كتلة النص الخاصة بالشكل.

**Returns:**
[Style](../../com.aspose.diagram/style)
### getUseVertical() {#getUseVertical--}
```
public BoolValue getUseVertical()
```


يحدد ما إذا كان تشغيل الأحرف عموديًا أو أفقيًا.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isBold() {#isBold--}
```
public boolean isBold()
```


يشير إلى ما إذا كان الخط عريضًا.

**Returns:**
boolean
### isDoubleStrikethrough() {#isDoubleStrikethrough--}
```
public boolean isDoubleStrikethrough()
```


يشير إلى ما إذا كان الخط doubleStrikethrough.

**Returns:**
boolean
### isDoubleUnderline() {#isDoubleUnderline--}
```
public boolean isDoubleUnderline()
```


يشير إلى ما إذا كان الخط مزدوج التحتي.

**Returns:**
boolean
### isItalic() {#isItalic--}
```
public boolean isItalic()
```


يشير إلى ما إذا كان الخط مائلًا.

**Returns:**
boolean
### isStrikethrough() {#isStrikethrough--}
```
public boolean isStrikethrough()
```


يشير إلى ما إذا كان الخط مشطوبًا.

**Returns:**
boolean
### isSubscript() {#isSubscript--}
```
public boolean isSubscript()
```


يشير إلى ما إذا كان الخط نصًا سفليًا.

**Returns:**
boolean
### isSuperscript() {#isSuperscript--}
```
public boolean isSuperscript()
```


يشير إلى ما إذا كان الخط نصًا علويًا.

**Returns:**
boolean
### isUnderline() {#isUnderline--}
```
public boolean isUnderline()
```


يشير إلى ما إذا كان الخط تحتيًا.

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




### setAsianFont(IntValue value) {#setAsianFont-com.aspose.diagram.IntValue-}
```
public void setAsianFont(IntValue value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getAsianFont()](../../com.aspose.diagram/char\#getAsianFont--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setAsianFontName(StrValue value) {#setAsianFontName-com.aspose.diagram.StrValue-}
```
public void setAsianFontName(StrValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getAsianFontName()](../../com.aspose.diagram/char\#getAsianFontName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setCase(Case value) {#setCase-com.aspose.diagram.Case-}
```
public void setCase(Case value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getCase()](../../com.aspose.diagram/char\#getCase--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Case](../../com.aspose.diagram/case) |  |

### setColor(ColorValue value) {#setColor-com.aspose.diagram.ColorValue-}
```
public void setColor(ColorValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getColor()](../../com.aspose.diagram/char\#getColor--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setColorTrans(DoubleValue value) {#setColorTrans-com.aspose.diagram.DoubleValue-}
```
public void setColorTrans(DoubleValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getColorTrans()](../../com.aspose.diagram/char\#getColorTrans--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setComplexScriptFont(IntValue value) {#setComplexScriptFont-com.aspose.diagram.IntValue-}
```
public void setComplexScriptFont(IntValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getComplexScriptFont()](../../com.aspose.diagram/char\#getComplexScriptFont--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setComplexScriptFontName(StrValue value) {#setComplexScriptFontName-com.aspose.diagram.StrValue-}
```
public void setComplexScriptFontName(StrValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getComplexScriptFontName()](../../com.aspose.diagram/char\#getComplexScriptFontName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setComplexScriptSize(DoubleValue value) {#setComplexScriptSize-com.aspose.diagram.DoubleValue-}
```
public void setComplexScriptSize(DoubleValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getComplexScriptSize()](../../com.aspose.diagram/char\#getComplexScriptSize--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDblUnderline(BoolValue value) {#setDblUnderline-com.aspose.diagram.BoolValue-}
```
public void setDblUnderline(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getDblUnderline()](../../com.aspose.diagram/char\#getDblUnderline--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getDel()](../../com.aspose.diagram/char\#getDel--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setDoubleStrikethrough(BoolValue value) {#setDoubleStrikethrough-com.aspose.diagram.BoolValue-}
```
public void setDoubleStrikethrough(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getDoubleStrikethrough()](../../com.aspose.diagram/char\#getDoubleStrikethrough--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setFont(IntValue value) {#setFont-com.aspose.diagram.IntValue-}
```
public void setFont(IntValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getFont()](../../com.aspose.diagram/char\#getFont--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setFontName(StrValue value) {#setFontName-com.aspose.diagram.StrValue-}
```
public void setFontName(StrValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getFontName()](../../com.aspose.diagram/char\#getFontName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setFontScale(DoubleValue value) {#setFontScale-com.aspose.diagram.DoubleValue-}
```
public void setFontScale(DoubleValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getFontScale()](../../com.aspose.diagram/char\#getFontScale--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setHighlight(BoolValue value) {#setHighlight-com.aspose.diagram.BoolValue-}
```
public void setHighlight(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getHighlight()](../../com.aspose.diagram/char\#getHighlight--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getIX()](../../com.aspose.diagram/char\#getIX--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setLangID(IntValue value) {#setLangID-com.aspose.diagram.IntValue-}
```
public void setLangID(IntValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getLangID()](../../com.aspose.diagram/char\#getLangID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [IntValue](../../com.aspose.diagram/intvalue) |  |

### setLetterspace(DoubleValue value) {#setLetterspace-com.aspose.diagram.DoubleValue-}
```
public void setLetterspace(DoubleValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getLetterspace()](../../com.aspose.diagram/char\#getLetterspace--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setLocale(StrValue value) {#setLocale-com.aspose.diagram.StrValue-}
```
public void setLocale(StrValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getLocale()](../../com.aspose.diagram/char\#getLocale--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setLocalizeFont(LocalizeFont value) {#setLocalizeFont-com.aspose.diagram.LocalizeFont-}
```
public void setLocalizeFont(LocalizeFont value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getLocalizeFont()](../../com.aspose.diagram/char\#getLocalizeFont--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [LocalizeFont](../../com.aspose.diagram/localizefont) |  |

### setOverline(BoolValue value) {#setOverline-com.aspose.diagram.BoolValue-}
```
public void setOverline(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getOverline()](../../com.aspose.diagram/char\#getOverline--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setPerpendicular(StrValue value) {#setPerpendicular-com.aspose.diagram.StrValue-}
```
public void setPerpendicular(StrValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getPerpendicular()](../../com.aspose.diagram/char\#getPerpendicular--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [StrValue](../../com.aspose.diagram/strvalue) |  |

### setPos(Pos value) {#setPos-com.aspose.diagram.Pos-}
```
public void setPos(Pos value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getPos()](../../com.aspose.diagram/char\#getPos--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Pos](../../com.aspose.diagram/pos) |  |

### setRTLText(BoolValue value) {#setRTLText-com.aspose.diagram.BoolValue-}
```
public void setRTLText(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getRTLText()](../../com.aspose.diagram/char\#getRTLText--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setSize(DoubleValue value) {#setSize-com.aspose.diagram.DoubleValue-}
```
public void setSize(DoubleValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getSize()](../../com.aspose.diagram/char\#getSize--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setStrikethru(BoolValue value) {#setStrikethru-com.aspose.diagram.BoolValue-}
```
public void setStrikethru(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى مراجعة [getStrikethru()](../../com.aspose.diagram/char\#getStrikethru--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [BoolValue](../../com.aspose.diagram/boolvalue) |  |

### setStyle(Style value) {#setStyle-com.aspose.diagram.Style-}
```
public void setStyle(Style value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getStyle()](../../com.aspose.diagram/char\#getStyle--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Style](../../com.aspose.diagram/style) |  |

### setUseVertical(BoolValue value) {#setUseVertical-com.aspose.diagram.BoolValue-}
```
public void setUseVertical(BoolValue value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getUseVertical()](../../com.aspose.diagram/char\#getUseVertical--)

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

