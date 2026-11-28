---
title: "FileFormatUtil"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يوفر طرقًا مساعدة لتحويل تعداد تنسيقات الملفات إلى سلاسل أو امتدادات ملفات والعكس."
type: docs
weight: 162
url: /ar/java/com.aspose.diagram/fileformatutil/
---

**Inheritance:**
java.lang.Object
```
public class FileFormatUtil
```

يوفر طرقًا مساعدة لتحويل تعداد تنسيقات الملفات إلى سلاسل أو امتدادات ملفات والعكس.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [FileFormatUtil()](#FileFormatUtil--) |  |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [detectFileFormat(InputStream stream)](#detectFileFormat-java.io.InputStream-) | يكتشف ويعيد المعلومات حول تنسيق ملف Visio المخزن في تدفق. |
| [detectFileFormat(String filePath)](#detectFileFormat-java.lang.String-) | يكتشف ويعيد المعلومات حول تنسيق ملف Visio المخزن في ملف. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FileFormatUtil() {#FileFormatUtil--}
```
public FileFormatUtil()
```


### detectFileFormat(InputStream stream) {#detectFileFormat-java.io.InputStream-}
```
public static FileFormatInfo detectFileFormat(InputStream stream)
```


يكتشف ويعيد المعلومات حول تنسيق ملف Visio المخزن في تدفق.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | التدفق |

**Returns:**
[FileFormatInfo](../../com.aspose.diagram/fileformatinfo) - A [FileFormatInfo](../../com.aspose.diagram/fileformatinfo) object that contains the detected information.
### detectFileFormat(String filePath) {#detectFileFormat-java.lang.String-}
```
public static FileFormatInfo detectFileFormat(String filePath)
```


يكتشف ويعيد المعلومات حول تنسيق ملف Visio المخزن في ملف.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| filePath | java.lang.String | مسار الملف. |

**Returns:**
[FileFormatInfo](../../com.aspose.diagram/fileformatinfo) - A [FileFormatInfo](../../com.aspose.diagram/fileformatinfo) object that contains the detected information.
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

