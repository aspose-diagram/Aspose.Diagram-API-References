---
title: "LoadOptions"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يسمح بتحديد خيارات إضافية عند تحميل مخطط إلى كائن Diagram."
type: docs
weight: 250
url: /ar/java/com.aspose.diagram/loadoptions/
---

**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

يسمح بتحديد خيارات إضافية عند تحميل مخطط إلى كائن Diagram.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [LoadOptions()](#LoadOptions--) | ينشئ مثيلاً جديداً من هذه الفئة بالقيم الافتراضية. |
| [LoadOptions(int format)](#LoadOptions-int-) | ينشئ مثيلاً جديداً من هذه الفئة بالتنسيق المحدد. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontConfigs()](#getFontConfigs--) | إعدادات خطوط فردية. |
| [getInterruptMonitor()](#getInterruptMonitor--) | مراقب المقاطعة. |
| [getLoadFilter()](#getLoadFilter--) | المرشح لتحديد كيفية تحميل البيانات. |
| [getLoadFormat()](#getLoadFormat--) | يحدد تنسيق المخطط الذي سيتم تحميله. |
| [getLocale()](#getLocale--) | الإعداد المحلي (Locale) المستخدم للمخطط في وقت تحميل الملف. |
| [getPages()](#getPages--) | يحدد فهرس الصفحات التي سيتم تحميلها. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFontConfigs(IndividualFontConfigs value)](#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) |
| [setLoadFilter(LoadFilter value)](#setLoadFilter-com.aspose.diagram.LoadFilter-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) |
| [setLoadFormat(int value)](#setLoadFormat-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) |
| [setLocale(Locale value)](#setLocale-java.util.Locale-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) |
| [setPages(ArrayList value)](#setPages-java.util.ArrayList-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPages()](../../com.aspose.diagram/loadoptions\#getPages--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


ينشئ مثيلاً جديداً من هذه الفئة بالقيم الافتراضية. تم تعيين تنسيق الملف الافتراضي كـ Aspose.Diagram.LoadFileFormat.

### LoadOptions(int format) {#LoadOptions-int-}
```
public LoadOptions(int format)
```


ينشئ مثيلاً جديداً من هذه الفئة بالتنسيق المحدد.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| تنسيق | int | تنسيق ملف Aspose.Diagram.LoadFileFormat. |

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
### getFontConfigs() {#getFontConfigs--}
```
public IndividualFontConfigs getFontConfigs()
```


إعدادات خطوط فردية. تعمل فقط مع الـ [Diagram](../../com.aspose.diagram/diagram) الذي يستخدم هذا الـ [LoadOptions](../../com.aspose.diagram/loadoptions) للتحميل.

**Returns:**
[IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


مراقب المقاطعة.

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getLoadFilter() {#getLoadFilter--}
```
public LoadFilter getLoadFilter()
```


المرشح لتحديد كيفية تحميل البيانات.

**Returns:**
[LoadFilter](../../com.aspose.diagram/loadfilter)
### getLoadFormat() {#getLoadFormat--}
```
public int getLoadFormat()
```


يحدد تنسيق المخطط الذي سيتم تحميله. الافتراضي هو Aspose.Diagram.LoadFileFormat. قراءة/كتابة Aspose.Diagram.LoadFileFormat.

**Returns:**
int
### getLocale() {#getLocale--}
```
public Locale getLocale()
```


الإعداد المحلي (Locale) المستخدم للمخطط في وقت تحميل الملف.

**Returns:**
java.util.Locale
### getPages() {#getPages--}
```
public ArrayList getPages()
```


يحدد فهرس الصفحات التي سيتم تحميلها.

**Returns:**
java.util.ArrayList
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




### setFontConfigs(IndividualFontConfigs value) {#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-}
```
public void setFontConfigs(IndividualFontConfigs value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs) |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setLoadFilter(LoadFilter value) {#setLoadFilter-com.aspose.diagram.LoadFilter-}
```
public void setLoadFilter(LoadFilter value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| value | [LoadFilter](../../com.aspose.diagram/loadfilter) |  |

### setLoadFormat(int value) {#setLoadFormat-int-}
```
public void setLoadFormat(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setLocale(Locale value) {#setLocale-java.util.Locale-}
```
public void setLocale(Locale value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.util.Locale |  |

### setPages(ArrayList value) {#setPages-java.util.ArrayList-}
```
public void setPages(ArrayList value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPages()](../../com.aspose.diagram/loadoptions\#getPages--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.util.ArrayList |  |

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

