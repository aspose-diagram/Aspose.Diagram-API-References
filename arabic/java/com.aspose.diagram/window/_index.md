---
title: "Window"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يمثل نافذة مفتوحة في نسخة Microsoft Visio."
type: docs
weight: 468
url: /ar/java/com.aspose.diagram/window/
---

**Inheritance:**
java.lang.Object
```
public class Window
```

يمثل نافذة مفتوحة في نسخة Microsoft Visio. يحتوي هذا العنصر على المعلومات اللازمة لإعادة إنشاء نافذة واجهة المستخدم بدقة في مساحة عمل التطبيق عندما يتم فتح ملف DatadiagramML أولاً بواسطة Visio.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Window()](#Window--) | المُنشئ. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getContainer()](#getContainer--) | معرّف الحاوية: Page أو Sheet أو Master. |
| [getContainerType()](#getContainerType--) | يمكن أن تكون إحدى القيم التالية: Document أو Page أو Master. |
| [getDocument()](#getDocument--) | مسار الملف للمستند المعروض في هذه النافذة. |
| [getDynamicGridEnabled()](#getDynamicGridEnabled--) | يحدد ما إذا كانت ميزة الشبكة الديناميكية مفعلة للمستند أو النافذة. |
| [getGlueSettings()](#getGlueSettings--) | يحدد الكائنات التي تلصق الأشكال بها عندما يكون اللصق مفعلاً في المستند. |
| [getID()](#getID--) | المعرّف الفريد للعنصر داخل العنصر الأب. |
| [getMaster()](#getMaster--) | معرّف الـ Master إذا كانت هذه النافذة تعرض Master. |
| [getPage()](#getPage--) | معرّف الـ Page إذا كانت هذه النافذة تعرض Page. |
| [getParentWindow()](#getParentWindow--) | معرّف النافذة التي تحتوي على نافذة القالب هذه. |
| [getReadOnly()](#getReadOnly--) | علامة القراءة فقط إذا لم يكن هذا القالب قالب مستند. |
| [getSheet()](#getSheet--) | معرّف الـ Sheet في الحاوية. |
| [getShowConnectionPoints()](#getShowConnectionPoints--) | يحدد ما إذا كانت نقاط الاتصال معروضة في النافذة. |
| [getShowGrid()](#getShowGrid--) | يحدد ما إذا كان الشبكة معروضة في نافذة الرسم. |
| [getShowGuides()](#getShowGuides--) | يحدد ما إذا كانت الأدلة معروضة في نافذة الرسم. |
| [getShowPageBreaks()](#getShowPageBreaks--) | يحدد ما إذا كانت فواصل الصفحات معروضة في النافذة. |
| [getShowRulers()](#getShowRulers--) | يحدد ما إذا كانت المساطر معروضة في نافذة الرسم. |
| [getSnapAngles()](#getSnapAngles--) | يحتوي على مجموعة من عناصر SnapAngle. |
| [getSnapExtensions()](#getSnapExtensions--) | يحدد ما إذا كان إعداد امتداد الالتقاط المحدد مفعلاً أو معطلاً للنافذة النشطة. |
| [getSnapSettings()](#getSnapSettings--) | يحدد الكائنات التي تلتقط إليها الأشكال عندما يكون الالتقاط نشطًا في النافذة. |
| [getStencilGroup()](#getStencilGroup--) | يحدد مجموعة نوافذ القالب المدمجة التي تكون النافذة عضوًا فيها. |
| [getStencilGroupPos()](#getStencilGroupPos--) | يحتوي على عدد صحيح يحدد الموضع النسبي لقالب داخل مجموعة في نافذة. |
| [getTabSplitterPos()](#getTabSplitterPos--) | يحدد عرض عنصر التحكم تبويب الصفحة في نافذة الرسم (كنسبة من إجمالي عرض نافذة الرسم). |
| [getViewCenterX()](#getViewCenterX--) | قيمة مزدوجة اختيارية. |
| [getViewCenterY()](#getViewCenterY--) | قيمة مزدوجة اختيارية. |
| [getViewScale()](#getViewScale--) | قيمة مزدوجة اختيارية. |
| [getWindowHeight()](#getWindowHeight--) | ارتفاع مستطيل النافذة. |
| [getWindowLeft()](#getWindowLeft--) | الإحداثي الأيسر لمستطيل النافذة. |
| [getWindowState()](#getWindowState--) | يمكن أن تكون هذه السمة مجموعًا للقيم التالية. |
| [getWindowTop()](#getWindowTop--) | الإحداثي العلوي لمستطيل النافذة. |
| [getWindowType()](#getWindowType--) | قيمة تعداد قد تكون واحدة من التالي: Drawing, Sheet, Stencil, أو Icon. عنصر النافذة من نوع WindowType='Stencil' يجب أن يظهر بعد نافذة الرسم الأصلية (WindowType='Drawing') وقبل أي عناصر نافذة رسم أخرى. |
| [getWindowWidth()](#getWindowWidth--) | عرض مستطيل النافذة. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setContainer(int value)](#setContainer-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getContainer()](../../com.aspose.diagram/window\#getContainer--) |
| [setContainerType(int value)](#setContainerType-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getContainerType()](../../com.aspose.diagram/window\#getContainerType--) |
| [setDocument(String value)](#setDocument-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDocument()](../../com.aspose.diagram/window\#getDocument--) |
| [setDynamicGridEnabled(int value)](#setDynamicGridEnabled-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDynamicGridEnabled()](../../com.aspose.diagram/window\#getDynamicGridEnabled--) |
| [setGlueSettings(int value)](#setGlueSettings-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getGlueSettings()](../../com.aspose.diagram/window\#getGlueSettings--) |
| [setID(int value)](#setID-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/window\#getID--) |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMaster()](../../com.aspose.diagram/window\#getMaster--) |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPage()](../../com.aspose.diagram/window\#getPage--) |
| [setParentWindow(int value)](#setParentWindow-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getParentWindow()](../../com.aspose.diagram/window\#getParentWindow--) |
| [setReadOnly(int value)](#setReadOnly-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getReadOnly()](../../com.aspose.diagram/window\#getReadOnly--) |
| [setSheet(int value)](#setSheet-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSheet()](../../com.aspose.diagram/window\#getSheet--) |
| [setShowConnectionPoints(int value)](#setShowConnectionPoints-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowConnectionPoints()](../../com.aspose.diagram/window\#getShowConnectionPoints--) |
| [setShowGrid(int value)](#setShowGrid-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowGrid()](../../com.aspose.diagram/window\#getShowGrid--) |
| [setShowGuides(int value)](#setShowGuides-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowGuides()](../../com.aspose.diagram/window\#getShowGuides--) |
| [setShowPageBreaks(int value)](#setShowPageBreaks-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowPageBreaks()](../../com.aspose.diagram/window\#getShowPageBreaks--) |
| [setShowRulers(int value)](#setShowRulers-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowRulers()](../../com.aspose.diagram/window\#getShowRulers--) |
| [setSnapExtensions(int value)](#setSnapExtensions-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSnapExtensions()](../../com.aspose.diagram/window\#getSnapExtensions--) |
| [setSnapSettings(int value)](#setSnapSettings-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSnapSettings()](../../com.aspose.diagram/window\#getSnapSettings--) |
| [setStencilGroup(String value)](#setStencilGroup-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getStencilGroup()](../../com.aspose.diagram/window\#getStencilGroup--) |
| [setStencilGroupPos(int value)](#setStencilGroupPos-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getStencilGroupPos()](../../com.aspose.diagram/window\#getStencilGroupPos--) |
| [setTabSplitterPos(double value)](#setTabSplitterPos-double-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getTabSplitterPos()](../../com.aspose.diagram/window\#getTabSplitterPos--) |
| [setViewCenterX(double value)](#setViewCenterX-double-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewCenterX()](../../com.aspose.diagram/window\#getViewCenterX--) |
| [setViewCenterY(double value)](#setViewCenterY-double-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewCenterY()](../../com.aspose.diagram/window\#getViewCenterY--) |
| [setViewScale(double value)](#setViewScale-double-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewScale()](../../com.aspose.diagram/window\#getViewScale--) |
| [setWindowHeight(long value)](#setWindowHeight-long-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowHeight()](../../com.aspose.diagram/window\#getWindowHeight--) |
| [setWindowLeft(int value)](#setWindowLeft-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowLeft()](../../com.aspose.diagram/window\#getWindowLeft--) |
| [setWindowState(int value)](#setWindowState-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowState()](../../com.aspose.diagram/window\#getWindowState--) |
| [setWindowTop(int value)](#setWindowTop-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowTop()](../../com.aspose.diagram/window\#getWindowTop--) |
| [setWindowType(int value)](#setWindowType-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowType()](../../com.aspose.diagram/window\#getWindowType--) |
| [setWindowWidth(long value)](#setWindowWidth-long-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowWidth()](../../com.aspose.diagram/window\#getWindowWidth--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Window() {#Window--}
```
public Window()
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getContainer() {#getContainer--}
```
public int getContainer()
```


معرف الحاوية: Page أو Sheet أو Master. ذو صلة فقط وضروري إذا تم تحديد ContainerType.

**Returns:**
int
### getContainerType() {#getContainerType--}
```
public int getContainerType()
```


قد يكون أحد القيم التالية: Document أو Page أو Master. يكون ذا صلة فقط عندما يتم تحديد WindowType كـ Drawing أو Sheet.

**Returns:**
int
### getDocument() {#getDocument--}
```
public String getDocument()
```


مسار ملف المستند المعروض في هذه النافذة. هذه الخاصية ذات صلة بالنوافذ التي تم تحديد WindowType لها كـ Stencil.

**Returns:**
java.lang.String
### getDynamicGridEnabled() {#getDynamicGridEnabled--}
```
public int getDynamicGridEnabled()
```


يحدد ما إذا كانت ميزة الشبكة الديناميكية مفعلة للمستند أو النافذة.

**Returns:**
int
### getGlueSettings() {#getGlueSettings--}
```
public int getGlueSettings()
```


يحدد الكائنات التي تلصق الأشكال بها عندما يكون اللصق مفعلاً في المستند.

**Returns:**
int
### getID() {#getID--}
```
public int getID()
```


المعرّف الفريد للعنصر داخل العنصر الأب.

**Returns:**
int
### getMaster() {#getMaster--}
```
public Master getMaster()
```


معرّف الـ Master إذا كانت هذه النافذة تعرض Master.

**Returns:**
[Master](../../com.aspose.diagram/master)
### getPage() {#getPage--}
```
public Page getPage()
```


معرف الصفحة إذا كانت هذه النافذة تعرض صفحة. ذو صلة فقط عندما يتم تحديد WindowType كـ Drawing ويتم تحديد ContainerType كـ Page.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParentWindow() {#getParentWindow--}
```
public int getParentWindow()
```


معرف النافذة التي تحتوي على نافذة القالب هذه. ذو صلة فقط عندما يتم تحديد WindowType كـ Stencil.

**Returns:**
int
### getReadOnly() {#getReadOnly--}
```
public int getReadOnly()
```


علامة القراءة فقط إذا لم يكن هذا القالب قالب مستند.

**Returns:**
int
### getSheet() {#getSheet--}
```
public int getSheet()
```


معرف الورقة في الحاوية. ذو صلة فقط عندما يتم تحديد Container كـ Sheet.

**Returns:**
int
### getShowConnectionPoints() {#getShowConnectionPoints--}
```
public int getShowConnectionPoints()
```


يحدد ما إذا كانت نقاط الاتصال معروضة في النافذة.

**Returns:**
int
### getShowGrid() {#getShowGrid--}
```
public int getShowGrid()
```


يحدد ما إذا كان الشبكة معروضة في نافذة الرسم.

**Returns:**
int
### getShowGuides() {#getShowGuides--}
```
public int getShowGuides()
```


يحدد ما إذا كانت الأدلة معروضة في نافذة الرسم.

**Returns:**
int
### getShowPageBreaks() {#getShowPageBreaks--}
```
public int getShowPageBreaks()
```


يحدد ما إذا كانت فواصل الصفحات معروضة في النافذة.

**Returns:**
int
### getShowRulers() {#getShowRulers--}
```
public int getShowRulers()
```


يحدد ما إذا كانت المساطر معروضة في نافذة الرسم.

**Returns:**
int
### getSnapAngles() {#getSnapAngles--}
```
public FloatPointNumCollection getSnapAngles()
```


يحتوي على مجموعة من عناصر SnapAngle.

**Returns:**
[FloatPointNumCollection](../../com.aspose.diagram/floatpointnumcollection)
### getSnapExtensions() {#getSnapExtensions--}
```
public int getSnapExtensions()
```


يحدد ما إذا كان إعداد امتداد Snap محدد مفعلاً أو معطلاً للنافذة النشطة. يمكن أن تكون القيمة مجموع القيم في الجدول التالي.

**Returns:**
int
### getSnapSettings() {#getSnapSettings--}
```
public int getSnapSettings()
```


يحدد الكائنات التي تلتقطها الأشكال عندما يكون الالتقاط نشطًا في النافذة. قد تكون القيمة مجموع القيم في الجدول التالي.

**Returns:**
int
### getStencilGroup() {#getStencilGroup--}
```
public String getStencilGroup()
```


يحدد مجموعة نوافذ القالب المدمجة التي تكون هذه النافذة عضوًا فيها. هذه الخاصية ذات صلة فقط بعناصر Window التي تم تحديد سمة WindowType لها كـ Stencil، وفقط إذا كانت نافذة القالب جزءًا من مجموعة مدمجة من نوافذ القالب. جميع نوافذ القالب التي هي جزء من نفس المجموعة المدمجة لها نفس قيمة عنصر StencilGroup.

**Returns:**
java.lang.String
### getStencilGroupPos() {#getStencilGroupPos--}
```
public int getStencilGroupPos()
```


يحتوي على عدد صحيح يحدد الموضع النسبي لقالب داخل مجموعة في نافذة.

**Returns:**
int
### getTabSplitterPos() {#getTabSplitterPos--}
```
public double getTabSplitterPos()
```


يحدد عرض عنصر التحكم تبويب الصفحة في نافذة الرسم (كنسبة من إجمالي عرض نافذة الرسم).

**Returns:**
double
### getViewCenterX() {#getViewCenterX--}
```
public double getViewCenterX()
```


قيمة مزدوجة اختيارية.

**Returns:**
double
### getViewCenterY() {#getViewCenterY--}
```
public double getViewCenterY()
```


قيمة مزدوجة اختيارية.

**Returns:**
double
### getViewScale() {#getViewScale--}
```
public double getViewScale()
```


قيمة مزدوجة اختيارية.

**Returns:**
double
### getWindowHeight() {#getWindowHeight--}
```
public long getWindowHeight()
```


ارتفاع مستطيل النافذة.

**Returns:**
long
### getWindowLeft() {#getWindowLeft--}
```
public int getWindowLeft()
```


الإحداثي الأيسر لمستطيل النافذة.

**Returns:**
int
### getWindowState() {#getWindowState--}
```
public int getWindowState()
```


يمكن أن تكون هذه السمة مجموعًا للقيم التالية.

**Returns:**
int
### getWindowTop() {#getWindowTop--}
```
public int getWindowTop()
```


الإحداثي العلوي لمستطيل النافذة.

**Returns:**
int
### getWindowType() {#getWindowType--}
```
public int getWindowType()
```


قيمة تعداد قد تكون واحدة من التالي: Drawing, Sheet, Stencil, أو Icon. عنصر النافذة من نوع WindowType='Stencil' يجب أن يظهر بعد نافذة الرسم الأصلية (WindowType='Drawing') وقبل أي عناصر نافذة رسم أخرى.

**Returns:**
int
### getWindowWidth() {#getWindowWidth--}
```
public long getWindowWidth()
```


عرض مستطيل النافذة.

**Returns:**
long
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




### setContainer(int value) {#setContainer-int-}
```
public void setContainer(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getContainer()](../../com.aspose.diagram/window\#getContainer--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setContainerType(int value) {#setContainerType-int-}
```
public void setContainerType(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getContainerType()](../../com.aspose.diagram/window\#getContainerType--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setDocument(String value) {#setDocument-java.lang.String-}
```
public void setDocument(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDocument()](../../com.aspose.diagram/window\#getDocument--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setDynamicGridEnabled(int value) {#setDynamicGridEnabled-int-}
```
public void setDynamicGridEnabled(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDynamicGridEnabled()](../../com.aspose.diagram/window\#getDynamicGridEnabled--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setGlueSettings(int value) {#setGlueSettings-int-}
```
public void setGlueSettings(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getGlueSettings()](../../com.aspose.diagram/window\#getGlueSettings--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/window\#getID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMaster()](../../com.aspose.diagram/window\#getMaster--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPage()](../../com.aspose.diagram/window\#getPage--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentWindow(int value) {#setParentWindow-int-}
```
public void setParentWindow(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getParentWindow()](../../com.aspose.diagram/window\#getParentWindow--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setReadOnly(int value) {#setReadOnly-int-}
```
public void setReadOnly(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getReadOnly()](../../com.aspose.diagram/window\#getReadOnly--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setSheet(int value) {#setSheet-int-}
```
public void setSheet(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSheet()](../../com.aspose.diagram/window\#getSheet--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setShowConnectionPoints(int value) {#setShowConnectionPoints-int-}
```
public void setShowConnectionPoints(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowConnectionPoints()](../../com.aspose.diagram/window\#getShowConnectionPoints--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setShowGrid(int value) {#setShowGrid-int-}
```
public void setShowGrid(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowGrid()](../../com.aspose.diagram/window\#getShowGrid--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setShowGuides(int value) {#setShowGuides-int-}
```
public void setShowGuides(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowGuides()](../../com.aspose.diagram/window\#getShowGuides--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setShowPageBreaks(int value) {#setShowPageBreaks-int-}
```
public void setShowPageBreaks(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowPageBreaks()](../../com.aspose.diagram/window\#getShowPageBreaks--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setShowRulers(int value) {#setShowRulers-int-}
```
public void setShowRulers(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getShowRulers()](../../com.aspose.diagram/window\#getShowRulers--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setSnapExtensions(int value) {#setSnapExtensions-int-}
```
public void setSnapExtensions(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSnapExtensions()](../../com.aspose.diagram/window\#getSnapExtensions--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setSnapSettings(int value) {#setSnapSettings-int-}
```
public void setSnapSettings(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getSnapSettings()](../../com.aspose.diagram/window\#getSnapSettings--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setStencilGroup(String value) {#setStencilGroup-java.lang.String-}
```
public void setStencilGroup(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getStencilGroup()](../../com.aspose.diagram/window\#getStencilGroup--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setStencilGroupPos(int value) {#setStencilGroupPos-int-}
```
public void setStencilGroupPos(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getStencilGroupPos()](../../com.aspose.diagram/window\#getStencilGroupPos--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setTabSplitterPos(double value) {#setTabSplitterPos-double-}
```
public void setTabSplitterPos(double value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getTabSplitterPos()](../../com.aspose.diagram/window\#getTabSplitterPos--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setViewCenterX(double value) {#setViewCenterX-double-}
```
public void setViewCenterX(double value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewCenterX()](../../com.aspose.diagram/window\#getViewCenterX--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setViewCenterY(double value) {#setViewCenterY-double-}
```
public void setViewCenterY(double value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewCenterY()](../../com.aspose.diagram/window\#getViewCenterY--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setViewScale(double value) {#setViewScale-double-}
```
public void setViewScale(double value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getViewScale()](../../com.aspose.diagram/window\#getViewScale--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setWindowHeight(long value) {#setWindowHeight-long-}
```
public void setWindowHeight(long value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowHeight()](../../com.aspose.diagram/window\#getWindowHeight--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | long |  |

### setWindowLeft(int value) {#setWindowLeft-int-}
```
public void setWindowLeft(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowLeft()](../../com.aspose.diagram/window\#getWindowLeft--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setWindowState(int value) {#setWindowState-int-}
```
public void setWindowState(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowState()](../../com.aspose.diagram/window\#getWindowState--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setWindowTop(int value) {#setWindowTop-int-}
```
public void setWindowTop(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowTop()](../../com.aspose.diagram/window\#getWindowTop--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setWindowType(int value) {#setWindowType-int-}
```
public void setWindowType(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowType()](../../com.aspose.diagram/window\#getWindowType--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setWindowWidth(long value) {#setWindowWidth-long-}
```
public void setWindowWidth(long value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWindowWidth()](../../com.aspose.diagram/window\#getWindowWidth--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | long |  |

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

