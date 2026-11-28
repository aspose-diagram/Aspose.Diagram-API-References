---
title: "PageLayout"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحتوي على خلايا تتحكم في إعدادات تخطيط الصفحة للأشكال والموصلات مثل التباعد بين جميع الأشكال في الصفحة، التباعد بين جميع الموصلات في الصفحة، ونمط التوجيه لجميع الموصلات في الصفحة."
type: docs
weight: 281
url: /ar/java/com.aspose.diagram/pagelayout/
---

**Inheritance:**
java.lang.Object
```
public class PageLayout
```

يحتوي على خلايا تتحكم في إعدادات تخطيط الصفحة للأشكال والموصلات، مثل المسافة بين جميع الأشكال على الصفحة، والمسافة بين جميع الموصلات على الصفحة، ونمط التوجيه لجميع الموصلات على الصفحة.
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAvenueSizeX()](#getAvenueSizeX--) | يحدد مقدار المسافة العمودية بين الأشكال في صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال في صفحة الرسم. |
| [getAvenueSizeY()](#getAvenueSizeY--) | يحدد مقدار المسافة العمودية بين الأشكال في صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال في صفحة الرسم. |
| [getAvoidPageBreaks()](#getAvoidPageBreaks--) | يحدد كيفية وضع الأشكال على الصفحة عندما يتم ترتيب الأشكال عند اختيار المستخدم أمر ترتيب الأشكال (قائمة الشكل). |
| [getBlockSizeX()](#getBlockSizeX--) | يحدد حجم الكتلة العمودية، المنطقة التي يجب أن تتناسب فيها كل من أشكالك في صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال في صفحة الرسم. |
| [getBlockSizeY()](#getBlockSizeY--) | يحدد مقدار المسافة الأفقية بين الأشكال في صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال في صفحة الرسم. |
| [getClass()](#getClass--) |  |
| [getCtrlAsInput()](#getCtrlAsInput--) | يحدد أي شكل هو الأصل عند استخدام الأشكال عبر مقابض التحكم. |
| [getDel()](#getDel--) | علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. |
| [getDynamicsOff()](#getDynamicsOff--) | يحدد ما إذا كانت الأشكال القابلة للنقل تتحرك والموصلات تعيد توجيه نفسها حول الأشكال والموصلات الأخرى في صفحة الرسم. |
| [getEnableGrid()](#getEnableGrid--) | يحدد ما إذا كان Microsoft Visio يرتب الأشكال بناءً على شبكة صفحة داخلية عندما يختار المستخدم ترتيب الأشكال (قائمة الشكل). |
| [getLineAdjustFrom()](#getLineAdjustFrom--) | يحدد أي الموصلات الديناميكية يجب فصلها إذا كانت تتقاطع فوق بعضها البعض. |
| [getLineAdjustTo()](#getLineAdjustTo--) | يحدد أي الموصلات الديناميكية يجب محاذاتها فوق بعضها إذا كانت تتقاطع. |
| [getLineJumpCode()](#getLineJumpCode--) | يحدد نمط قفزة الخط لجميع الموصلات على صفحة الرسم التي لا تملك نمط قفزة خط محلي. |
| [getLineJumpFactorX()](#getLineJumpFactorX--) | يحدد حجم القفزات الخطية على القطاعات الأفقية للموصلات الديناميكية في الصفحة، كنسبة مئوية من قيمة عنصر LineToLineX (الذي يحدد الفاصل الأفقي بين جميع الموصلات في صفحة الرسم). |
| [getLineJumpFactorY()](#getLineJumpFactorY--) | يحدد حجم القفزات الخطية على القطاعات العمودية للموصلات الديناميكية في الصفحة، كنسبة مئوية من قيمة عنصر LineToLineY (الذي يحدد الفاصل العمودي بين جميع الموصلات في صفحة الرسم). |
| [getLineJumpStyle()](#getLineJumpStyle--) | يحدد اتجاه القفزات الخطية على القطاعات الأفقية للموصلات الديناميكية على صفحة الرسم التي لم تقم بتطبيق اتجاه قفزة محلي عليها. |
| [getLineRouteExt()](#getLineRouteExt--) | يحدد المظهر الافتراضي لجميع الموصلات على الصفحة. |
| [getLineToLineX()](#getLineToLineX--) | يحدد الحد الأدنى للمسافة الأفقية بين الموصلات الديناميكية على صفحة الرسم. |
| [getLineToLineY()](#getLineToLineY--) | يحدد الحد الأدنى للمسافة الرأسية بين الموصلات الديناميكية على صفحة الرسم. |
| [getLineToNodeX()](#getLineToNodeX--) | يحدد الحد الأدنى للمسافة الرأسية بين الموصلات الديناميكية والأشكال على صفحة الرسم. |
| [getLineToNodeY()](#getLineToNodeY--) | يحدد حجم الكتلة الأفقية، المنطقة التي يجب أن يتناسب فيها كل شكل من أشكالك على صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال على صفحة الرسم. |
| [getPageLineJumpDirX()](#getPageLineJumpDirX--) | يحدد اتجاه القفزات الخطية على الموصلات الديناميكية العمودية على صفحة الرسم التي لم تقم بتطبيق اتجاه قفزة محلي عليها. |
| [getPageLineJumpDirY()](#getPageLineJumpDirY--) | يحدد الحد الأدنى للمسافة الأفقية بين الموصلات الديناميكية والأشكال على صفحة الرسم. |
| [getPageShapeSplit()](#getPageShapeSplit--) | يشير إلى ما إذا كان يمكن تقسيم الأشكال على الصفحة تلقائيًا. |
| [getPlaceDepth()](#getPlaceDepth--) | يحدد ما إذا كانت الأشكال القابلة للموضع تتحرك بعيدًا عندما يقوم المستخدم بسحب شكل قابل للموضع بالقرب من شكل قابل للموضع آخر على صفحة الرسم. |
| [getPlaceFlip()](#getPlaceFlip--) | يحدد كيفية انعكاس أو تدوير الأشكال القابلة للموضع على الصفحة عندما يتم ترتيب الأشكال باستخدام أمر ترتيب الأشكال في Microsoft Visio. |
| [getPlaceStyle()](#getPlaceStyle--) | يحدد نمط التوجيه والاتجاه لجميع الموصلات الديناميكية على صفحة الرسم التي لا تملك نمط توجيه محلي. |
| [getPlowCode()](#getPlowCode--) | يحدد الموصلات الديناميكية التي تريد إضافة قفزات إليها. |
| [getResizePage()](#getResizePage--) | يحدد ما إذا كان يجب تكبير الصفحة لإحاطة الرسم بعد أن يختار المستخدم أمر ترتيب الأشكال (قائمة الأشكال). |
| [getRouteStyle()](#getRouteStyle--) | بالنسبة للرسم الذي يتم ترتيبه تلقائيًا، يحدد الطريقة التي يتم بها تحليل الرسم قبل إنشاء التخطيط ويحدد نوع التخطيط. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/pagelayout\#getDel--) |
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
### getAvenueSizeX() {#getAvenueSizeX--}
```
public DoubleValue getAvenueSizeX()
```


يحدد مقدار المسافة العمودية بين الأشكال في صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال في صفحة الرسم.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvenueSizeY() {#getAvenueSizeY--}
```
public DoubleValue getAvenueSizeY()
```


يحدد مقدار المسافة العمودية بين الأشكال في صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال في صفحة الرسم.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getAvoidPageBreaks() {#getAvoidPageBreaks--}
```
public BoolValue getAvoidPageBreaks()
```


يحدد كيفية وضع الأشكال على الصفحة عندما يتم ترتيب الأشكال عند اختيار المستخدم أمر ترتيب الأشكال (قائمة الشكل).

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getBlockSizeX() {#getBlockSizeX--}
```
public DoubleValue getBlockSizeX()
```


يحدد حجم الكتلة العمودية، المنطقة التي يجب أن تتناسب فيها كل من أشكالك في صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال في صفحة الرسم.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getBlockSizeY() {#getBlockSizeY--}
```
public DoubleValue getBlockSizeY()
```


يحدد مقدار المسافة الأفقية بين الأشكال في صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال في صفحة الرسم.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCtrlAsInput() {#getCtrlAsInput--}
```
public BoolValue getCtrlAsInput()
```


يحدد أي شكل هو الأصل عند استخدام الأشكال بواسطة مقابض التحكم. يضبط هذا العنصر سلوك جميع الأشكال على صفحة الرسم.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getDel() {#getDel--}
```
public int getDel()
```


علامة تشير إلى ما إذا كان العنصر قد تم حذفه محليًا. القيمة 1 تشير إلى أن العنصر تم حذفه محليًا.

**Returns:**
int
### getDynamicsOff() {#getDynamicsOff--}
```
public BoolValue getDynamicsOff()
```


يحدد ما إذا كانت الأشكال القابلة للنقل تتحرك والموصلات تعيد توجيه نفسها حول الأشكال والموصلات الأخرى في صفحة الرسم.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getEnableGrid() {#getEnableGrid--}
```
public BoolValue getEnableGrid()
```


يحدد ما إذا كان Microsoft Visio يرتب الأشكال بناءً على شبكة صفحة داخلية عندما يختار المستخدم ترتيب الأشكال (قائمة الشكل).

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLineAdjustFrom() {#getLineAdjustFrom--}
```
public LineAdjustFrom getLineAdjustFrom()
```


يحدد أي الموصلات الديناميكية يجب فصلها إذا كانت تتقاطع فوق بعضها البعض.

**Returns:**
[LineAdjustFrom](../../com.aspose.diagram/lineadjustfrom)
### getLineAdjustTo() {#getLineAdjustTo--}
```
public LineAdjustTo getLineAdjustTo()
```


يحدد أي الموصلات الديناميكية يجب محاذاتها فوق بعضها إذا كانت تتقاطع.

**Returns:**
[LineAdjustTo](../../com.aspose.diagram/lineadjustto)
### getLineJumpCode() {#getLineJumpCode--}
```
public LineJumpCode getLineJumpCode()
```


يحدد نمط قفزة الخط لجميع الموصلات على صفحة الرسم التي لا تملك نمط قفزة خط محلي.

**Returns:**
[LineJumpCode](../../com.aspose.diagram/linejumpcode)
### getLineJumpFactorX() {#getLineJumpFactorX--}
```
public DoubleValue getLineJumpFactorX()
```


يحدد حجم القفزات الخطية على القطاعات الأفقية للموصلات الديناميكية على الصفحة، كنسبة مئوية من قيمة عنصر LineToLineX (الذي يحدد المسافة الأفقية بين جميع الموصلات على صفحة الرسم). تتراوح قيمة هذا العنصر من 0 إلى 10.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpFactorY() {#getLineJumpFactorY--}
```
public DoubleValue getLineJumpFactorY()
```


يحدد حجم القفزات الخطية على القطاعات الرأسية للموصلات الديناميكية على الصفحة، كنسبة مئوية من قيمة عنصر LineToLineY (الذي يحدد المسافة الرأسية بين جميع الموصلات على صفحة الرسم). يمكن لهذا العنصر أن يحتوي على قيمة من 0 إلى 10.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineJumpStyle() {#getLineJumpStyle--}
```
public LineJumpStyle getLineJumpStyle()
```


يحدد اتجاه القفزات الخطية على القطاعات الأفقية للموصلات الديناميكية على صفحة الرسم التي لم تقم بتطبيق اتجاه قفزة محلي عليها.

**Returns:**
[LineJumpStyle](../../com.aspose.diagram/linejumpstyle)
### getLineRouteExt() {#getLineRouteExt--}
```
public LineRouteExt getLineRouteExt()
```


يحدد المظهر الافتراضي لجميع الموصلات على الصفحة.

**Returns:**
[LineRouteExt](../../com.aspose.diagram/linerouteext)
### getLineToLineX() {#getLineToLineX--}
```
public DoubleValue getLineToLineX()
```


يحدد الحد الأدنى للمسافة الأفقية بين الموصلات الديناميكية على صفحة الرسم.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToLineY() {#getLineToLineY--}
```
public DoubleValue getLineToLineY()
```


يحدد الحد الأدنى للمسافة الرأسية بين الموصلات الديناميكية على صفحة الرسم.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeX() {#getLineToNodeX--}
```
public DoubleValue getLineToNodeX()
```


يحدد الحد الأدنى للمسافة الرأسية بين الموصلات الديناميكية والأشكال على صفحة الرسم.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getLineToNodeY() {#getLineToNodeY--}
```
public DoubleValue getLineToNodeY()
```


يحدد حجم الكتلة الأفقية، المنطقة التي يجب أن يتناسب فيها كل شكل من أشكالك على صفحة الرسم عندما تستخدم Microsoft Visio لترتيب الأشكال على صفحة الرسم.

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getPageLineJumpDirX() {#getPageLineJumpDirX--}
```
public PageLineJumpDirX getPageLineJumpDirX()
```


يحدد اتجاه القفزات الخطية على الموصلات الديناميكية العمودية على صفحة الرسم التي لم تقم بتطبيق اتجاه قفزة محلي عليها.

**Returns:**
[PageLineJumpDirX](../../com.aspose.diagram/pagelinejumpdirx)
### getPageLineJumpDirY() {#getPageLineJumpDirY--}
```
public PageLineJumpDirY getPageLineJumpDirY()
```


يحدد الحد الأدنى للمسافة الأفقية بين الموصلات الديناميكية والأشكال على صفحة الرسم.

**Returns:**
[PageLineJumpDirY](../../com.aspose.diagram/pagelinejumpdiry)
### getPageShapeSplit() {#getPageShapeSplit--}
```
public BoolValue getPageShapeSplit()
```


يشير إلى ما إذا كان يمكن تقسيم الأشكال على الصفحة تلقائيًا.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getPlaceDepth() {#getPlaceDepth--}
```
public PlaceDepth getPlaceDepth()
```


يحدد ما إذا كانت الأشكال القابلة للموضع تتحرك بعيدًا عندما يقوم المستخدم بسحب شكل قابل للموضع بالقرب من شكل قابل للموضع آخر على صفحة الرسم.

**Returns:**
[PlaceDepth](../../com.aspose.diagram/placedepth)
### getPlaceFlip() {#getPlaceFlip--}
```
public PlaceFlip getPlaceFlip()
```


يحدد كيفية انعكاس أو تدوير الأشكال القابلة للموضع على الصفحة عندما يتم ترتيب الأشكال باستخدام أمر Lay Out Shapes في Microsoft Visio. القيم الست عشرية التالية مسموح بها.

**Returns:**
[PlaceFlip](../../com.aspose.diagram/placeflip)
### getPlaceStyle() {#getPlaceStyle--}
```
public PlaceStyle getPlaceStyle()
```


يحدد نمط التوجيه والاتجاه لجميع الموصلات الديناميكية على صفحة الرسم التي لا تملك نمط توجيه محلي.

**Returns:**
[PlaceStyle](../../com.aspose.diagram/placestyle)
### getPlowCode() {#getPlowCode--}
```
public BoolValue getPlowCode()
```


يحدد الموصلات الديناميكية التي تريد إضافة قفزات إليها.

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getResizePage() {#getResizePage--}
```
public BoolValue getResizePage()
```


يحدد ما إذا كان يجب تكبير الصفحة لإحاطة الرسم بعد أن يختار المستخدم أمر ترتيب الأشكال (قائمة الأشكال).

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getRouteStyle() {#getRouteStyle--}
```
public RouteStyle getRouteStyle()
```


بالنسبة للرسم الذي يتم ترتيبه تلقائيًا، يحدد الطريقة التي يتم بها تحليل الرسم قبل إنشاء التخطيط ويحدد نوع التخطيط.

**Returns:**
[RouteStyle](../../com.aspose.diagram/routestyle)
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


لوصف هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/pagelayout\#getDel--)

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

