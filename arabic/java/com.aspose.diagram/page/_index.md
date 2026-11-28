---
title: "صفحة"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحتوي على عناصر تحدد صفحة في المستند."
type: docs
weight: 278
url: /ar/java/com.aspose.diagram/page/
---

**Inheritance:**
java.lang.Object
```
public class Page
```

يحتوي على عناصر تحدد صفحة في المستند.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Page()](#Page--) | المُنشئ. |
| [Page(int ID)](#Page-int-) | المُنشئ. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [addActiveXControl(int type, double pinX, double pinY, double width, double height)](#addActiveXControl-int-double-double-double-double-) | ينشئ عنصر تحكم Activex. |
| [addComment(Shape shape, String comment)](#addComment-com.aspose.diagram.Shape-java.lang.String-) | يضيف تعليقًا إلى شكل. |
| [addComment(double pinX, double pinY, String comment)](#addComment-double-double-java.lang.String-) | يضيف تعليقًا مع PinX و PinY المحددين. |
| [addComment(long shapeID, String comment)](#addComment-long-java.lang.String-) | يضيف تعليقًا إلى شكل باستخدام معرف الشكل. |
| [addShape(Shape newShape, String masterName)](#addShape-com.aspose.diagram.Shape-java.lang.String-) | يضيف شكلًا تم إنشاؤه بواسطة القالب إلى صفحة محددة. |
| [addShape(double pinX, double pinY, double width, double height, InputStream stream)](#addShape-double-double-double-double-java.io.InputStream-) |  |
| [addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream)](#addShape-double-double-double-double-java.io.InputStream-java.io.InputStream-) |  |
| [addShape(double pinX, double pinY, double width, double height, String masterName)](#addShape-double-double-double-double-java.lang.String-) | يضيف شكلًا تم إنشاؤه بواسطة القالب على الصفحة مع PinX و PinY والعرض والارتفاع المحددين. |
| [addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate)](#addShape-double-double-double-double-java.lang.String-boolean-) | يضيف شكلًا تم إنشاؤه بواسطة القالب على الصفحة مع PinX و PinY المحددين. |
| [addShape(double pinX, double pinY, String masterName)](#addShape-double-double-java.lang.String-) | يضيف شكلًا تم إنشاؤه بواسطة القالب على الصفحة مع PinX و PinY المحددين. |
| [addShape(double pinX, double pinY, String masterName, boolean isCalculate)](#addShape-double-double-java.lang.String-boolean-) | يضيف شكلًا تم إنشاؤه بواسطة القالب على الصفحة مع PinX و PinY المحددين. |
| [addText(double pinX, double pinY, double width, double height, String text)](#addText-double-double-double-double-java.lang.String-) | يضيف نصًا مع PinX و PinY المحددين. |
| [addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size)](#addText-double-double-double-double-java.lang.String-java.lang.String-java.lang.String-double-) | يضيف نصًا مع PinX و PinY المحددين. |
| [applyStyle(int textStyle, int lineStyle, int fillStyle)](#applyStyle-int-int-int-) | يطبق النمط للصفحة الكاملة. |
| [autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options)](#autoSpaceShapes-com.aspose.diagram.ShapeCollection-com.aspose.diagram.AutoSpaceOptions-) | تباعد تلقائي للأشكال |
| [bringForward(long shapeId)](#bringForward-long-) | يحرك شكلًا، معرفًا بالمعرف ID، إلى الأمام بموقع واحد في ترتيب Z. |
| [bringToFront(long shapeId)](#bringToFront-long-) | يحرك شكلًا، معرفًا بالمعرف ID، إلى مقدمة ترتيب Z. |
| [centerDrawing()](#centerDrawing--) | يتمركز أشكال الصفحة بالنسبة إلى امتداد الصفحة. |
| [connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector)](#connectShapesViaConnector-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | ربط الأشكال عبر الموصل. |
| [connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId)](#connectShapesViaConnector-long-int-long-int-long-) | ربط الأشكال عبر الموصل. |
| [connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId)](#connectShapesViaConnector-long-java.lang.String-long-java.lang.String-long-) | ربط الأشكال عبر الموصل. |
| [connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector)](#connectShapesViaConnectorIndex-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | ربط الأشكال عبر فهرس الموصل. |
| [connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId)](#connectShapesViaConnectorIndex-long-int-long-int-long-) | ربط الأشكال عبر فهرس الموصل. |
| [copy(Page source)](#copy-com.aspose.diagram.Page-) |  |
| [dispose()](#dispose--) | ينفّذ مهامًا محددة من قبل التطبيق تتعلق بتحرير أو إطلاق أو إعادة ضبط الموارد غير المُدارة. |
| [drawEllipse(double pinX, double pinY, double width, double height)](#drawEllipse-double-double-double-double-) | عملية رسم Ellipse. |
| [drawLine(double beginX, double beginY, double endX, double endY)](#drawLine-double-double-double-double-) | عملية رسم خط واحد. |
| [drawLine(double pinX, double pinY, double width, double height, double[] xyArray)](#drawLine-double-double-double-double-double---) | عملية رسم خط. |
| [drawOwal(double x1, double y1, double x2, double y2)](#drawOwal-double-double-double-double-) | عملية رسم owal. |
| [drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray)](#drawPolyline-double-double-double-double-double---) | عملية رسم Polyline. |
| [drawPolyline(double[] xyArray)](#drawPolyline-double---) | عملية رسم Polyline. |
| [drawRectangle(double x1, double y1, double x2, double y2)](#drawRectangle-double-double-double-double-) | عملية رسم مستطيل. |
| [drawRectangle(float pinX, float pinY, double width, double height)](#drawRectangle-float-float-double-double-) | عملية رسم مستطيل. |
| [dropContainer(Shape targetShape)](#dropContainer-com.aspose.diagram.Shape-) | عملية إنشاء Container. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAssociatedPage()](#getAssociatedPage--) | معرّف صفحة الرسم الأصلية التي تم وضع علامات عليها في طبقات علامات منفصلة من قبل مراجعوا الرسم. |
| [getBackPage()](#getBackPage--) | صفحة الخلفية للصفحة. |
| [getBackground()](#getBackground--) | علامة تشير إلى ما إذا كانت الصفحة صفحة خلفية. |
| [getClass()](#getClass--) |  |
| [getConnects()](#getConnects--) | يحتوي على عنصر Connect لكل اتصال بين شكلين في الرسم. |
| [getID()](#getID--) | المعرّف الفريد للعنصر داخل العنصر الأب. |
| [getName()](#getName--) | اسم العنصر. |
| [getNameU()](#getNameU--) | الاسم العام للعنصر. |
| [getPageSheet()](#getPageSheet--) | يحتوي على عناصر تحدد ورقة الصفحة لعنصر Page أو Master. |
| [getPages()](#getPages--) | مجموعة الصفحات. |
| [getReviewerID()](#getReviewerID--) | معرّف المراجع المرتبط بطبقة العلامات. |
| [getShapes()](#getShapes--) | مجموعة الأشكال. |
| [getViewCenterX()](#getViewCenterX--) | تحدد ViewCenterX و ViewCenterY نقطة مركزية على الصفحة يتبناها العرض (النافذة) الجديد عند فتحه مبدئيًا. |
| [getViewCenterY()](#getViewCenterY--) | تحدد ViewCenterX و ViewCenterY نقطة مركزية على الصفحة يتبناها العرض (النافذة) الجديد عند فتحه مبدئيًا. |
| [getViewScale()](#getViewScale--) | عامل التكبير الافتراضي لاستخدامه عند فتح عرض (نافذة) جديد للصفحة. |
| [glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId)](#glueShapeToConnectorBeginX-long-java.lang.String-long-) | لصق الشكل بـ BeginX للموصل. |
| [glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId)](#glueShapeToConnectorEndX-long-java.lang.String-long-) | لصق الشكل بـ EndX للموصل. |
| [glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo)](#glueShapes-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-) | لصق الأشكال. |
| [glueShapes(long shapeFromId, int placeTo, long shapeToId)](#glueShapes-long-int-long-) | ربط الأشكال |
| [glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId)](#glueShapesInContainer-long-int-int-long-) | ربط الأشكال في الحاوية |
| [glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId)](#glueShapesInContainer-long-java.lang.String-java.lang.String-long-) | ربط الأشكال في الحاوية باستخدام اسم الاتصال |
| [glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId)](#glueShapesInContainerByID-long-int-int-long-) | ربط الأشكال بواسطة معرف الاتصال في الحاوية |
| [hashCode()](#hashCode--) |  |
| [layout(LayoutOptions options)](#layout-com.aspose.diagram.LayoutOptions-) | يقوم بترتيب الأشكال و/أو إعادة توجيه الموصلات للصفحة. |
| [moveTo(int index)](#moveTo-int-) | ينقل الصفحة إلى موقع آخر في الصفحات. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [sendBackward(long shapeId)](#sendBackward-long-) | ينقل شكلاً، معرفًا بواسطة ID، خطوة واحدة إلى الخلف في ترتيب z-order. |
| [sendToBack(long shapeId)](#sendToBack-long-) | ينقل شكلاً، معرفًا بواسطة ID، إلى الخلف في ترتيب z-order. |
| [setAssociatedPage(Page value)](#setAssociatedPage-com.aspose.diagram.Page-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getAssociatedPage()](../../com.aspose.diagram/page\#getAssociatedPage--) |
| [setBackPage(Page value)](#setBackPage-com.aspose.diagram.Page-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getBackPage()](../../com.aspose.diagram/page\#getBackPage--) |
| [setBackground(int value)](#setBackground-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getBackground()](../../com.aspose.diagram/page\#getBackground--) |
| [setID(int value)](#setID-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/page\#getID--) |
| [setName(String value)](#setName-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getName()](../../com.aspose.diagram/page\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNameU()](../../com.aspose.diagram/page\#getNameU--) |
| [setPages(PageCollection value)](#setPages-com.aspose.diagram.PageCollection-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPages()](../../com.aspose.diagram/page\#getPages--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | تطبيق سمة مسبقة الإعداد على هذه الصفحة |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | تطبيق نمط سريع لمتغيّر سمة مسبقة الإعداد على هذه الصفحة |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | تطبيق متغيّر سمة مسبقة الإعداد على هذه الصفحة |
| [setReviewerID(int value)](#setReviewerID-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getReviewerID()](../../com.aspose.diagram/page\#getReviewerID--) |
| [setViewCenterX(double value)](#setViewCenterX-double-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewCenterX()](../../com.aspose.diagram/page\#getViewCenterX--) |
| [setViewCenterY(double value)](#setViewCenterY-double-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewCenterY()](../../com.aspose.diagram/page\#getViewCenterY--) |
| [setViewScale(double value)](#setViewScale-double-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewScale()](../../com.aspose.diagram/page\#getViewScale--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Page() {#Page--}
```
public Page()
```


المُنشئ.

### Page(int ID) {#Page-int-}
```
public Page(int ID)
```


المُنشئ.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| ID | int |  |

### addActiveXControl(int type, double pinX, double pinY, double width, double height) {#addActiveXControl-int-double-double-double-double-}
```
public long addActiveXControl(int type, double pinX, double pinY, double width, double height)
```


ينشئ عنصر تحكم Activex.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| النوع | int | نوع التحكم. |
| pinX | double | يحدد الإحداثي x لدبوس الشكل (مركز الدوران) بالنسبة للصفحة. |
| pinY | double | يحدد إحداثي y لدبوس الشكل (مركز الدوران) بالنسبة إلى الصفحة. |
| العرض | double | يحدد عرض الشكل بالبوصة. |
| height | double | يحدد ارتفاع الشكل بالبوصة. |

**Returns:**
long -
### addComment(Shape shape, String comment) {#addComment-com.aspose.diagram.Shape-java.lang.String-}
```
public void addComment(Shape shape, String comment)
```


يضيف تعليقًا إلى شكل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | يحدد الشكل الذي يضيف التعليق. |
| تعليق | java.lang.String | سلسلة التعليق. |

### addComment(double pinX, double pinY, String comment) {#addComment-double-double-java.lang.String-}
```
public void addComment(double pinX, double pinY, String comment)
```


يضيف تعليقًا مع PinX و PinY المحددين.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد إحداثي x لدبوس التعليق (مركز الدوران) بالنسبة إلى الصفحة. |
| pinY | double | يحدد إحداثي y لدبوس التعليق (مركز الدوران) بالنسبة إلى الصفحة. |
| تعليق | java.lang.String | سلسلة التعليق. |

### addComment(long shapeID, String comment) {#addComment-long-java.lang.String-}
```
public void addComment(long shapeID, String comment)
```


يضيف تعليقًا إلى شكل باستخدام معرف الشكل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeID | long | معرّف الشكل الذي يضيف التعليق. |
| تعليق | java.lang.String | سلسلة التعليق. |

### addShape(Shape newShape, String masterName) {#addShape-com.aspose.diagram.Shape-java.lang.String-}
```
public long addShape(Shape newShape, String masterName)
```


يضيف شكلًا تم إنشاؤه بواسطة القالب إلى صفحة محددة.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| newShape | [Shape](../../com.aspose.diagram/shape) | كائن شكل جديد[Shape](../../com.aspose.diagram/shape). |
| masterName | java.lang.String | اسم القالب. |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### addShape(double pinX, double pinY, double width, double height, InputStream stream) {#addShape-double-double-double-double-java.io.InputStream-}
```
public long addShape(double pinX, double pinY, double width, double height, InputStream stream)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double |  |
| pinY | double |  |
| العرض | double |  |
| height | double |  |
| stream | java.io.InputStream |  |

**Returns:**
long
### addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream) {#addShape-double-double-double-double-java.io.InputStream-java.io.InputStream-}
```
public long addShape(double pinX, double pinY, double width, double height, InputStream imageStream, InputStream objectDataStream)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double |  |
| pinY | double |  |
| العرض | double |  |
| height | double |  |
| imageStream | java.io.InputStream |  |
| objectDataStream | java.io.InputStream |  |

**Returns:**
long
### addShape(double pinX, double pinY, double width, double height, String masterName) {#addShape-double-double-double-double-java.lang.String-}
```
public long addShape(double pinX, double pinY, double width, double height, String masterName)
```


يضيف شكلًا تم إنشاؤه بواسطة القالب على الصفحة مع PinX و PinY والعرض والارتفاع المحددين.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد الإحداثي x لدبوس الشكل (مركز الدوران) بالنسبة للصفحة. |
| pinY | double | يحدد إحداثي y لدبوس الشكل (مركز الدوران) بالنسبة إلى الصفحة. |
| العرض | double | يحدد عرض الشكل بالبوصة. |
| height | double | يحدد ارتفاع الشكل بالبوصة. |
| masterName | java.lang.String | اسم القالب. |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate) {#addShape-double-double-double-double-java.lang.String-boolean-}
```
public long addShape(double pinX, double pinY, double width, double height, String masterName, boolean isCalculate)
```


يضيف شكلًا تم إنشاؤه بواسطة القالب على الصفحة مع PinX و PinY المحددين.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد الإحداثي x لدبوس الشكل (مركز الدوران) بالنسبة للصفحة. |
| pinY | double | يحدد إحداثي y لدبوس الشكل (مركز الدوران) بالنسبة إلى الصفحة. |
| العرض | double | يحدد عرض الشكل بالبوصة. |
| height | double | يحدد ارتفاع الشكل بالبوصة. |
| masterName | java.lang.String | اسم القالب. |
| isCalculate | boolean | هل يتم حساب الشكل أم لا. |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### addShape(double pinX, double pinY, String masterName) {#addShape-double-double-java.lang.String-}
```
public long addShape(double pinX, double pinY, String masterName)
```


يضيف شكلًا تم إنشاؤه بواسطة القالب على الصفحة مع PinX و PinY المحددين.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد الإحداثي x لدبوس الشكل (مركز الدوران) بالنسبة للصفحة. |
| pinY | double | يحدد إحداثي y لدبوس الشكل (مركز الدوران) بالنسبة إلى الصفحة. |
| masterName | java.lang.String | اسم القالب. |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### addShape(double pinX, double pinY, String masterName, boolean isCalculate) {#addShape-double-double-java.lang.String-boolean-}
```
public long addShape(double pinX, double pinY, String masterName, boolean isCalculate)
```


يضيف شكلًا تم إنشاؤه بواسطة القالب على الصفحة مع PinX و PinY المحددين.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد الإحداثي x لدبوس الشكل (مركز الدوران) بالنسبة للصفحة. |
| pinY | double | يحدد إحداثي y لدبوس الشكل (مركز الدوران) بالنسبة إلى الصفحة. |
| masterName | java.lang.String | اسم القالب. |
| isCalculate | boolean | هل يتم حساب الشكل أم لا. |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### addText(double pinX, double pinY, double width, double height, String text) {#addText-double-double-double-double-java.lang.String-}
```
public Shape addText(double pinX, double pinY, double width, double height, String text)
```


يضيف نصًا مع PinX و PinY المحددين.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد إحداثي x لدبوس النص (مركز الدوران) بالنسبة إلى الصفحة. |
| pinY | double | يحدد إحداثي y لدبوس النص (مركز الدوران) بالنسبة إلى الصفحة. |
| العرض | double |  |
| height | double |  |
| text | java.lang.String | سلسلة النص. |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Returns a shape object that represents the new text object.
### addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size) {#addText-double-double-double-double-java.lang.String-java.lang.String-java.lang.String-double-}
```
public Shape addText(double pinX, double pinY, double width, double height, String text, String fontName, String fontColor, double size)
```


يضيف نصًا مع PinX و PinY المحددين.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد إحداثي x لدبوس النص (مركز الدوران) بالنسبة إلى الصفحة. |
| pinY | double | يحدد إحداثي y لدبوس النص (مركز الدوران) بالنسبة إلى الصفحة. |
| العرض | double | يحدد عرض النص. |
| height | double | يحدد ارتفاع النص. |
| text | java.lang.String | سلسلة النص. |
| fontName | java.lang.String | اسم خط النص. |
| fontColor | java.lang.String | لون خط النص. |
| الحجم | double | حجم خط النص. |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - Returns a shape object that represents the new text object.
### applyStyle(int textStyle, int lineStyle, int fillStyle) {#applyStyle-int-int-int-}
```
public void applyStyle(int textStyle, int lineStyle, int fillStyle)
```


يطبق النمط للصفحة الكاملة. القيمة الافتراضية هي -1.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| textStyle | int | معرف نمط النص. |
| lineStyle | int | معرف نمط الخط. |
| fillStyle | int | معرف نمط التعبئة. |

### autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options) {#autoSpaceShapes-com.aspose.diagram.ShapeCollection-com.aspose.diagram.AutoSpaceOptions-}
```
public void autoSpaceShapes(ShapeCollection shapes, AutoSpaceOptions options)
```


تباعد تلقائي للأشكال

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapes | [ShapeCollection](../../com.aspose.diagram/shapecollection) | يحدد أن الأشكال تكون موزعة تلقائيًا. |
| options | [AutoSpaceOptions](../../com.aspose.diagram/autospaceoptions) |  |

### bringForward(long shapeId) {#bringForward-long-}
```
public void bringForward(long shapeId)
```


يحرك شكلًا، معرفًا بالمعرف ID، إلى الأمام بموقع واحد في ترتيب Z.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeId | long | معرف shape.long |

### bringToFront(long shapeId) {#bringToFront-long-}
```
public void bringToFront(long shapeId)
```


يحرك شكلًا، معرفًا بالمعرف ID، إلى مقدمة ترتيب Z.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeId | long | معرف shape.long |

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


يتمركز أشكال الصفحة بالنسبة لامتداد الصفحة. تمركز الأشكال لا يغير موقعها بالنسبة لبعضها.

### connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector) {#connectShapesViaConnector-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void connectShapesViaConnector(Shape shapeFrom, int placeFrom, Shape shapeTo, int placeTo, Shape connector)
```


ربط الأشكال عبر الموصل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | الشكل الذي يبدأ منه الموصل [Shape](../../com.aspose.diagram/shape). |
| placeFrom | int | الموقع على الشكل الأول حيث سيتم ربط الموصل Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | الشكل الذي ينتهي فيه الموصل [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | الموقع على الشكل الثاني حيث سيتم ربط الموصل Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| connector | [Shape](../../com.aspose.diagram/shape) | الشكل من النوع موصل ديناميكي [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId) {#connectShapesViaConnector-long-int-long-int-long-}
```
public void connectShapesViaConnector(long shapeFromId, int placeFrom, long shapeToId, int placeTo, long connectorId)
```


ربط الأشكال عبر الموصل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFromId | long | معرف الشكل حيث يبدأ الموصل [Shape](../../com.aspose.diagram/shape). |
| placeFrom | int | الموقع على الشكل الأول حيث سيتم ربط الموصل Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeToId | long | معرف الشكل حيث ينتهي الموصل [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | الموقع على الشكل الثاني حيث سيتم ربط الموصل Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| connectorId | long | معرف الشكل من النوع Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId) {#connectShapesViaConnector-long-java.lang.String-long-java.lang.String-long-}
```
public void connectShapesViaConnector(long shapeFromId, String fromConnectionName, long shapeToId, String toConnectionName, long connectorId)
```


ربط الأشكال عبر الموصل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFromId | long | معرف الشكل حيث يبدأ الموصل [Shape](../../com.aspose.diagram/shape). |
| fromConnectionName | java.lang.String | اسم الاتصال على الشكل الأول حيث سيتم ربط الموصل. |
| shapeToId | long | معرف الشكل حيث ينتهي الموصل [Shape](../../com.aspose.diagram/shape). |
| toConnectionName | java.lang.String | اسم الاتصال على الشكل الثاني حيث سيتم ربط الموصل. |
| connectorId | long | معرف الشكل من النوع Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector) {#connectShapesViaConnectorIndex-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void connectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, int toIndex, Shape connector)
```


ربط الأشكال عبر فهرس الموصل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | الشكل الذي يبدأ منه الموصل [Shape](../../com.aspose.diagram/shape). |
| fromIndex | int | فهرس الاتصال على الشكل الأول |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | الشكل الذي ينتهي فيه الموصل [Shape](../../com.aspose.diagram/shape). |
| toIndex | int | فهرس الاتصال على الشكل الثاني |
| connector | [Shape](../../com.aspose.diagram/shape) | الشكل من النوع موصل ديناميكي [Shape](../../com.aspose.diagram/shape). |

### connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId) {#connectShapesViaConnectorIndex-long-int-long-int-long-}
```
public void connectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, int toIndex, long connectorId)
```


ربط الأشكال عبر فهرس الموصل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFromId | long | معرف الشكل حيث يبدأ الموصل [Shape](../../com.aspose.diagram/shape). |
| fromIndex | int | فهرس الاتصال على الشكل الأول |
| shapeToId | long | معرف الشكل حيث ينتهي الموصل [Shape](../../com.aspose.diagram/shape). |
| toIndex | int | فهرس الاتصال على الشكل الثاني |
| connectorId | long | معرف الشكل من النوع Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### copy(Page source) {#copy-com.aspose.diagram.Page-}
```
public void copy(Page source)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| source | [Page](../../com.aspose.diagram/page) |  |

### dispose() {#dispose--}
```
public void dispose()
```


ينفّذ مهامًا محددة من قبل التطبيق تتعلق بتحرير أو إطلاق أو إعادة ضبط الموارد غير المُدارة.

### drawEllipse(double pinX, double pinY, double width, double height) {#drawEllipse-double-double-double-double-}
```
public long drawEllipse(double pinX, double pinY, double width, double height)
```


عملية رسم Ellipse.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد الإحداثي x لدبوس الشكل (مركز الدوران) بالنسبة للصفحة. |
| pinY | double | يحدد إحداثي y لدبوس الشكل (مركز الدوران) بالنسبة إلى الصفحة. |
| العرض | double | يحدد عرض الشكل |
| height | double | يحدد ارتفاع الشكل |

**Returns:**
long -
### drawLine(double beginX, double beginY, double endX, double endY) {#drawLine-double-double-double-double-}
```
public long drawLine(double beginX, double beginY, double endX, double endY)
```


عملية رسم خط واحد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| beginX | double | يحدد إحداثي x الابتدائي لموضع الشكل بالنسبة للصفحة. |
| beginY | double | يحدد إحداثي y الابتدائي لموضع الشكل بالنسبة للصفحة. |
| endX | double | يحدد إحداثي x النهائي لموضع الشكل بالنسبة للصفحة. |
| endY | double | يحدد إحداثي y النهائي لموضع الشكل بالنسبة للصفحة. |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### drawLine(double pinX, double pinY, double width, double height, double[] xyArray) {#drawLine-double-double-double-double-double---}
```
public long drawLine(double pinX, double pinY, double width, double height, double[] xyArray)
```


عملية رسم خط.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد الإحداثي x لدبوس الشكل (مركز الدوران) بالنسبة للصفحة. |
| pinY | double | يحدد إحداثي y لدبوس الشكل (مركز الدوران) بالنسبة إلى الصفحة. |
| العرض | double | يحدد عرض الشكل |
| height | double | يحدد ارتفاع الشكل |
| xyArray | double[] | مصفوفة من قيم x و y المتناوبة التي تحدد نقاط الشكل الجديد |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### drawOwal(double x1, double y1, double x2, double y2) {#drawOwal-double-double-double-double-}
```
public long drawOwal(double x1, double y1, double x2, double y2)
```


عملية رسم owal.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| x1 | double | يحدد إحداثي x الذي يمثل الزاوية السفلية اليسرى للمستطيل |
| y1 | double | يحدد إحداثي y الذي يمثل الزاوية السفلية اليسرى للمستطيل |
| x2 | double | يحدد إحداثي x الذي يمثل الزاوية العلوية اليمنى للمستطيل |
| y2 | double | يحدد إحداثي y الذي يمثل الزاوية العلوية اليمنى للمستطيل |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray) {#drawPolyline-double-double-double-double-double---}
```
public long drawPolyline(double pinX, double pinY, double width, double height, double[] xyArray)
```


عملية رسم Polyline.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | double | يحدد الإحداثي x لدبوس الشكل (مركز الدوران) بالنسبة للصفحة. |
| pinY | double | يحدد إحداثي y لدبوس الشكل (مركز الدوران) بالنسبة إلى الصفحة. |
| العرض | double | يحدد عرض الشكل |
| height | double | يحدد ارتفاع الشكل |
| xyArray | double[] | مصفوفة من قيم x و y المتناوبة التي تحدد نقاط الشكل الجديد |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### drawPolyline(double[] xyArray) {#drawPolyline-double---}
```
public long drawPolyline(double[] xyArray)
```


عملية رسم Polyline.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| xyArray | double[] | مصفوفة من قيم x و y المتناوبة التي تحدد نقاط الشكل الجديد |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### drawRectangle(double x1, double y1, double x2, double y2) {#drawRectangle-double-double-double-double-}
```
public long drawRectangle(double x1, double y1, double x2, double y2)
```


عملية رسم مستطيل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| x1 | double | يحدد إحداثي x الذي يمثل الزاوية السفلية اليسرى للمستطيل |
| y1 | double | يحدد إحداثي y الذي يمثل الزاوية السفلية اليسرى للمستطيل |
| x2 | double | يحدد إحداثي x الذي يمثل الزاوية العلوية اليمنى للمستطيل |
| y2 | double | يحدد إحداثي y الذي يمثل الزاوية العلوية اليمنى للمستطيل |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### drawRectangle(float pinX, float pinY, double width, double height) {#drawRectangle-float-float-double-double-}
```
public long drawRectangle(float pinX, float pinY, double width, double height)
```


عملية رسم مستطيل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| pinX | float | يحدد الإحداثي x لدبوس الشكل (مركز الدوران) بالنسبة للصفحة. |
| pinY | float | يحدد إحداثي y لدبوس الشكل (مركز الدوران) بالنسبة إلى الصفحة. |
| العرض | double | يحدد عرض الشكل |
| height | double | يحدد ارتفاع الشكل |

**Returns:**
long - المعرّف الفريد للشكل داخل مجموعة الأشكال في الصفحة المحددة.
### dropContainer(Shape targetShape) {#dropContainer-com.aspose.diagram.Shape-}
```
public Shape dropContainer(Shape targetShape)
```


عملية إنشاء Container.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| targetShape | [Shape](../../com.aspose.diagram/shape) | الشكل الهدف |

**Returns:**
[Shape](../../com.aspose.diagram/shape) - The shape within shapes collection on the specified page.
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
### getAssociatedPage() {#getAssociatedPage--}
```
public Page getAssociatedPage()
```


معرّف صفحة الرسم الأصلية التي تم وضع علامات عليها في طبقات علامات منفصلة من قبل مراجعوا الرسم.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getBackPage() {#getBackPage--}
```
public Page getBackPage()
```


صفحة الخلفية للصفحة.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getBackground() {#getBackground--}
```
public int getBackground()
```


علامة تشير إلى ما إذا كانت الصفحة صفحة خلفية.

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnects() {#getConnects--}
```
public ConnectCollection getConnects()
```


يحتوي على عنصر Connect لكل اتصال بين شكلين في الرسم.

**Returns:**
[ConnectCollection](../../com.aspose.diagram/connectcollection)
### getID() {#getID--}
```
public int getID()
```


المعرّف الفريد للعنصر داخل العنصر الأب.

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


اسم العنصر.

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


الاسم العام للعنصر.

**Returns:**
java.lang.String
### getPageSheet() {#getPageSheet--}
```
public PageSheet getPageSheet()
```


يحتوي على عناصر تحدد ورقة الصفحة لعنصر Page أو Master.

**Returns:**
[PageSheet](../../com.aspose.diagram/pagesheet)
### getPages() {#getPages--}
```
public PageCollection getPages()
```


مجموعة الصفحات.

**Returns:**
[PageCollection](../../com.aspose.diagram/pagecollection)
### getReviewerID() {#getReviewerID--}
```
public int getReviewerID()
```


معرّف المراجع المرتبط بطبقة العلامات.

**Returns:**
int
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


مجموعة الأشكال.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getViewCenterX() {#getViewCenterX--}
```
public double getViewCenterX()
```


تحدد ViewCenterX و ViewCenterY نقطة مركزية على الصفحة يتبناها العرض (النافذة) الجديد عند فتحه مبدئيًا.

**Returns:**
double
### getViewCenterY() {#getViewCenterY--}
```
public double getViewCenterY()
```


تحدد ViewCenterX و ViewCenterY نقطة مركزية على الصفحة يتبناها العرض (النافذة) الجديد عند فتحه مبدئيًا.

**Returns:**
double
### getViewScale() {#getViewScale--}
```
public double getViewScale()
```


عامل التكبير الافتراضي لاستخدامه عند فتح عرض (نافذة) جديد للصفحة. على سبيل المثال، 1 = 100٪؛ 1.5 = 150٪، وهكذا.

**Returns:**
double
### glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId) {#glueShapeToConnectorBeginX-long-java.lang.String-long-}
```
public void glueShapeToConnectorBeginX(long shapeFromId, String connectionName, long connectorId)
```


لصق الشكل بـ BeginX للموصل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFromId | long | معرف الشكل حيث يبدأ الموصل [Shape](../../com.aspose.diagram/shape). |
| connectionName | java.lang.String | اسم الاتصال على الشكل حيث سيتم ربط الموصل. |
| connectorId | long | معرف الشكل من النوع Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId) {#glueShapeToConnectorEndX-long-java.lang.String-long-}
```
public void glueShapeToConnectorEndX(long shapeToId, String connectionName, long connectorId)
```


لصق الشكل بـ EndX للموصل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeToId | long | معرف الشكل حيث ينتهي الموصل [Shape](../../com.aspose.diagram/shape). |
| connectionName | java.lang.String | اسم الاتصال على الشكل الثاني حيث سيتم ربط الموصل. |
| connectorId | long | معرف الشكل من النوع Dynamic connector [Shape](../../com.aspose.diagram/shape). |

### glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo) {#glueShapes-com.aspose.diagram.Shape-int-com.aspose.diagram.Shape-}
```
public void glueShapes(Shape shapeFrom, int placeTo, Shape shapeTo)
```


لصق الأشكال.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFrom | [Shape](../../com.aspose.diagram/shape) | الشكل الذي يتم لصقه من [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | الموقع على الشكل الأول حيث يتم لصق Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeTo | [Shape](../../com.aspose.diagram/shape) | الشكل الذي يتم اللصق إليه [Shape](../../com.aspose.diagram/shape). |

### glueShapes(long shapeFromId, int placeTo, long shapeToId) {#glueShapes-long-int-long-}
```
public void glueShapes(long shapeFromId, int placeTo, long shapeToId)
```


ربط الأشكال

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFromId | long | معرّف الشكل الذي يتم لصقه من [Shape](../../com.aspose.diagram/shape). |
| placeTo | int | الموقع على الشكل الأول حيث يتم لصق Aspose.Diagram.Manipulation.ConnectionPointPlace. |
| shapeToId | long | معرّف الشكل الذي يتم اللصق إليه [Shape](../../com.aspose.diagram/shape). |

### glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId) {#glueShapesInContainer-long-int-int-long-}
```
public void glueShapesInContainer(long shapeFromId, int shapeToBeginConnectionIndex, int shapeToEndConnectionIndex, long shapeToId)
```


ربط الأشكال في الحاوية

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFromId | long | معرّف الشكل الذي يتم لصقه من [Shape](../../com.aspose.diagram/shape). |
| shapeToBeginConnectionIndex | int | الموقع على فهرس الاتصال الأول حيث يتم اللصق. |
| shapeToEndConnectionIndex | int | الموقع على فهرس الاتصال النهائي حيث يتم اللصق. |
| shapeToId | long | معرّف الشكل الذي يتم اللصق إليه [Shape](../../com.aspose.diagram/shape). |

### glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId) {#glueShapesInContainer-long-java.lang.String-java.lang.String-long-}
```
public void glueShapesInContainer(long shapeFromId, String shapeToBeginConnectionName, String shapeToEndConnectionName, long shapeToId)
```


ربط الأشكال في الحاوية باستخدام اسم الاتصال

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFromId | long | معرّف الشكل الذي يتم لصقه من [Shape](../../com.aspose.diagram/shape). |
| shapeToBeginConnectionName | java.lang.String | الموقع على اسم الاتصال الأول حيث يتم اللصق. |
| shapeToEndConnectionName | java.lang.String | الموقع على اسم الاتصال النهائي حيث يتم اللصق. |
| shapeToId | long | معرّف الشكل الذي يتم اللصق إليه [Shape](../../com.aspose.diagram/shape). |

### glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId) {#glueShapesInContainerByID-long-int-int-long-}
```
public void glueShapesInContainerByID(long shapeFromId, int shapeToBeginConnectionID, int shapeToEndConnectionID, long shapeToId)
```


ربط الأشكال بواسطة معرف الاتصال في الحاوية

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeFromId | long | معرّف الشكل الذي يتم لصقه من [Shape](../../com.aspose.diagram/shape). |
| shapeToBeginConnectionID | int | الموقع على معرف الاتصال الأول حيث يتم اللصق. |
| shapeToEndConnectionID | int | الموقع على معرف الاتصال النهائي حيث يتم اللصق. |
| shapeToId | long | معرّف الشكل الذي يتم اللصق إليه [Shape](../../com.aspose.diagram/shape). |

### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### layout(LayoutOptions options) {#layout-com.aspose.diagram.LayoutOptions-}
```
public void layout(LayoutOptions options)
```


يقوم بترتيب الأشكال و/أو إعادة توجيه الموصلات للصفحة.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| options | [LayoutOptions](../../com.aspose.diagram/layoutoptions) | استخدام [LayoutOptions](../../com.aspose.diagram/layoutoptions) لتكوين خيارات التخطيط. |

### moveTo(int index) {#moveTo-int-}
```
public void moveTo(int index)
```


ينقل الصفحة إلى موقع آخر في الصفحات.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| الفهرس | int | فهرس الصفحة الوجهة. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### sendBackward(long shapeId) {#sendBackward-long-}
```
public void sendBackward(long shapeId)
```


ينقل شكلاً، معرفًا بواسطة ID، خطوة واحدة إلى الخلف في ترتيب z-order.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeId | long | معرف shape.long |

### sendToBack(long shapeId) {#sendToBack-long-}
```
public void sendToBack(long shapeId)
```


ينقل شكلاً، معرفًا بواسطة ID، إلى الخلف في ترتيب z-order.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shapeId | long | معرف shape.long |

### setAssociatedPage(Page value) {#setAssociatedPage-com.aspose.diagram.Page-}
```
public void setAssociatedPage(Page value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getAssociatedPage()](../../com.aspose.diagram/page\#getAssociatedPage--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setBackPage(Page value) {#setBackPage-com.aspose.diagram.Page-}
```
public void setBackPage(Page value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getBackPage()](../../com.aspose.diagram/page\#getBackPage--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setBackground(int value) {#setBackground-int-}
```
public void setBackground(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getBackground()](../../com.aspose.diagram/page\#getBackground--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/page\#getID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getName()](../../com.aspose.diagram/page\#getName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNameU()](../../com.aspose.diagram/page\#getNameU--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setPages(PageCollection value) {#setPages-com.aspose.diagram.PageCollection-}
```
public void setPages(PageCollection value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPages()](../../com.aspose.diagram/page\#getPages--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [PageCollection](../../com.aspose.diagram/pagecollection) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


تطبيق سمة مسبقة الإعداد على هذه الصفحة

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


تطبيق نمط سريع لمتغيّر سمة مسبقة الإعداد على هذه الصفحة

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


تطبيق متغيّر سمة مسبقة الإعداد على هذه الصفحة

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setReviewerID(int value) {#setReviewerID-int-}
```
public void setReviewerID(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getReviewerID()](../../com.aspose.diagram/page\#getReviewerID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setViewCenterX(double value) {#setViewCenterX-double-}
```
public void setViewCenterX(double value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewCenterX()](../../com.aspose.diagram/page\#getViewCenterX--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setViewCenterY(double value) {#setViewCenterY-double-}
```
public void setViewCenterY(double value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewCenterY()](../../com.aspose.diagram/page\#getViewCenterY--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setViewScale(double value) {#setViewScale-double-}
```
public void setViewScale(double value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewScale()](../../com.aspose.diagram/page\#getViewScale--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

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

