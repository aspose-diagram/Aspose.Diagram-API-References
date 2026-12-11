---
title: "ForeignData"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحتوي على BLOB مشفر بتنسيق MIME Multipurpose Internet Mail Extensions لبيانات الصورة مثل صورة ميتافايل ويندوز أو بيانات OLE."
type: docs
weight: 174
url: /ar/java/com.aspose.diagram/foreigndata/
---

**Inheritance:**
java.lang.Object
```
public class ForeignData
```

يحتوي على BLOB من بيانات الصورة مُشفّرة بتنسيق MIME (Multipurpose Internet Mail Extensions)، مثل ملف Windows metafile أو bitmap أو بيانات OLE.
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [deepClone()](#deepClone--) | ينشئ نسخة عميقة من هذا المثيل. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCompressionLevel()](#getCompressionLevel--) | هذه السمة ذات معنى فقط إذا كانت البيانات الخارجية كائنًا رستريًا، مثل ملف DIB أو JPG أو PNG أو TIFF أو GIF. |
| [getCompressionType()](#getCompressionType--) | هذه السمة ذات معنى فقط إذا كانت البيانات الخارجية كائنًا رستريًا، مثل ملف DIB أو JPG أو PNG أو TIFF أو GIF. |
| [getExtentX()](#getExtentX--) | هذه السمة ذات معنى فقط إذا كانت البيانات الأجنبية ميتافايل. |
| [getExtentY()](#getExtentY--) | هذه السمة ذات معنى فقط إذا كانت البيانات الأجنبية ميتافايل. |
| [getForeignType()](#getForeignType--) | نوع البيانات. |
| [getImageData()](#getImageData--) | يمثل صورة كائن OLE كمصفوفة بايت. |
| [getMappingMode()](#getMappingMode--) | هذه السمة ذات معنى فقط إذا كانت البيانات الأجنبية ميتافايل. |
| [getObjectData()](#getObjectData--) | يمثل بيانات كائن OLE المضمنة كمصفوفة من البايتات. |
| [getObjectHeight()](#getObjectHeight--) | هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية كائن OLE2 مضمّن. |
| [getObjectSourceFullName()](#getObjectSourceFullName--) | يعيد الاسم الكامل للمصدر للملف المصدر لكائن OLE المرتبط. |
| [getObjectType()](#getObjectType--) | إذا كان سمة ForeignType هي "Object"، يجب أن يحتوي عنصر ForeignData أيضًا على سمة ObjectType. |
| [getObjectWidth()](#getObjectWidth--) | هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية كائن OLE2 مضمّن. |
| [getShowAsIcon()](#getShowAsIcon--) | هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية كائن OLE2 مضمّن. |
| [getValue()](#getValue--) | يحتوي على BLOB من بيانات الصورة مُشفّرة بتنسيق MIME (Multipurpose Internet Mail Extensions)، مثل ملف Windows metafile أو bitmap أو بيانات OLE. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCompressionLevel(double value)](#setCompressionLevel-double-) | لوصف هذه الخاصية، يرجى الاطلاع على [getCompressionLevel()](../../com.aspose.diagram/foreigndata\#getCompressionLevel--) |
| [setCompressionType(int value)](#setCompressionType-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getCompressionType()](../../com.aspose.diagram/foreigndata\#getCompressionType--) |
| [setExtentX(double value)](#setExtentX-double-) | لوصف هذه الخاصية، يرجى الاطلاع على [getExtentX()](../../com.aspose.diagram/foreigndata\#getExtentX--) |
| [setExtentY(double value)](#setExtentY-double-) | لوصف هذه الخاصية، يرجى الاطلاع على [getExtentY()](../../com.aspose.diagram/foreigndata\#getExtentY--) |
| [setForeignType(int value)](#setForeignType-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getForeignType()](../../com.aspose.diagram/foreigndata\#getForeignType--) |
| [setImageData(byte[] value)](#setImageData-byte---) | لوصف هذه الخاصية، يرجى الاطلاع على [getImageData()](../../com.aspose.diagram/foreigndata\#getImageData--) |
| [setMappingMode(int value)](#setMappingMode-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getMappingMode()](../../com.aspose.diagram/foreigndata\#getMappingMode--) |
| [setObjectData(byte[] value)](#setObjectData-byte---) | لوصف هذه الخاصية، يرجى الاطلاع على [getObjectData()](../../com.aspose.diagram/foreigndata\#getObjectData--) |
| [setObjectHeight(double value)](#setObjectHeight-double-) | لوصف هذه الخاصية، يرجى الاطلاع على [getObjectHeight()](../../com.aspose.diagram/foreigndata\#getObjectHeight--) |
| [setObjectSourceFullName(String value)](#setObjectSourceFullName-java.lang.String-) | لوصف هذه الخاصية، يرجى الاطلاع على [getObjectSourceFullName()](../../com.aspose.diagram/foreigndata\#getObjectSourceFullName--) |
| [setObjectType(int value)](#setObjectType-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getObjectType()](../../com.aspose.diagram/foreigndata\#getObjectType--) |
| [setObjectWidth(double value)](#setObjectWidth-double-) | لوصف هذه الخاصية، يرجى الاطلاع على [getObjectWidth()](../../com.aspose.diagram/foreigndata\#getObjectWidth--) |
| [setShowAsIcon(int value)](#setShowAsIcon-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getShowAsIcon()](../../com.aspose.diagram/foreigndata\#getShowAsIcon--) |
| [setValue(byte[] value)](#setValue-byte---) | لوصف هذه الخاصية، يرجى الاطلاع على [getValue()](../../com.aspose.diagram/foreigndata\#getValue--) |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompressionLevel() {#getCompressionLevel--}
```
public double getCompressionLevel()
```


هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية كائنًا رسترًا، مثل ملف DIB أو JPG أو PNG أو TIFF أو GIF. القيمة تشير إلى مستوى الضغط المطبق على الملف. يُقاس مستوى الضغط بمئات النسبة المئوية.

**Returns:**
double
### getCompressionType() {#getCompressionType--}
```
public int getCompressionType()
```


هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية كائنًا رسترًا، مثل ملف DIB أو JPG أو PNG أو TIFF أو GIF. القيمة تشير إلى نوع الضغط المطبق على الملف.

**Returns:**
int
### getExtentX() {#getExtentX--}
```
public double getExtentX()
```


هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية ملفًا ميتا. القيمة تشير إلى الامتداد الأفقي للملف الميتا.

**Returns:**
double
### getExtentY() {#getExtentY--}
```
public double getExtentY()
```


هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية ملفًا ميتا. القيمة تشير إلى الامتداد الرأسي للملف الميتا.

**Returns:**
double
### getForeignType() {#getForeignType--}
```
public int getForeignType()
```


نوع البيانات.

**Returns:**
int
### getImageData() {#getImageData--}
```
public byte[] getImageData()
```


يمثل صورة كائن OLE كمصفوفة بايت.

**Returns:**
byte[]
### getMappingMode() {#getMappingMode--}
```
public int getMappingMode()
```


هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية ملفًا ميتا. القيمة تشير إلى وضع تخطيط الملف الميتا.

**Returns:**
int
### getObjectData() {#getObjectData--}
```
public byte[] getObjectData()
```


يمثل بيانات كائن OLE المضمنة كمصفوفة من البايتات.

**Returns:**
byte[]
### getObjectHeight() {#getObjectHeight--}
```
public double getObjectHeight()
```


هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية كائن OLE2 مضمّن. القيمة تعبر عن ارتفاع الكائن بوحدات الصفحة.

**Returns:**
double
### getObjectSourceFullName() {#getObjectSourceFullName--}
```
public String getObjectSourceFullName()
```


يعيد الاسم الكامل للمصدر للملف المصدر لكائن OLE المرتبط. يدعم فقط تعيين الاسم الكامل للمصدر عندما يكون نوع الملف OleFileType.Unknown. مثل ملفات wav، avi.. إلخ..

**Returns:**
java.lang.String
### getObjectType() {#getObjectType--}
```
public int getObjectType()
```


إذا كان سمة ForeignType هي "Object"، يجب أن يحتوي عنصر ForeignData أيضًا على سمة ObjectType.

**Returns:**
int
### getObjectWidth() {#getObjectWidth--}
```
public double getObjectWidth()
```


هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية كائن OLE2 مضمّن. القيمة تعبر عن عرض الكائن بوحدات الصفحة.

**Returns:**
double
### getShowAsIcon() {#getShowAsIcon--}
```
public int getShowAsIcon()
```


هذه الخاصية ذات معنى فقط إذا كانت البيانات الأجنبية كائن OLE2 مضمّن.

**Returns:**
int
### getValue() {#getValue--}
```
public byte[] getValue()
```


يحتوي على BLOB من بيانات الصورة مُشفّرة بتنسيق MIME (Multipurpose Internet Mail Extensions)، مثل ملف Windows metafile أو bitmap أو بيانات OLE.

**Returns:**
byte[]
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




### setCompressionLevel(double value) {#setCompressionLevel-double-}
```
public void setCompressionLevel(double value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getCompressionLevel()](../../com.aspose.diagram/foreigndata\#getCompressionLevel--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setCompressionType(int value) {#setCompressionType-int-}
```
public void setCompressionType(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getCompressionType()](../../com.aspose.diagram/foreigndata\#getCompressionType--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setExtentX(double value) {#setExtentX-double-}
```
public void setExtentX(double value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getExtentX()](../../com.aspose.diagram/foreigndata\#getExtentX--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setExtentY(double value) {#setExtentY-double-}
```
public void setExtentY(double value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getExtentY()](../../com.aspose.diagram/foreigndata\#getExtentY--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setForeignType(int value) {#setForeignType-int-}
```
public void setForeignType(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getForeignType()](../../com.aspose.diagram/foreigndata\#getForeignType--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setImageData(byte[] value) {#setImageData-byte---}
```
public void setImageData(byte[] value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getImageData()](../../com.aspose.diagram/foreigndata\#getImageData--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | byte[] |  |

### setMappingMode(int value) {#setMappingMode-int-}
```
public void setMappingMode(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getMappingMode()](../../com.aspose.diagram/foreigndata\#getMappingMode--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setObjectData(byte[] value) {#setObjectData-byte---}
```
public void setObjectData(byte[] value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getObjectData()](../../com.aspose.diagram/foreigndata\#getObjectData--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | byte[] |  |

### setObjectHeight(double value) {#setObjectHeight-double-}
```
public void setObjectHeight(double value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getObjectHeight()](../../com.aspose.diagram/foreigndata\#getObjectHeight--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setObjectSourceFullName(String value) {#setObjectSourceFullName-java.lang.String-}
```
public void setObjectSourceFullName(String value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getObjectSourceFullName()](../../com.aspose.diagram/foreigndata\#getObjectSourceFullName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setObjectType(int value) {#setObjectType-int-}
```
public void setObjectType(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getObjectType()](../../com.aspose.diagram/foreigndata\#getObjectType--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setObjectWidth(double value) {#setObjectWidth-double-}
```
public void setObjectWidth(double value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getObjectWidth()](../../com.aspose.diagram/foreigndata\#getObjectWidth--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setShowAsIcon(int value) {#setShowAsIcon-int-}
```
public void setShowAsIcon(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getShowAsIcon()](../../com.aspose.diagram/foreigndata\#getShowAsIcon--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setValue(byte[] value) {#setValue-byte---}
```
public void setValue(byte[] value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getValue()](../../com.aspose.diagram/foreigndata\#getValue--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | byte[] |  |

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

