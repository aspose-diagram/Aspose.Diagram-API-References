---
title: "ImageSaveOptions"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يسمح بتحديد خيارات إضافية عند تحويل صفحات المخطط إلى صور."
type: docs
weight: 210
url: /ar/java/com.aspose.diagram/imagesaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.SaveOptions](../../com.aspose.diagram/saveoptions), [com.aspose.diagram.RenderingSaveOptions](../../com.aspose.diagram/renderingsaveoptions)
```
public class ImageSaveOptions extends RenderingSaveOptions
```

يسمح بتحديد خيارات إضافية عند تحويل صفحات المخطط إلى صور.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [ImageSaveOptions(int saveFormat)](#ImageSaveOptions-int-) | يُنشئ مثيلاً جديدًا من هذه الفئة يمكن استخدامه لحفظ الصور المُصوَّرة بتنسيق Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat أو Aspose.Diagram.SaveFileFormat. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [createSaveOptions(int saveFormat)](#createSaveOptions-int-) | ينشئ كائن خيارات حفظ من فئة مناسبة لتنسيق الحفظ المحدد. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBookmark()](#getBookmark--) |  |
| [getClass()](#getClass--) |  |
| [getCompositingQuality()](#getCompositingQuality--) | يحدد مستوى الجودة المستخدم أثناء التركيب. |
| [getContentZoom()](#getContentZoom--) | هذه المعلمة مشابهة للقياس، لكنها لا تؤثر على حجم الصورة المُولَّدة. |
| [getDefaultFont()](#getDefaultFont--) | عند كون الأحرف في المخطط يونيكود ولم يتم تعيين قيمة الخط الصحيحة أو إذا لم يكن الخط مثبتًا محليًا، قد تظهر ككتل في PDF أو صورة أو XPS. |
| [getEmfRenderSetting()](#getEmfRenderSetting--) | إعداد لتصيير ملف Emf الميتافيل. |
| [getEnlargePage()](#getEnlargePage--) | يحدد ما إذا كان سيتم تكبير الصفحة. |
| [getExportGuideShapes()](#getExportGuideShapes--) | يحدد ما إذا كان يجب تصدير أشكال الأدلة أم لا. |
| [getExportHiddenPage()](#getExportHiddenPage--) | يحدد ما إذا كان يجب تصدير الصفحة المخفية أم لا. |
| [getImageBrightness()](#getImageBrightness--) | السطوع للصور المُولَّدة. |
| [getImageColorMode()](#getImageColorMode--) | وضع اللون للصور المُولَّدة. |
| [getImageContrast()](#getImageContrast--) | التباين للصور المُولَّدة. |
| [getInterpolationMode()](#getInterpolationMode--) | يحدد الخوارزمية المستخدمة عندما يتم تحجيم الصور أو تدويرها. |
| [getJpegQuality()](#getJpegQuality--) | قيمة تحدد جودة الصور JPEG المُولَّدة. |
| [getPageCount()](#getPageCount--) | عدد الصفحات التي سيتم تصييرها عند الحفظ إلى ملف TIFF متعدد الصفحات. |
| [getPageIndex()](#getPageIndex--) | الفهرس الصفري للصفحة الأولى التي سيتم عرضها. |
| [getPageSize()](#getPageSize--) | حجم الصفحة للصور المولدة. |
| [getPixelOffsetMode()](#getPixelOffsetMode--) | قيمة تحدد كيفية إزاحة البكسلات أثناء التصيير. |
| [getResolution()](#getResolution--) | الدقة للصور المُولَّدة، بوحدة النقاط في البوصة. |
| [getSameAsPdfConversionArea()](#getSameAsPdfConversionArea--) | يحدد ما إذا كانت منطقة الحفظ نفس منطقة PDF. |
| [getSaveForegroundPagesOnly()](#getSaveForegroundPagesOnly--) | يحدد ما إذا كانت جميع الصفحات ستحفظ كصورة أو فقط المقدمة. |
| [getSaveFormat()](#getSaveFormat--) | يحدد التنسيق الذي ستحفظ به صفحات المخطط المرسومة إذا تم استخدام كائن خيارات الحفظ هذا. |
| [getScale()](#getScale--) | عامل التكبير للصور المُولَّدة. |
| [getShapes()](#getShapes--) | الأشكال التي سيتم عرضها. |
| [getSmoothingMode()](#getSmoothingMode--) | يحدد ما إذا كان يتم تطبيق التنعيم (إزالة التعرجات) على الخطوط والمنحنيات وحواف المناطق المملوءة. |
| [getTiffCompression()](#getTiffCompression--) | نوع الضغط الذي يُطبق عند حفظ الصور المُولَّدة بتنسيق TIFF. |
| [getWarningCallback()](#getWarningCallback--) | دالة رد النداء للتحذير. |
| [hashCode()](#hashCode--) |  |
| [isExportComments()](#isExportComments--) | يحدد ما إذا كان يجب تصدير التعليقات أم لا. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBookmark(PdfBookmarkEntry value)](#setBookmark-com.aspose.diagram.PdfBookmarkEntry-) | لوصف هذه الخاصية، يرجى الاطلاع على [getBookmark()](../../com.aspose.diagram/renderingsaveoptions\#getBookmark--) |
| [setCompositingQuality(int value)](#setCompositingQuality-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getCompositingQuality()](../../com.aspose.diagram/imagesaveoptions\#getCompositingQuality--) |
| [setContentZoom(float value)](#setContentZoom-float-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getContentZoom()](../../com.aspose.diagram/imagesaveoptions\#getContentZoom--) |
| [setDefaultFont(String value)](#setDefaultFont-java.lang.String-) | لوصف هذه الخاصية، يرجى الاطلاع على [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--) |
| [setEmfRenderSetting(int value)](#setEmfRenderSetting-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getEmfRenderSetting()](../../com.aspose.diagram/renderingsaveoptions\#getEmfRenderSetting--) |
| [setEnlargePage(boolean value)](#setEnlargePage-boolean-) | لوصف هذه الخاصية، يرجى الاطلاع على [getEnlargePage()](../../com.aspose.diagram/renderingsaveoptions\#getEnlargePage--) |
| [setExportComments(boolean value)](#setExportComments-boolean-) | لوصف هذه الخاصية، يرجى الاطلاع على [isExportComments()](../../com.aspose.diagram/renderingsaveoptions\#isExportComments--) |
| [setExportGuideShapes(boolean value)](#setExportGuideShapes-boolean-) | لوصف هذه الخاصية، يرجى الاطلاع على [getExportGuideShapes()](../../com.aspose.diagram/renderingsaveoptions\#getExportGuideShapes--) |
| [setExportHiddenPage(boolean value)](#setExportHiddenPage-boolean-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getExportHiddenPage()](../../com.aspose.diagram/imagesaveoptions\#getExportHiddenPage--) |
| [setImageBrightness(float value)](#setImageBrightness-float-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getImageBrightness()](../../com.aspose.diagram/imagesaveoptions\#getImageBrightness--) |
| [setImageColorMode(int value)](#setImageColorMode-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getImageColorMode()](../../com.aspose.diagram/imagesaveoptions\#getImageColorMode--) |
| [setImageContrast(float value)](#setImageContrast-float-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getImageContrast()](../../com.aspose.diagram/imagesaveoptions\#getImageContrast--) |
| [setInterpolationMode(int value)](#setInterpolationMode-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getInterpolationMode()](../../com.aspose.diagram/imagesaveoptions\#getInterpolationMode--) |
| [setJpegQuality(int value)](#setJpegQuality-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getJpegQuality()](../../com.aspose.diagram/imagesaveoptions\#getJpegQuality--) |
| [setPageCount(int value)](#setPageCount-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPageCount()](../../com.aspose.diagram/imagesaveoptions\#getPageCount--) |
| [setPageIndex(int value)](#setPageIndex-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPageIndex()](../../com.aspose.diagram/imagesaveoptions\#getPageIndex--) |
| [setPageSize(PageSize value)](#setPageSize-com.aspose.diagram.PageSize-) | لوصف هذه الخاصية، يرجى الاطلاع على [getPageSize()](../../com.aspose.diagram/renderingsaveoptions\#getPageSize--) |
| [setPixelOffsetMode(int value)](#setPixelOffsetMode-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPixelOffsetMode()](../../com.aspose.diagram/imagesaveoptions\#getPixelOffsetMode--) |
| [setResolution(float value)](#setResolution-float-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getResolution()](../../com.aspose.diagram/imagesaveoptions\#getResolution--) |
| [setSameAsPdfConversionArea(boolean value)](#setSameAsPdfConversionArea-boolean-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSameAsPdfConversionArea()](../../com.aspose.diagram/imagesaveoptions\#getSameAsPdfConversionArea--) |
| [setSaveForegroundPagesOnly(boolean value)](#setSaveForegroundPagesOnly-boolean-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSaveForegroundPagesOnly()](../../com.aspose.diagram/imagesaveoptions\#getSaveForegroundPagesOnly--) |
| [setSaveFormat(int value)](#setSaveFormat-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSaveFormat()](../../com.aspose.diagram/imagesaveoptions\#getSaveFormat--) |
| [setScale(float value)](#setScale-float-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getScale()](../../com.aspose.diagram/imagesaveoptions\#getScale--) |
| [setShapes(ShapeCollection value)](#setShapes-com.aspose.diagram.ShapeCollection-) | لوصف هذه الخاصية، يرجى الاطلاع على [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--) |
| [setSmoothingMode(int value)](#setSmoothingMode-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSmoothingMode()](../../com.aspose.diagram/imagesaveoptions\#getSmoothingMode--) |
| [setTiffCompression(int value)](#setTiffCompression-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getTiffCompression()](../../com.aspose.diagram/imagesaveoptions\#getTiffCompression--) |
| [setWarningCallback(IWarningCallback value)](#setWarningCallback-com.aspose.diagram.IWarningCallback-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ImageSaveOptions(int saveFormat) {#ImageSaveOptions-int-}
```
public ImageSaveOptions(int saveFormat)
```


يُنشئ مثيلاً جديدًا من هذه الفئة يمكن استخدامه لحفظ الصور المُصوَّرة بتنسيق Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat أو Aspose.Diagram.SaveFileFormat.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| saveFormat | int | يمكن أن يكون Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat أو Aspose.Diagram.SaveFileFormat. |

### createSaveOptions(int saveFormat) {#createSaveOptions-int-}
```
public static SaveOptions createSaveOptions(int saveFormat)
```


ينشئ كائن خيارات حفظ من فئة مناسبة لتنسيق الحفظ المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| saveFormat | int | نوع Aspose.Diagram.SaveFileFormat الذي يتم إنشاء كائن خيارات الحفظ من أجله. |

**Returns:**
[SaveOptions](../../com.aspose.diagram/saveoptions) - An object of a class that derives from [SaveOptions](../../com.aspose.diagram/saveoptions).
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
### getBookmark() {#getBookmark--}
```
public PdfBookmarkEntry getBookmark()
```




**Returns:**
[PdfBookmarkEntry](../../com.aspose.diagram/pdfbookmarkentry)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompositingQuality() {#getCompositingQuality--}
```
public int getCompositingQuality()
```


يحدد مستوى الجودة الذي يُستخدم أثناء التركيب. هذه الخاصية لها تأثير فقط عند الحفظ إلى صيغ الصور النقطية. القيمة الافتراضية هي Aspose.Diagram.Saving.CompositingQuality.

**Returns:**
int
### getContentZoom() {#getContentZoom--}
```
public float getContentZoom()
```


هذه المعلمة مشابهة للقياس، لكنها لا تؤثر على حجم الصورة المُولَّدة. القيمة الافتراضية هي 1.0. يجب أن تكون القيمة أكبر من 0.

**Returns:**
float
### getDefaultFont() {#getDefaultFont--}
```
public String getDefaultFont()
```


عند وجود أحرف في المخطط بتنسيق Unicode ولم يتم تعيين قيمة الخط الصحيحة أو إذا لم يكن الخط مثبتًا محليًا، قد تظهر ككتل في ملفات PDF أو الصورة أو XPS. قم بتعيين الخاصية DefaultFont إلى خط مثل MingLiu أو MS Gothic لعرض هذه الأحرف.

**Returns:**
java.lang.String
### getEmfRenderSetting() {#getEmfRenderSetting--}
```
public int getEmfRenderSetting()
```


إعداد لتصيير ملف ميتافايل Emf. يمكن أن تحتوي ملفات EMF المعرّفة كـ "EMF+ Dual" على سجلات EMF+ وسجلات EMF. يمكن استخدام أي نوع من السجلات لتصيير الصورة، إما سجلات EMF+ فقط، أو سجلات EMF فقط. عندما يتم تعيين EmfPlusPrefer، سيتم تحليل سجلات EMF+، وإلا سيتم تحليل سجلات EMF فقط. القيمة الافتراضية هي EmfOnly"/>.

**Returns:**
int
### getEnlargePage() {#getEnlargePage--}
```
public boolean getEnlargePage()
```


يحدد ما إذا كان يجب تكبير الصفحة. إذا كان true - يتم تكبير الصفحة. إذا كان false - لا يتم تكبير الصفحة. القيمة الافتراضية هي true.

**Returns:**
boolean
### getExportGuideShapes() {#getExportGuideShapes--}
```
public boolean getExportGuideShapes()
```


يحدد ما إذا كان يجب تصدير أشكال الدليل أم لا. القيمة الافتراضية هي true.

**Returns:**
boolean
### getExportHiddenPage() {#getExportHiddenPage--}
```
public boolean getExportHiddenPage()
```


يحدد ما إذا كان يجب تصدير الصفحة المخفية أم لا. القيمة الافتراضية هي true.

**Returns:**
boolean
### getImageBrightness() {#getImageBrightness--}
```
public float getImageBrightness()
```


السطوع للصور المُولَّدة. هذه الخاصية لها تأثير فقط عند الحفظ إلى صيغ الصور النقطية. القيمة الافتراضية هي 0.5. يجب أن تكون القيمة في النطاق بين 0 و 1.

**Returns:**
float
### getImageColorMode() {#getImageColorMode--}
```
public int getImageColorMode()
```


وضع اللون للصور المُولَّدة. هذه الخاصية لها تأثير فقط عند الحفظ إلى صيغ الصور النقطية. القيمة الافتراضية هي Aspose.Diagram.Saving.ImageColorMode.

**Returns:**
int
### getImageContrast() {#getImageContrast--}
```
public float getImageContrast()
```


التباين للصور المُولَّدة. هذه الخاصية لها تأثير فقط عند الحفظ إلى صيغ الصور النقطية. القيمة الافتراضية هي 0.5. يجب أن تكون القيمة في النطاق بين 0 و 1.

**Returns:**
float
### getInterpolationMode() {#getInterpolationMode--}
```
public int getInterpolationMode()
```


يحدد الخوارزمية المستخدمة عند تحجيم أو تدوير الصور. هذه الخاصية لها تأثير فقط عند الحفظ إلى صيغ الصور النقطية. القيمة الافتراضية هي Aspose.Diagram.Saving.InterpolationMode.

**Returns:**
int
### getJpegQuality() {#getJpegQuality--}
```
public int getJpegQuality()
```


قيمة تحدد جودة الصور JPEG المُولَّدة. لها تأثير فقط عند الحفظ إلى JPEG. استخدم هذه الخاصية للحصول على جودة الصور المُولَّدة أو تعيينها عند الحفظ بصيغة JPEG. قد تتراوح القيمة من 0 إلى 100 حيث 0 تعني أسوأ جودة ولكن أقصى ضغط و100 تعني أفضل جودة ولكن أقل ضغط. القيمة الافتراضية هي 95.

**Returns:**
int
### getPageCount() {#getPageCount--}
```
public int getPageCount()
```


عدد الصفحات التي سيتم تصييرها عند الحفظ إلى ملف TIFF متعدد الصفحات. القيمة الافتراضية هي MaxValue والتي تعني أن جميع صفحات المخطط سيتم تصييرها.

**Returns:**
int
### getPageIndex() {#getPageIndex--}
```
public int getPageIndex()
```


الفهرس القائم على الصفر للصفحة الأولى التي سيتم عرضها. الافتراضي هو 0.

**Returns:**
int
### getPageSize() {#getPageSize--}
```
public PageSize getPageSize()
```


حجم الصفحة للصور المولدة. يمكن أن يكون [PageSize](../../com.aspose.diagram/pagesize) أو null. القيمة الافتراضية هي null. إذا كان PageSize يساوي null فسيتم الحصول على حجم الصفحة للصورة المولدة من المخطط الأصلي.

**Returns:**
[PageSize](../../com.aspose.diagram/pagesize)
### getPixelOffsetMode() {#getPixelOffsetMode--}
```
public int getPixelOffsetMode()
```


قيمة تحدد كيفية إزاحة البكسلات أثناء التصيير. هذه الخاصية لها تأثير فقط عند الحفظ إلى صيغ الصور النقطية. القيمة الافتراضية هي Aspose.Diagram.Saving.PixelOffsetMode.

**Returns:**
int
### getResolution() {#getResolution--}
```
public float getResolution()
```


الدقة للصور المُولَّدة، بوحدة النقاط في البوصة. هذه الخاصية لها تأثير فقط عند الحفظ إلى صيغ الصور النقطية. القيمة الافتراضية هي 96.

**Returns:**
float
### getSameAsPdfConversionArea() {#getSameAsPdfConversionArea--}
```
public boolean getSameAsPdfConversionArea()
```


يحدد ما إذا كانت مساحة الحفظ هي نفسها مساحة PDF. إذا كانت true - تكون مساحة التصيير هي نفسها مساحة PDF. إذا كانت false - تكون مساحة التصيير هي الافتراضية. القيمة الافتراضية هي false.

**Returns:**
boolean
### getSaveForegroundPagesOnly() {#getSaveForegroundPagesOnly--}
```
public boolean getSaveForegroundPagesOnly()
```


يحدد ما إذا كانت جميع الصفحات سيتم حفظها في الصورة أم فقط المقدمة. إذا كان true - يتم عرض صفحات المقدمة فقط (مع الخلفية إذا كانت موجودة). إذا كان false - يتم عرض صفحات المقدمة (مع الخلفية إذا كانت موجودة) ثم صفحات خلفية فارغة. يمكن إرجاع true فقط عندما يكون PageCount > 1. القيمة الافتراضية هي false.

**Returns:**
boolean
### getSaveFormat() {#getSaveFormat--}
```
public int getSaveFormat()
```


يحدد الصيغة التي سيتم حفظ صفحات المخطط المصورة بها إذا تم استخدام كائن خيارات الحفظ هذا. يمكن أن تكون Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat، Aspose.Diagram.SaveFileFormat أو Aspose.Diagram.SaveFileFormat.

**Returns:**
int
### getScale() {#getScale--}
```
public float getScale()
```


عامل التكبير للصور المُولَّدة. القيمة الافتراضية هي 1.0. يجب أن تكون القيمة أكبر من 0.

**Returns:**
float
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


الأشكال التي سيتم عرضها. العدد الافتراضي هو 0.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmoothingMode() {#getSmoothingMode--}
```
public int getSmoothingMode()
```


يحدد ما إذا كان يتم تطبيق التنعيم (مضاد التعرج) على الخطوط والمنحنيات وحواف المناطق المملوءة. هذه الخاصية لها تأثير فقط عند الحفظ إلى صيغ الصور النقطية. القيمة الافتراضية هي Aspose.Diagram.Saving.SmoothingMode.

**Returns:**
int
### getTiffCompression() {#getTiffCompression--}
```
public int getTiffCompression()
```


نوع الضغط الذي يتم تطبيقه عند حفظ الصور المُولَّدة بصيغة TIFF. له تأثير فقط عند الحفظ إلى TIFF. القيمة الافتراضية هي Aspose.Diagram.Saving.TiffCompression.

**Returns:**
int
### getWarningCallback() {#getWarningCallback--}
```
public IWarningCallback getWarningCallback()
```


دالة رد النداء للتحذير.

**Returns:**
[IWarningCallback](../../com.aspose.diagram/iwarningcallback)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isExportComments() {#isExportComments--}
```
public boolean isExportComments()
```


يحدد ما إذا كان يجب تصدير التعليقات أم لا. القيمة الافتراضية هي false.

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




### setBookmark(PdfBookmarkEntry value) {#setBookmark-com.aspose.diagram.PdfBookmarkEntry-}
```
public void setBookmark(PdfBookmarkEntry value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getBookmark()](../../com.aspose.diagram/renderingsaveoptions\#getBookmark--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [PdfBookmarkEntry](../../com.aspose.diagram/pdfbookmarkentry) |  |

### setCompositingQuality(int value) {#setCompositingQuality-int-}
```
public void setCompositingQuality(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getCompositingQuality()](../../com.aspose.diagram/imagesaveoptions\#getCompositingQuality--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setContentZoom(float value) {#setContentZoom-float-}
```
public void setContentZoom(float value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getContentZoom()](../../com.aspose.diagram/imagesaveoptions\#getContentZoom--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | float |  |

### setDefaultFont(String value) {#setDefaultFont-java.lang.String-}
```
public void setDefaultFont(String value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getDefaultFont()](../../com.aspose.diagram/saveoptions\#getDefaultFont--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setEmfRenderSetting(int value) {#setEmfRenderSetting-int-}
```
public void setEmfRenderSetting(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getEmfRenderSetting()](../../com.aspose.diagram/renderingsaveoptions\#getEmfRenderSetting--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setEnlargePage(boolean value) {#setEnlargePage-boolean-}
```
public void setEnlargePage(boolean value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getEnlargePage()](../../com.aspose.diagram/renderingsaveoptions\#getEnlargePage--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setExportComments(boolean value) {#setExportComments-boolean-}
```
public void setExportComments(boolean value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [isExportComments()](../../com.aspose.diagram/renderingsaveoptions\#isExportComments--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setExportGuideShapes(boolean value) {#setExportGuideShapes-boolean-}
```
public void setExportGuideShapes(boolean value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getExportGuideShapes()](../../com.aspose.diagram/renderingsaveoptions\#getExportGuideShapes--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setExportHiddenPage(boolean value) {#setExportHiddenPage-boolean-}
```
public void setExportHiddenPage(boolean value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getExportHiddenPage()](../../com.aspose.diagram/imagesaveoptions\#getExportHiddenPage--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setImageBrightness(float value) {#setImageBrightness-float-}
```
public void setImageBrightness(float value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getImageBrightness()](../../com.aspose.diagram/imagesaveoptions\#getImageBrightness--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | float |  |

### setImageColorMode(int value) {#setImageColorMode-int-}
```
public void setImageColorMode(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getImageColorMode()](../../com.aspose.diagram/imagesaveoptions\#getImageColorMode--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setImageContrast(float value) {#setImageContrast-float-}
```
public void setImageContrast(float value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getImageContrast()](../../com.aspose.diagram/imagesaveoptions\#getImageContrast--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | float |  |

### setInterpolationMode(int value) {#setInterpolationMode-int-}
```
public void setInterpolationMode(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getInterpolationMode()](../../com.aspose.diagram/imagesaveoptions\#getInterpolationMode--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setJpegQuality(int value) {#setJpegQuality-int-}
```
public void setJpegQuality(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getJpegQuality()](../../com.aspose.diagram/imagesaveoptions\#getJpegQuality--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setPageCount(int value) {#setPageCount-int-}
```
public void setPageCount(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPageCount()](../../com.aspose.diagram/imagesaveoptions\#getPageCount--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setPageIndex(int value) {#setPageIndex-int-}
```
public void setPageIndex(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPageIndex()](../../com.aspose.diagram/imagesaveoptions\#getPageIndex--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setPageSize(PageSize value) {#setPageSize-com.aspose.diagram.PageSize-}
```
public void setPageSize(PageSize value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getPageSize()](../../com.aspose.diagram/renderingsaveoptions\#getPageSize--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [PageSize](../../com.aspose.diagram/pagesize) |  |

### setPixelOffsetMode(int value) {#setPixelOffsetMode-int-}
```
public void setPixelOffsetMode(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPixelOffsetMode()](../../com.aspose.diagram/imagesaveoptions\#getPixelOffsetMode--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setResolution(float value) {#setResolution-float-}
```
public void setResolution(float value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getResolution()](../../com.aspose.diagram/imagesaveoptions\#getResolution--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | float |  |

### setSameAsPdfConversionArea(boolean value) {#setSameAsPdfConversionArea-boolean-}
```
public void setSameAsPdfConversionArea(boolean value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSameAsPdfConversionArea()](../../com.aspose.diagram/imagesaveoptions\#getSameAsPdfConversionArea--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setSaveForegroundPagesOnly(boolean value) {#setSaveForegroundPagesOnly-boolean-}
```
public void setSaveForegroundPagesOnly(boolean value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSaveForegroundPagesOnly()](../../com.aspose.diagram/imagesaveoptions\#getSaveForegroundPagesOnly--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setSaveFormat(int value) {#setSaveFormat-int-}
```
public void setSaveFormat(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSaveFormat()](../../com.aspose.diagram/imagesaveoptions\#getSaveFormat--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setScale(float value) {#setScale-float-}
```
public void setScale(float value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getScale()](../../com.aspose.diagram/imagesaveoptions\#getScale--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | float |  |

### setShapes(ShapeCollection value) {#setShapes-com.aspose.diagram.ShapeCollection-}
```
public void setShapes(ShapeCollection value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getShapes()](../../com.aspose.diagram/renderingsaveoptions\#getShapes--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [ShapeCollection](../../com.aspose.diagram/shapecollection) |  |

### setSmoothingMode(int value) {#setSmoothingMode-int-}
```
public void setSmoothingMode(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSmoothingMode()](../../com.aspose.diagram/imagesaveoptions\#getSmoothingMode--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setTiffCompression(int value) {#setTiffCompression-int-}
```
public void setTiffCompression(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getTiffCompression()](../../com.aspose.diagram/imagesaveoptions\#getTiffCompression--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setWarningCallback(IWarningCallback value) {#setWarningCallback-com.aspose.diagram.IWarningCallback-}
```
public void setWarningCallback(IWarningCallback value)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [IWarningCallback](../../com.aspose.diagram/iwarningcallback) |  |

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

