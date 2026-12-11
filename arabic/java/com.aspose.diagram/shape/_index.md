---
title: "شكل"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحتوي على عناصر تُعرّف شكلًا في صفحة رئيسية أو عنصر شكل مجموعة."
type: docs
weight: 378
url: /ar/java/com.aspose.diagram/shape/
---

**Inheritance:**
java.lang.Object
```
public class Shape
```

يحتوي على عناصر تعرف شكلاً في عنصر Master أو Page أو مجموعة أشكال.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Shape()](#Shape--) | المُنشئ. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [bringForward()](#bringForward--) | ينقل الشكل إلى الأمام بموقع واحد في ترتيب الـ z. |
| [bringToFront()](#bringToFront--) | ينقل الشكل إلى مقدمة ترتيب الـ z. |
| [centerDrawing()](#centerDrawing--) | مركز الشكل بالنسبة لامتداد الصفحة |
| [connectedShapes(int flag, String categoryFilter)](#connectedShapes-int-java.lang.String-) | يعيد مصفوفة تحتوي على المعرفات (IDs) للأشكال المتصلة بهذا الشكل. |
| [convertToGroup()](#convertToGroup--) | يحوّل تحديدًا أو كائنًا من تطبيق آخر (كائن مرتبط أو مدمج) إلى مجموعة. |
| [copy(Shape source)](#copy-com.aspose.diagram.Shape-) |  |
| [dependsOnShapes()](#dependsOnShapes--) | يعيد مصفوفة تحتوي على معرفات الأشكال التي تعتمد على شكل ما. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActiveXControl()](#getActiveXControl--) | يحصل على عنصر التحكم ActiveX. |
| [getActs()](#getActs--) | يحتوي على مجموعة من عناصر Act. |
| [getAlign()](#getAlign--) | يشير إلى محاذاة الشكل بالنسبة إلى الدليل أو نقطة الدليل التي يتم لصق الشكل بها. |
| [getChars()](#getChars--) | يحتوي على مجموعة من عناصر Char. |
| [getClass()](#getClass--) |  |
| [getClippingPath()](#getClippingPath--) | يحتوي على قيمة سلسلة مسار القص. |
| [getConnectionABCDs()](#getConnectionABCDs--) | يحتوي على مجموعة من عناصر ConnectionABCD. |
| [getConnections()](#getConnections--) | يحتوي على مجموعة من عناصر Connection. |
| [getConnectorRule()](#getConnectorRule--) | يعيد connectorRule يحتوي على معرف الشكل والاتصال المتصل بالشكل. |
| [getConnectorsType()](#getConnectorsType--) | احصل على نوع الموصلات |
| [getContainerProperties()](#getContainerProperties--) | يحتوي على خصائص الحاوية للشكل. |
| [getControlData()](#getControlData--) | يحصل على بيانات التحكم. |
| [getControls()](#getControls--) | يحتوي على مجموعة من عناصر التحكم. |
| [getData1()](#getData1--) | يحتوي على قيمة سلسلة عشوائية تُستخدم لتوفير معلومات إضافية حول الشكل. |
| [getData2()](#getData2--) | يحتوي على قيمة سلسلة عشوائية تُستخدم لتوفير معلومات إضافية حول الشكل. |
| [getData3()](#getData3--) | يحتوي على قيمة سلسلة عشوائية تُستخدم لتوفير معلومات إضافية حول الشكل. |
| [getDel()](#getDel--) | علامة تشير إلى ما إذا كان العنصر محذوفًا محليًا. |
| [getDiagram()](#getDiagram--) | العنصر الجذر لهرمية كائنات Visio. |
| [getDisplayText()](#getDisplayText--) | احصل على النص المعروض على الواجهة |
| [getEvent()](#getEvent--) | يحتوي على عناصر تحدد الصيغ التي تتحكم في أحداث الشكل. |
| [getFields()](#getFields--) | يحتوي على مجموعة من عناصر الحقل. |
| [getFill()](#getFill--) | يحتوي على قيم تنسيق التعبئة الحالية للشكل وظل الشكل المنسدل، بما في ذلك النمط ولون المقدمة ولون الخلفية. |
| [getFillStyle()](#getFillStyle--) | ورقة الأنماط التي يرث منها هذا الشكل تنسيق التعبئة. |
| [getForeign()](#getForeign--) | يحتوي على عناصر تحدد عرض وارتفاع كائن من برنامج آخر يُستخدم في مستند Microsoft Visio. |
| [getForeignData()](#getForeignData--) | يحتوي على BLOB من بيانات الصورة مُشفّرة بتنسيق MIME (Multipurpose Internet Mail Extensions)، مثل ملف Windows metafile أو bitmap أو بيانات OLE. |
| [getGeoms()](#getGeoms--) | يحتوي على مجموعة من عناصر Geom. |
| [getGroup()](#getGroup--) | يحتوي على عناصر تتحكم في كيفية إضافة الأشكال إلى مجموعة، نقل أعضاء المجموعة، واختيار المجموعات. |
| [getHelp()](#getHelp--) | يحتوي على عناصر تحدد موضوع ملف المساعدة لعنصر الشكل ومعلومات حقوق النشر. |
| [getHyperlinks()](#getHyperlinks--) | يحتوي على مجموعة من عناصر Hyperlink. |
| [getID()](#getID--) | المعرّف الفريد للعنصر داخل العنصر الأب. |
| [getImage()](#getImage--) | يحتوي على قيم الجاما والسطوع والتباين والضبابية والحدّة وإزالة الضوضاء والشفافية لصورة bitmap. |
| [getInheritActs()](#getInheritActs--) | يحتوي على الإجراءات التي يرثها الشكل من الشكل الرئيسي. |
| [getInheritChars()](#getInheritChars--) | يحتوي على قيم الأحرف التي يرثها الشكل من الشكل الرئيسي. |
| [getInheritConnections()](#getInheritConnections--) | يحتوي على الاتصالات التي يرثها الشكل من الشكل الرئيسي. |
| [getInheritControls()](#getInheritControls--) | يحتوي على عناصر التحكم للشكل الموروث من الشكل الرئيسي. |
| [getInheritEvent()](#getInheritEvent--) | يحتوي على الحدث للشكل الموروث من الشكل الرئيسي. |
| [getInheritFields()](#getInheritFields--) | يحتوي على الحقول للشكل الموروث من الشكل الرئيسي. |
| [getInheritFill()](#getInheritFill--) | يحتوي على قيم تنسيق التعبئة للشكل الموروث من النمط الأب والشكل الرئيسي. |
| [getInheritGeoms()](#getInheritGeoms--) | يحتوي على قيم Geoms للشكل الموروث من الشكل الرئيسي. |
| [getInheritGroup()](#getInheritGroup--) |  |
| [getInheritHelp()](#getInheritHelp--) | يحتوي على المساعدة للشكل الموروث من الشكل الرئيسي. |
| [getInheritHyperlinks()](#getInheritHyperlinks--) | يحتوي على الروابط التشعبية للشكل الموروث من الشكل الرئيسي. |
| [getInheritLayerMem()](#getInheritLayerMem--) | يحتوي على LayerMem للشكل الموروث من الشكل الرئيسي. |
| [getInheritLayout()](#getInheritLayout--) | يحتوي على التخطيط للشكل الموروث من الشكل الرئيسي. |
| [getInheritLine()](#getInheritLine--) | يحتوي على قيم تنسيق الخط للشكل الموروث من النمط الأب والشكل الرئيسي. |
| [getInheritMisc()](#getInheritMisc--) | يحتوي على المتنوع للشكل الموروث من الشكل الرئيسي. |
| [getInheritParas()](#getInheritParas--) | يحتوي على الفقرات للشكل الموروث من النمط الأب والشكل الرئيسي. |
| [getInheritProps()](#getInheritProps--) | يحتوي على الخصائص للشكل الموروث من الشكل الرئيسي. |
| [getInheritProtection()](#getInheritProtection--) | يحتوي على الحماية للشكل الموروث من الشكل الرئيسي. |
| [getInheritScratchs()](#getInheritScratchs--) | يحتوي على المسودات للشكل الموروث من الشكل الرئيسي. |
| [getInheritTabs()](#getInheritTabs--) | يحتوي على علامات التبويب للشكل الموروث من النمط الأب والشكل الرئيسي. |
| [getInheritTextBlock()](#getInheritTextBlock--) | يحتوي على قيم كتلة النص للشكل الموروث من النمط الأب والشكل الرئيسي. |
| [getInheritTextXForm()](#getInheritTextXForm--) | يحتوي على قيم textxform للشكل الموروث من النمط الأب والشكل الرئيسي. |
| [getInheritUsers()](#getInheritUsers--) | يحتوي على المستخدمين للشكل الموروث من الشكل الرئيسي. |
| [getInheritXForm()](#getInheritXForm--) |  |
| [getInheritXForm1D()](#getInheritXForm1D--) |  |
| [getLayerMem()](#getLayerMem--) | يحتوي على عنصر LayerMember، الذي يحدد كل طبقة يتم تعيين الشكل إليها. |
| [getLayout()](#getLayout--) | يحتوي على عناصر تتحكم في وضع الشكل وإعدادات توجيه الموصل. |
| [getLine()](#getLine--) | يحتوي على عناصر تتحكم في خصائص الخط لشكل ما، مثل النمط والوزن واللون. |
| [getLineStyle()](#getLineStyle--) | ورقة الأنماط التي يرث منها هذا الشكل تنسيق الخط |
| [getMaster()](#getMaster--) | الماستر الذي يرث منه الشكل بياناته. |
| [getMasterShape()](#getMasterShape--) | قد تكون هذه السمة موجودة فقط في الأشكال التي هي أعضاء في شكل مجموعة، وتكون المجموعة نسخة من ماستر. |
| [getMisc()](#getMisc--) | يحتوي على عناصر تحدد موضوع ملف المساعدة لعنصر الشكل ومعلومات حقوق النشر. |
| [getName()](#getName--) | اسم العنصر. |
| [getNameU()](#getNameU--) | الاسم العام للعنصر. |
| [getOneD()](#getOneD--) | يحدد ما إذا كان الشكل يتصرف ككائن أحادي البعد (1-D). |
| [getPage()](#getPage--) | العنصر الجذر لهرمية كائنات Visio. |
| [getParas()](#getParas--) | يحتوي على مجموعة من عناصر Para. |
| [getParentShape()](#getParentShape--) | الوالد الخاص بالشكل. |
| [getProps()](#getProps--) | يحتوي على مجموعة من عناصر Prop. |
| [getProtection()](#getProtection--) | يساعد القفل على منع التغييرات غير المقصودة على الشكل لكنه لا يمنع Microsoft Visio من إعادة تعيين القيم في ظروف أخرى. |
| [getPureText()](#getPureText--) | احصل على سلسلة النص |
| [getRelationFlag(Shape shape)](#getRelationFlag-com.aspose.diagram.Shape-) | يرجع RelationFlag الذي يمثل علاقة شكل بآخر. |
| [getRelationShapeCollection()](#getRelationShapeCollection--) | يرجع RelationShapeCollection الذي يمثل أشكال العلاقات لشكل واحد. |
| [getRootShape()](#getRootShape--) | يرجع الشكل الأعلى مستوىً في نسخة إذا كان هذا الشكل جزءًا من نسخة رئيسية. |
| [getScratchs()](#getScratchs--) | يحتوي على مجموعة من عناصر Scratch. |
| [getShapes()](#getShapes--) | يحتوي على مجموعة من عناصر Shape. |
| [getSmartTagDefs()](#getSmartTagDefs--) | يحتوي على مجموعة من عناصر SmartTagDef. |
| [getTabsCollection()](#getTabsCollection--) | يحتوي على مجموعة من عناصر التبويب. |
| [getText()](#getText--) | يحتوي على نص الشكل. |
| [getTextBlock()](#getTextBlock--) | يحتوي على عناصر تحدد المحاذاة والهوامش ومواقع إيقاف التبويب الافتراضية للنص في كتلة نص الشكل. |
| [getTextStyle()](#getTextStyle--) | StyleSheet الذي يرث منه هذا الشكل تنسيق النص. |
| [getTextXForm()](#getTextXForm--) | يحتوي على عناصر تحدد معلومات التموضع حول كتلة نص الشكل. |
| [getThreeDFormat()](#getThreeDFormat--) | يحصل على ThreeDFormat. |
| [getTwoD()](#getTwoD--) | يحدد ما إذا كان الشكل يتصرف ككائن ثنائي الأبعاد (2-D). |
| [getType()](#getType--) | نوع الشكل. |
| [getUniqueID()](#getUniqueID--) | معرف GUID (معرف عالمي فريد) مخصص لهذا الشكل. |
| [getUsers()](#getUsers--) | يحتوي على مجموعة من عناصر User. |
| [getXForm()](#getXForm--) | يحتوي على عناصر تحدد معلومات التموقع العامة حول الشكل. |
| [getXForm1D()](#getXForm1D--) | يحتوي على إحداثيات x و y لنقطة البداية ونقطة النهاية لشكل أحادي البعد. |
| [getZOrderIndex()](#getZOrderIndex--) | يرجع فهرس الشكل في ترتيب z باستثناء شكل الدليل. |
| [gluedShapes(int flag, String categoryFilter, Shape otherShape)](#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-) | يرجع مصفوفة تحتوي على معرفات الأشكال الملصقة على شكل ما. |
| [hasThemeColor()](#hasThemeColor--) | يحصل على ما إذا كان الشكل يمتلك لون السمة. |
| [hashCode()](#hashCode--) |  |
| [isConnected(Shape shape)](#isConnected-com.aspose.diagram.Shape-) | يشير إلى ما إذا كان هذان الشكلان متصلان. |
| [isContain(Shape shape)](#isContain-com.aspose.diagram.Shape-) | يشير إلى ما إذا كان هذا الشكل يحتوي على شكل آخر. |
| [isGlued(Shape shape)](#isGlued-com.aspose.diagram.Shape-) | يشير إلى ما إذا كان هذان الشكلان ملصقان. |
| [isInGroup()](#isInGroup--) | يشير إلى ما إذا كان هذا الشكل ضمن مجموعة أشكال. |
| [isIntersect(Shape shape)](#isIntersect-com.aspose.diagram.Shape-) | يشير إلى ما إذا كان هذا الشكل يتقاطع مع شكل آخر. |
| [move(double dX, double dY)](#move-double-double-) | ينقل الشكل بمقدار dX و dY بوصة من الموقع الحالي. |
| [moveTo(double newPinX, double newPinY)](#moveTo-double-double-) | ينقل الشكل إلى موقع مطلق جديد على الصفحة. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshData()](#refreshData--) |  |
| [refreshData(CalculateOptions options)](#refreshData-com.aspose.diagram.CalculateOptions-) | يقوم بتحديث موقع الشكل بما في ذلك xform والاتصال والجيوم عند تغيير نص الشكل أو غيره. |
| [replaceText(String text, String replaceText)](#replaceText-java.lang.String-java.lang.String-) | استبدل سلسلة النص في الشكل. |
| [sendBackward()](#sendBackward--) | ينقل الشكل خطوة واحدة إلى الخلف في ترتيب z. |
| [sendToBack()](#sendToBack--) | ينقل الشكل إلى الخلف في ترتيب z. |
| [setAngle(double angle)](#setAngle-double-) | يضبط زاوية جديدة للشكل. |
| [setClippingPath(String value)](#setClippingPath-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getClippingPath()](../../com.aspose.diagram/shape\\#getClippingPath--) |
| [setConnectorJumpValue(int code, int style)](#setConnectorJumpValue-int-int-) | تعيين قيمة رمز القفز وقيمة نمط القفز للموصل |
| [setConnectorsType(int type)](#setConnectorsType-int-) | تعيين نوع الموصلات |
| [setContainerProperties(ContainerProperties value)](#setContainerProperties-com.aspose.diagram.ContainerProperties-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--) |
| [setData1(String value)](#setData1-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getData1()](../../com.aspose.diagram/shape\#getData1--) |
| [setData2(String value)](#setData2-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getData2()](../../com.aspose.diagram/shape\#getData2--) |
| [setData3(String value)](#setData3-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getData3()](../../com.aspose.diagram/shape\#getData3--) |
| [setDel(int value)](#setDel-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/shape\#getDel--) |
| [setDiagram(Diagram value)](#setDiagram-com.aspose.diagram.Diagram-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--) |
| [setEvent(Event value)](#setEvent-com.aspose.diagram.Event-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getEvent()](../../com.aspose.diagram/shape\#getEvent--) |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--) |
| [setHeight(double height)](#setHeight-double-) | يحدد ارتفاعًا جديدًا للشكل. |
| [setID(long value)](#setID-long-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/shape\#getID--) |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--) |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMaster()](../../com.aspose.diagram/shape\#getMaster--) |
| [setMasterShape(Shape value)](#setMasterShape-com.aspose.diagram.Shape-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--) |
| [setName(String value)](#setName-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getName()](../../com.aspose.diagram/shape\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNameU()](../../com.aspose.diagram/shape\#getNameU--) |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPage()](../../com.aspose.diagram/shape\#getPage--) |
| [setParentShape(Shape value)](#setParentShape-com.aspose.diagram.Shape-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | تطبيق سمة مسبقة الإعداد على هذا الشكل |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | تطبيق نمط سريع لتنوع سمة مسبقة الإعداد على هذا الشكل |
| [setPresetThemeStyleMatrics(int styleIndex, int colorIndex)](#setPresetThemeStyleMatrics-int-int-) | تطبيق نمط سريع لتنوع سمة مسبقة الإعداد على هذا الشكل، مثل خيارات أنماط السمة في القائمة المنسدلة لأنماط الشكل |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | تطبيق تنوع سمة مسبقة الإعداد على هذا الشكل |
| [setProps(PropCollection value)](#setProps-com.aspose.diagram.PropCollection-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getProps()](../../com.aspose.diagram/shape\#getProps--) |
| [setText(Text value)](#setText-com.aspose.diagram.Text-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getText()](../../com.aspose.diagram/shape\#getText--) |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--) |
| [setTwoD(boolean value)](#setTwoD-boolean-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--) |
| [setType(int value)](#setType-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getType()](../../com.aspose.diagram/shape\#getType--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--) |
| [setWidth(double width)](#setWidth-double-) | يضبط العرض الجديد للشكل. |
| [setXForm(XForm value)](#setXForm-com.aspose.diagram.XForm-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getXForm()](../../com.aspose.diagram/shape\#getXForm--) |
| [setXForm1D(XForm1D value)](#setXForm1D-com.aspose.diagram.XForm1D-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--) |
| [toHTML(InputStream stream, HTMLSaveOptions options)](#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-) | ينشئ ملف HTML للشكل ويحفظه في تدفق بالتنسيق المحدد. |
| [toHTML(OutputStream stream, HTMLSaveOptions options)](#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-) | ينشئ ملف HTML للشكل ويحفظه في تدفق بالتنسيق المحدد. |
| [toHTML(String fileName, HTMLSaveOptions options)](#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-) | ينشئ ملف HTML ويحفظه في ملف. |
| [toImage(InputStream stream, ImageSaveOptions options)](#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-) | ينشئ صورة الشكل ويحفظها في تدفق بالتنسيق المحدد. |
| [toImage(OutputStream stream, ImageSaveOptions options)](#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-) | ينشئ صورة الشكل ويحفظها في تدفق بالتنسيق المحدد. |
| [toImage(String imageFile, ImageSaveOptions options)](#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-) | ينشئ صورة الشكل ويحفظها في ملف. |
| [toPdf(InputStream stream)](#toPdf-java.io.InputStream-) | ينشئ ملف PDF للشكل ويحفظه في تدفق. |
| [toPdf(OutputStream stream)](#toPdf-java.io.OutputStream-) | ينشئ ملف PDF للشكل ويحفظه في تدفق. |
| [toPdf(String fileName)](#toPdf-java.lang.String-) | يحفظ الشكل في ملف PDF. |
| [toString()](#toString--) |  |
| [toSvg(String fileName, SVGSaveOptions options)](#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-) | يحفظ الشكل في ملف SVG. |
| [ungroup()](#ungroup--) | فك تجميع الشكل |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Shape() {#Shape--}
```
public Shape()
```


المُنشئ.

### bringForward() {#bringForward--}
```
public void bringForward()
```


ينقل الشكل إلى الأمام بموقع واحد في ترتيب الـ z.

### bringToFront() {#bringToFront--}
```
public void bringToFront()
```


ينقل الشكل إلى مقدمة ترتيب الـ z.

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


مركز الشكل بالنسبة لامتداد الصفحة

### connectedShapes(int flag, String categoryFilter) {#connectedShapes-int-java.lang.String-}
```
public long[] connectedShapes(int flag, String categoryFilter)
```


يعيد مصفوفة تحتوي على المعرفات (IDs) للأشكال المتصلة بهذا الشكل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| flag | int | يقوم بترشيح مصفوفة معرفات الأشكال المرجعة حسب اتجاه الموصلات. راجع الملاحظات للحصول على القيم المحتملة Aspose.Diagram.ConnectedShapesFlags. |
| categoryFilter | java.lang.String | يقوم بترشيح مصفوفة معرفات الأشكال المرجعة عن طريق حصرها على المعرفات التي تتطابق مع الفئة المحددة categoryString. |

**Returns:**
long[] - مصفوفة المعرفات.
### convertToGroup() {#convertToGroup--}
```
public void convertToGroup()
```


يحوّل تحديدًا أو كائنًا من تطبيق آخر (كائن مرتبط أو مدمج) إلى مجموعة.

### copy(Shape source) {#copy-com.aspose.diagram.Shape-}
```
public void copy(Shape source)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| source | [Shape](../../com.aspose.diagram/shape) | الشكل المصدر |

### dependsOnShapes() {#dependsOnShapes--}
```
public long[] dependsOnShapes()
```


يعيد مصفوفة تحتوي على معرفات الأشكال التي تعتمد على شكل ما.

**Returns:**
long[] - مصفوفة المعرفات.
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
### getActiveXControl() {#getActiveXControl--}
```
public ActiveXControl getActiveXControl()
```


يحصل على عنصر التحكم ActiveX.

**Returns:**
[ActiveXControl](../../com.aspose.diagram/activexcontrol)
### getActs() {#getActs--}
```
public ActCollection getActs()
```


يحتوي على مجموعة من عناصر Act.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getAlign() {#getAlign--}
```
public Align getAlign()
```


يشير إلى محاذاة الشكل بالنسبة إلى الدليل أو نقطة الدليل التي تم لصق الشكل بها. يظهر عنصر Align فقط للأشكال الملصقة بالدلائل أو نقاط الدليل.

**Returns:**
[Align](../../com.aspose.diagram/align)
### getChars() {#getChars--}
```
public CharCollection getChars()
```


يحتوي على مجموعة من عناصر Char.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClippingPath() {#getClippingPath--}
```
public String getClippingPath()
```


يحتوي على قيمة سلسلة مسار القص.

**Returns:**
java.lang.String
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


يحتوي على مجموعة من عناصر ConnectionABCD.

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


يحتوي على مجموعة من عناصر Connection.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getConnectorRule() {#getConnectorRule--}
```
public ConnectorRule getConnectorRule()
```


يعيد connectorRule يحتوي على معرف الشكل والاتصال المتصل بالشكل.

**Returns:**
[ConnectorRule](../../com.aspose.diagram/connectorrule) - ConnectorRule.
### getConnectorsType() {#getConnectorsType--}
```
public int getConnectorsType()
```


احصل على نوع الموصلات

**Returns:**
int
### getContainerProperties() {#getContainerProperties--}
```
public ContainerProperties getContainerProperties()
```


يحتوي على خصائص الحاوية للشكل.

**Returns:**
[ContainerProperties](../../com.aspose.diagram/containerproperties)
### getControlData() {#getControlData--}
```
public byte[] getControlData()
```


يحصل على بيانات التحكم.

**Returns:**
byte[]
### getControls() {#getControls--}
```
public ControlCollection getControls()
```


يحتوي على مجموعة من عناصر التحكم.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getData1() {#getData1--}
```
public String getData1()
```


يحتوي على قيمة سلسلة عشوائية تُستخدم لتوفير معلومات إضافية حول الشكل.

**Returns:**
java.lang.String
### getData2() {#getData2--}
```
public String getData2()
```


يحتوي على قيمة سلسلة عشوائية تُستخدم لتوفير معلومات إضافية حول الشكل.

**Returns:**
java.lang.String
### getData3() {#getData3--}
```
public String getData3()
```


يحتوي على قيمة سلسلة عشوائية تُستخدم لتوفير معلومات إضافية حول الشكل.

**Returns:**
java.lang.String
### getDel() {#getDel--}
```
public int getDel()
```


علامة تشير إلى ما إذا كان العنصر محذوفًا محليًا. القيمة 1 تشير إلى أن العنصر محذوف محليًا.

**Returns:**
int
### getDiagram() {#getDiagram--}
```
public Diagram getDiagram()
```


العنصر الجذر لهرمية كائنات Visio.

**Returns:**
[Diagram](../../com.aspose.diagram/diagram)
### getDisplayText() {#getDisplayText--}
```
public String getDisplayText()
```


احصل على النص المعروض على الواجهة

**Returns:**
java.lang.String
### getEvent() {#getEvent--}
```
public Event getEvent()
```


يحتوي على عناصر تحدد الصيغ التي تتحكم في أحداث الشكل.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFields() {#getFields--}
```
public FieldCollection getFields()
```


يحتوي على مجموعة من عناصر الحقل.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getFill() {#getFill--}
```
public Fill getFill()
```


يحتوي على قيم تنسيق التعبئة الحالية للشكل وظل الشكل المنسدل، بما في ذلك النمط ولون المقدمة ولون الخلفية.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


ورقة الأنماط التي يرث منها هذا الشكل تنسيق التعبئة.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


يحتوي على عناصر تحدد العرض والارتفاع لكائن من برنامج آخر يُستخدم في مستند Microsoft Visio. كما يتضمن عناصر تحدد المسافة التي يُزاح فيها صورة الكائن داخل حدوده.

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


يحتوي على BLOB من بيانات الصورة مُشفّرة بتنسيق MIME (Multipurpose Internet Mail Extensions)، مثل ملف Windows metafile أو bitmap أو بيانات OLE.

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGeoms() {#getGeoms--}
```
public GeomCollection getGeoms()
```


يحتوي على مجموعة من عناصر Geom.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


يحتوي على عناصر تتحكم في كيفية إضافة الأشكال إلى مجموعة، نقل أعضاء المجموعة، واختيار المجموعات.

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


يحتوي على عناصر تحدد موضوع ملف المساعدة لعنصر الشكل ومعلومات حقوق النشر.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


يحتوي على مجموعة من عناصر Hyperlink.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getID() {#getID--}
```
public long getID()
```


المعرّف الفريد للعنصر داخل العنصر الأب.

**Returns:**
long
### getImage() {#getImage--}
```
public Image getImage()
```


يحتوي على قيم الجاما والسطوع والتباين والضبابية والحدّة وإزالة الضوضاء والشفافية لصورة bitmap.

**Returns:**
[Image](../../com.aspose.diagram/image)
### getInheritActs() {#getInheritActs--}
```
public ActCollection getInheritActs()
```


يحتوي على الإجراءات التي يرثها الشكل من الشكل الرئيسي.

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getInheritChars() {#getInheritChars--}
```
public CharCollection getInheritChars()
```


يحتوي على قيم الأحرف التي يرثها الشكل من الشكل الرئيسي.

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getInheritConnections() {#getInheritConnections--}
```
public ConnectionCollection getInheritConnections()
```


يحتوي على الاتصالات التي يرثها الشكل من الشكل الرئيسي.

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getInheritControls() {#getInheritControls--}
```
public ControlCollection getInheritControls()
```


يحتوي على عناصر التحكم للشكل الموروث من الشكل الرئيسي.

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getInheritEvent() {#getInheritEvent--}
```
public Event getInheritEvent()
```


يحتوي على الحدث للشكل الموروث من الشكل الرئيسي.

**Returns:**
[Event](../../com.aspose.diagram/event)
### getInheritFields() {#getInheritFields--}
```
public FieldCollection getInheritFields()
```


يحتوي على الحقول للشكل الموروث من الشكل الرئيسي.

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getInheritFill() {#getInheritFill--}
```
public Fill getInheritFill()
```


يحتوي على قيم تنسيق التعبئة للشكل الموروث من النمط الأب والشكل الرئيسي.

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getInheritGeoms() {#getInheritGeoms--}
```
public GeomCollection getInheritGeoms()
```


يحتوي على قيم Geoms للشكل الموروث من الشكل الرئيسي.

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getInheritGroup() {#getInheritGroup--}
```
public Group getInheritGroup()
```




**Returns:**
[Group](../../com.aspose.diagram/group)
### getInheritHelp() {#getInheritHelp--}
```
public Help getInheritHelp()
```


يحتوي على المساعدة للشكل الموروث من الشكل الرئيسي.

**Returns:**
[Help](../../com.aspose.diagram/help)
### getInheritHyperlinks() {#getInheritHyperlinks--}
```
public HyperlinkCollection getInheritHyperlinks()
```


يحتوي على الروابط التشعبية للشكل الموروث من الشكل الرئيسي.

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getInheritLayerMem() {#getInheritLayerMem--}
```
public LayerMem getInheritLayerMem()
```


يحتوي على LayerMem للشكل الموروث من الشكل الرئيسي.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getInheritLayout() {#getInheritLayout--}
```
public Layout getInheritLayout()
```


يحتوي على التخطيط للشكل الموروث من الشكل الرئيسي.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getInheritLine() {#getInheritLine--}
```
public Line getInheritLine()
```


يحتوي على قيم تنسيق الخط للشكل الموروث من النمط الأب والشكل الرئيسي.

**Returns:**
[Line](../../com.aspose.diagram/line)
### getInheritMisc() {#getInheritMisc--}
```
public Misc getInheritMisc()
```


يحتوي على المتنوع للشكل الموروث من الشكل الرئيسي.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getInheritParas() {#getInheritParas--}
```
public ParaCollection getInheritParas()
```


يحتوي على الفقرات للشكل الموروث من النمط الأب والشكل الرئيسي.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getInheritProps() {#getInheritProps--}
```
public PropCollection getInheritProps()
```


يحتوي على الخصائص للشكل الموروث من الشكل الرئيسي.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getInheritProtection() {#getInheritProtection--}
```
public Protection getInheritProtection()
```


يحتوي على الحماية للشكل الموروث من الشكل الرئيسي.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getInheritScratchs() {#getInheritScratchs--}
```
public ScratchCollection getInheritScratchs()
```


يحتوي على المسودات للشكل الموروث من الشكل الرئيسي.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getInheritTabs() {#getInheritTabs--}
```
public TabsCollection getInheritTabs()
```


يحتوي على علامات التبويب للشكل الموروث من النمط الأب والشكل الرئيسي.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getInheritTextBlock() {#getInheritTextBlock--}
```
public TextBlock getInheritTextBlock()
```


يحتوي على قيم كتلة النص للشكل الموروث من النمط الأب والشكل الرئيسي.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getInheritTextXForm() {#getInheritTextXForm--}
```
public TextXForm getInheritTextXForm()
```


يحتوي على قيم textxform للشكل الموروث من النمط الأب والشكل الرئيسي.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getInheritUsers() {#getInheritUsers--}
```
public UserCollection getInheritUsers()
```


يحتوي على المستخدمين للشكل الموروث من الشكل الرئيسي.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getInheritXForm() {#getInheritXForm--}
```
public XForm getInheritXForm()
```




**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getInheritXForm1D() {#getInheritXForm1D--}
```
public XForm1D getInheritXForm1D()
```




**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getLayerMem() {#getLayerMem--}
```
public LayerMem getLayerMem()
```


يحتوي على عنصر LayerMember، الذي يحدد كل طبقة يتم تعيين الشكل إليها.

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


يحتوي على عناصر تتحكم في وضع الشكل وإعدادات توجيه الموصل.

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


يحتوي على عناصر تتحكم في خصائص الخط لشكل ما، مثل النمط والوزن واللون. تحدد هذه العناصر ما إذا كانت نهايات الخط مُنسَّقة (على سبيل المثال، بسهم)، حجم تنسيقات نهايات الخط، نصف قطر الدائرة المستديرة المطبقة على الخط، ونمط غطاء الخط (دائري أو مربع).

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


ورقة الأنماط التي يرث منها هذا الشكل تنسيق الخط

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMaster() {#getMaster--}
```
public Master getMaster()
```


الماستر الذي يرث منه الشكل بياناته.

**Returns:**
[Master](../../com.aspose.diagram/master)
### getMasterShape() {#getMasterShape--}
```
public Shape getMasterShape()
```


قد يتواجد هذا السمة فقط في الأشكال التي هي أعضاء في شكل مجموعة، وتكون المجموعة نسخة من قالب رئيسي. تحتوي السمة على معرف يشير إلى الشكل الفرعي المقابل في القالب الرئيسي.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


يحتوي على عناصر تحدد موضوع ملف المساعدة لعنصر الشكل ومعلومات حقوق النشر.

**Returns:**
[Misc](../../com.aspose.diagram/misc)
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
### getOneD() {#getOneD--}
```
public boolean getOneD()
```


يحدد ما إذا كان الشكل يتصرف ككائن أحادي البعد (1-D). للقراءة فقط.

**Returns:**
boolean
### getPage() {#getPage--}
```
public Page getPage()
```


العنصر الجذر لهرمية كائنات Visio.

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


يحتوي على مجموعة من عناصر Para.

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getParentShape() {#getParentShape--}
```
public Shape getParentShape()
```


الوالد الخاص بالشكل.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getProps() {#getProps--}
```
public PropCollection getProps()
```


يحتوي على مجموعة من عناصر Prop.

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


يساعد القفل في منع التغييرات غير المقصودة على الشكل لكنه لا يمنع Microsoft Visio من إعادة ضبط القيم في ظروف أخرى. كما أنه لا يحمي من التغييرات التي تُجرى في نافذة ShapeSheet.

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getPureText() {#getPureText--}
```
public String getPureText()
```


احصل على سلسلة النص

**Returns:**
java.lang.String
### getRelationFlag(Shape shape) {#getRelationFlag-com.aspose.diagram.Shape-}
```
public int getRelationFlag(Shape shape)
```


يرجع RelationFlag الذي يمثل علاقة شكل بآخر.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | شكل |

**Returns:**
int
### getRelationShapeCollection() {#getRelationShapeCollection--}
```
public RelationShapeCollection getRelationShapeCollection()
```


يرجع RelationShapeCollection الذي يمثل أشكال العلاقات لشكل واحد.

**Returns:**
[RelationShapeCollection](../../com.aspose.diagram/relationshapecollection)
### getRootShape() {#getRootShape--}
```
public Shape getRootShape()
```


يعيد الشكل الأعلى مستوى في نسخة إذا كان هذا الشكل جزءًا من نسخة قالب رئيسي. للقراءة فقط.

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


يحتوي على مجموعة من عناصر Scratch.

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


يحتوي على مجموعة من عناصر Shape.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmartTagDefs() {#getSmartTagDefs--}
```
public SmartTagDefCollection getSmartTagDefs()
```


يحتوي على مجموعة من عناصر SmartTagDef.

**Returns:**
[SmartTagDefCollection](../../com.aspose.diagram/smarttagdefcollection)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


يحتوي على مجموعة من عناصر التبويب.

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getText() {#getText--}
```
public Text getText()
```


يحتوي على نص الشكل.

**Returns:**
[Text](../../com.aspose.diagram/text)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


يحتوي على عناصر تحدد المحاذاة والهوامش ومواقع إيقاف التبويب الافتراضية للنص في كتلة نص الشكل.

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


StyleSheet الذي يرث منه هذا الشكل تنسيق النص.

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getTextXForm() {#getTextXForm--}
```
public TextXForm getTextXForm()
```


يحتوي على عناصر تحدد معلومات التموضع حول كتلة نص الشكل.

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getThreeDFormat() {#getThreeDFormat--}
```
public ThreeDFormat getThreeDFormat()
```


يحصل على ThreeDFormat.

**Returns:**
[ThreeDFormat](../../com.aspose.diagram/threedformat)
### getTwoD() {#getTwoD--}
```
public boolean getTwoD()
```


يحدد ما إذا كان الشكل يتصرف ككائن ثنائي الأبعاد (2-D).

**Returns:**
boolean
### getType() {#getType--}
```
public int getType()
```


نوع الشكل. قد يكون أحد القيم التالية: Group, Shape, Guide, أو Foreign.

**Returns:**
int
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


معرف GUID (معرف عالمي فريد) مخصص لهذا الشكل.

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


يحتوي على مجموعة من عناصر User.

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getXForm() {#getXForm--}
```
public XForm getXForm()
```


يحتوي على عناصر تحدد معلومات التموقع العامة حول الشكل.

**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getXForm1D() {#getXForm1D--}
```
public XForm1D getXForm1D()
```


يحتوي على إحداثيات x و y لنقطة البداية ونقطة النهاية لشكل أحادي الأبعاد. يظهر هذا العنصر لأشكال أحادية الأبعاد فقط.

**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getZOrderIndex() {#getZOrderIndex--}
```
public int getZOrderIndex()
```


يرجع فهرس الشكل في ترتيب z باستثناء شكل الدليل.

**Returns:**
int
### gluedShapes(int flag, String categoryFilter, Shape otherShape) {#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-}
```
public long[] gluedShapes(int flag, String categoryFilter, Shape otherShape)
```


يرجع مصفوفة تحتوي على معرفات الأشكال الملصقة على شكل ما.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| flag | int | الأبعاد والاتجاهية لنقاط الاتصال للأشكال التي سيتم إرجاعها. انظر الملاحظات للقيم الممكنة Aspose.Diagram.GluedShapesFlags. |
| categoryFilter | java.lang.String | يقوم بترشيح مصفوفة معرفات الأشكال المرجعة عن طريق حصرها على المعرفات التي تتطابق مع الفئة المحددة categoryString. |
| otherShape | [Shape](../../com.aspose.diagram/shape) | اختياري: الشكل الإضافي الذي يجب أن تُلصق إليه الأشكال المرتجعة أيضًا، يمكن أن يكون [Shape](../../com.aspose.diagram/shape) أو null. |

**Returns:**
long[] - مصفوفة المعرفات.
### hasThemeColor() {#hasThemeColor--}
```
public boolean hasThemeColor()
```


يحصل على ما إذا كان الشكل يمتلك لون السمة.

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isConnected(Shape shape) {#isConnected-com.aspose.diagram.Shape-}
```
public boolean isConnected(Shape shape)
```


يشير إلى ما إذا كان هذان الشكلان متصلان.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | shape |

**Returns:**
boolean
### isContain(Shape shape) {#isContain-com.aspose.diagram.Shape-}
```
public boolean isContain(Shape shape)
```


يشير إلى ما إذا كان هذا الشكل يحتوي على شكل آخر.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### isGlued(Shape shape) {#isGlued-com.aspose.diagram.Shape-}
```
public boolean isGlued(Shape shape)
```


يشير إلى ما إذا كان هذان الشكلان ملصقان.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | shape |

**Returns:**
boolean
### isInGroup() {#isInGroup--}
```
public boolean isInGroup()
```


يشير إلى ما إذا كان هذا الشكل ضمن مجموعة أشكال.

**Returns:**
boolean
### isIntersect(Shape shape) {#isIntersect-com.aspose.diagram.Shape-}
```
public boolean isIntersect(Shape shape)
```


يشير إلى ما إذا كان هذا الشكل يتقاطع مع شكل آخر.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### move(double dX, double dY) {#move-double-double-}
```
public void move(double dX, double dY)
```


ينقل الشكل بمقدار dX و dY بوصة من الموقع الحالي.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| dX | double | إزاحة X double. |
| dY | double | إزاحة Y double. |

### moveTo(double newPinX, double newPinY) {#moveTo-double-double-}
```
public void moveTo(double newPinX, double newPinY)
```


ينقل الشكل إلى موقع مطلق جديد على الصفحة.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| newPinX | double | الإحداثي السيني الجديد لدبوس الشكل (مركز الدوران) بالنسبة إلى أصل العنصر الأصل double. |
| newPinY | double | الإحداثي الصادي الجديد لدبوس الشكل (مركز الدوران) بالنسبة إلى أصل العنصر الأصل double. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### refreshData() {#refreshData--}
```
public void refreshData()
```




### refreshData(CalculateOptions options) {#refreshData-com.aspose.diagram.CalculateOptions-}
```
public void refreshData(CalculateOptions options)
```


يقوم بتحديث موضع الشكل بما في ذلك xform والاتصال والجيوم عند تغيير نص الشكل أو نص آخر. سنجمع بيانات الشكل مثل نص الشكل ثم نحسب موضعه. تُستخدم هذه الطريقة فقط لتحديث بيانات الشكل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| options | [CalculateOptions](../../com.aspose.diagram/calculateoptions) |  |

### replaceText(String text, String replaceText) {#replaceText-java.lang.String-java.lang.String-}
```
public void replaceText(String text, String replaceText)
```


استبدل سلسلة النص في الشكل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| text | java.lang.String |  |
| replaceText | java.lang.String |  |

### sendBackward() {#sendBackward--}
```
public void sendBackward()
```


ينقل الشكل خطوة واحدة إلى الخلف في ترتيب z.

### sendToBack() {#sendToBack--}
```
public void sendToBack()
```


ينقل الشكل إلى الخلف في ترتيب z.

### setAngle(double angle) {#setAngle-double-}
```
public void setAngle(double angle)
```


يضبط الزاوية الجديدة للشكل. وحدة الزاوية هي الراديان.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| angle | double | زاوية جديدة وحدة قياسها راديان وليس درجة double. |

### setClippingPath(String value) {#setClippingPath-java.lang.String-}
```
public void setClippingPath(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getClippingPath()](../../com.aspose.diagram/shape\\#getClippingPath--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setConnectorJumpValue(int code, int style) {#setConnectorJumpValue-int-int-}
```
public void setConnectorJumpValue(int code, int style)
```


تعيين قيمة رمز القفز وقيمة نمط القفز للموصل

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| code | int | قيمة كود القفز |
| style | int | نمط كود القفز |

### setConnectorsType(int type) {#setConnectorsType-int-}
```
public void setConnectorsType(int type)
```


تعيين نوع الموصلات

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| النوع | int | قيمة نوع الموصلات |

### setContainerProperties(ContainerProperties value) {#setContainerProperties-com.aspose.diagram.ContainerProperties-}
```
public void setContainerProperties(ContainerProperties value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [ContainerProperties](../../com.aspose.diagram/containerproperties) |  |

### setData1(String value) {#setData1-java.lang.String-}
```
public void setData1(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getData1()](../../com.aspose.diagram/shape\#getData1--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setData2(String value) {#setData2-java.lang.String-}
```
public void setData2(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getData2()](../../com.aspose.diagram/shape\#getData2--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setData3(String value) {#setData3-java.lang.String-}
```
public void setData3(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getData3()](../../com.aspose.diagram/shape\#getData3--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDel()](../../com.aspose.diagram/shape\#getDel--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setDiagram(Diagram value) {#setDiagram-com.aspose.diagram.Diagram-}
```
public void setDiagram(Diagram value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Diagram](../../com.aspose.diagram/diagram) |  |

### setEvent(Event value) {#setEvent-com.aspose.diagram.Event-}
```
public void setEvent(Event value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getEvent()](../../com.aspose.diagram/shape\#getEvent--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Event](../../com.aspose.diagram/event) |  |

### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setHeight(double height) {#setHeight-double-}
```
public void setHeight(double height)
```


يحدد ارتفاعًا جديدًا للشكل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| height | double | ارتفاع جديد double. |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/shape\#getID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | long |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMaster()](../../com.aspose.diagram/shape\#getMaster--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setMasterShape(Shape value) {#setMasterShape-com.aspose.diagram.Shape-}
```
public void setMasterShape(Shape value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getName()](../../com.aspose.diagram/shape\#getName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNameU()](../../com.aspose.diagram/shape\#getNameU--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPage()](../../com.aspose.diagram/shape\#getPage--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentShape(Shape value) {#setParentShape-com.aspose.diagram.Shape-}
```
public void setParentShape(Shape value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


تطبيق سمة مسبقة الإعداد على هذا الشكل

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


تطبيق نمط سريع لتنوع سمة مسبقة الإعداد على هذا الشكل

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setPresetThemeStyleMatrics(int styleIndex, int colorIndex) {#setPresetThemeStyleMatrics-int-int-}
```
public void setPresetThemeStyleMatrics(int styleIndex, int colorIndex)
```


تطبيق نمط سريع لتنوع سمة مسبقة الإعداد على هذا الشكل، مثل خيارات أنماط السمة في القائمة المنسدلة لأنماط الشكل

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| styleIndex | int | صف مصفوفات النمط |
| colorIndex | int | عمود مصفوفات النمط |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


تطبيق تنوع سمة مسبقة الإعداد على هذا الشكل

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setProps(PropCollection value) {#setProps-com.aspose.diagram.PropCollection-}
```
public void setProps(PropCollection value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getProps()](../../com.aspose.diagram/shape\#getProps--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [PropCollection](../../com.aspose.diagram/propcollection) |  |

### setText(Text value) {#setText-com.aspose.diagram.Text-}
```
public void setText(Text value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getText()](../../com.aspose.diagram/shape\#getText--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [Text](../../com.aspose.diagram/text) |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setTwoD(boolean value) {#setTwoD-boolean-}
```
public void setTwoD(boolean value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getType()](../../com.aspose.diagram/shape\#getType--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.util.UUID |  |

### setWidth(double width) {#setWidth-double-}
```
public void setWidth(double width)
```


يضبط العرض الجديد للشكل.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| العرض | double | العرض الجديد مزدوج. |

### setXForm(XForm value) {#setXForm-com.aspose.diagram.XForm-}
```
public void setXForm(XForm value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getXForm()](../../com.aspose.diagram/shape\#getXForm--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [XForm](../../com.aspose.diagram/xform) |  |

### setXForm1D(XForm1D value) {#setXForm1D-com.aspose.diagram.XForm1D-}
```
public void setXForm1D(XForm1D value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [XForm1D](../../com.aspose.diagram/xform1d) |  |

### toHTML(InputStream stream, HTMLSaveOptions options) {#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(InputStream stream, HTMLSaveOptions options)
```


ينشئ ملف HTML للشكل ويحفظه في تدفق بالتنسيق المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | دفق الإخراج. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | خيارات إنشاء HTML إضافية |

### toHTML(OutputStream stream, HTMLSaveOptions options) {#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(OutputStream stream, HTMLSaveOptions options)
```


ينشئ ملف HTML للشكل ويحفظه في تدفق بالتنسيق المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| stream | java.io.OutputStream | دفق الإخراج. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | خيارات إنشاء HTML إضافية |

### toHTML(String fileName, HTMLSaveOptions options) {#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(String fileName, HTMLSaveOptions options)
```


ينشئ ملف HTML ويحفظه في ملف.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| fileName | java.lang.String | اسم الملف مع المسار الكامل. |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | خيارات حفظ HTML |

### toImage(InputStream stream, ImageSaveOptions options) {#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(InputStream stream, ImageSaveOptions options)
```


ينشئ صورة الشكل ويحفظها في تدفق بالتنسيق المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | دفق الإخراج. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | خيارات إنشاء الصورة الإضافية |

### toImage(OutputStream stream, ImageSaveOptions options) {#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(OutputStream stream, ImageSaveOptions options)
```


ينشئ صورة الشكل ويحفظها في تدفق بالتنسيق المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| stream | java.io.OutputStream | دفق الإخراج. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | خيارات إنشاء الصورة الإضافية |

### toImage(String imageFile, ImageSaveOptions options) {#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(String imageFile, ImageSaveOptions options)
```


ينشئ صورة الشكل ويحفظها في ملف. امتداد اسم الملف يحدد تنسيق الصورة.

يتم تحديد تنسيق الصورة باستخدام امتداد اسم الملف. على سبيل المثال، إذا حددت "myfile.png"، فسيتم حفظ الصورة بتنسيق PNG. يتم التعرف على امتدادات الملفات التالية: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| imageFile | java.lang.String | اسم ملف الصورة مع المسار الكامل. |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | خيارات إنشاء الصورة الإضافية |

### toPdf(InputStream stream) {#toPdf-java.io.InputStream-}
```
public void toPdf(InputStream stream)
```


ينشئ ملف PDF للشكل ويحفظه في تدفق.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | دفق الإخراج. |

### toPdf(OutputStream stream) {#toPdf-java.io.OutputStream-}
```
public void toPdf(OutputStream stream)
```


ينشئ ملف PDF للشكل ويحفظه في تدفق.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| stream | java.io.OutputStream | دفق الإخراج. |

### toPdf(String fileName) {#toPdf-java.lang.String-}
```
public void toPdf(String fileName)
```


يحفظ الشكل في ملف PDF.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| fileName | java.lang.String | اسم ملف PDF مع المسار الكامل |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toSvg(String fileName, SVGSaveOptions options) {#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-}
```
public void toSvg(String fileName, SVGSaveOptions options)
```


يحفظ الشكل في ملف SVG.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| fileName | java.lang.String | اسم ملف SVG مع المسار الكامل |
| options | [SVGSaveOptions](../../com.aspose.diagram/svgsaveoptions) | خيارات حفظ SVG |

### ungroup() {#ungroup--}
```
public void ungroup()
```


فك تجميع الشكل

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

