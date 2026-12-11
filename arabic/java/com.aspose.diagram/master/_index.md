---
title: "Master"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يحتوي على عناصر تُعرّف ماستر للمستند."
type: docs
weight: 257
url: /ar/java/com.aspose.diagram/master/
---

**Inheritance:**
java.lang.Object
```
public class Master
```

يحتوي على عناصر تُعرّف master للمستند. الـ master هو شكل على stencil تستخدمه بشكل متكرر لإنشاء رسومات. عندما تقوم بسحب شكل من stencil إلى صفحة الرسم، يصبح الشكل نسخة من ذلك الـ master، وتُدرج نسخة محلية من الـ master في المستند.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Master()](#Master--) | المُنشئ. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [deepClone()](#deepClone--) | ينشئ نسخة عميقة من هذا المثيل. |
| [dispose()](#dispose--) | ينفّذ مهامًا محددة من قبل التطبيق تتعلق بتحرير أو إطلاق أو إعادة ضبط الموارد غير المُدارة. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAlignName()](#getAlignName--) | يحدد ما إذا كان نص الـ master في نافذة الـ stencil محاذيًا إلى اليسار أو اليمين أو الوسط. |
| [getBaseID()](#getBaseID--) | معرّف GUID (معرّف عالمي فريد) يحدد الـ master عبر المستندات. |
| [getClass()](#getClass--) |  |
| [getConnects()](#getConnects--) | يحتوي على عنصر Connect لكل اتصال بين شكلين في الرسم. |
| [getHidden()](#getHidden--) | يحدد ما إذا كان القالب مخفيًا في واجهة المستخدم. |
| [getID()](#getID--) | المعرّف الفريد للعنصر داخل العنصر الأب. |
| [getIcon()](#getIcon--) | يحدد أيقونة ثنائية مشفرة بتنسيق MIME (Multipurpose Internet Mail Extensions) (بتنسيق .ico) لعنصر Master أو MasterShortcut في المستند. |
| [getIconSize()](#getIconSize--) | حجم أيقونة العنصر. |
| [getIconUpdate()](#getIconUpdate--) | يحدد ما إذا كانت الأيقونة تُنشأ تلقائيًا من القالب نفسه. |
| [getMatchByName()](#getMatchByName--) | تحدد سمة MatchByName كيفية اتخاذ Microsoft Visio قرار ما إذا كان القالب المستند موجودًا بالفعل عندما يتم إسقاط نسخة من القالب على صفحة الرسم. |
| [getName()](#getName--) | اسم العنصر. |
| [getNameU()](#getNameU--) | الاسم العام للعنصر. |
| [getPageSheet()](#getPageSheet--) | يحتوي على عناصر تحدد ورقة الصفحة لعنصر Page أو Master. |
| [getPatternFlags()](#getPatternFlags--) | تحدد سمة PatternFlags ما إذا كان القالب يتصرف كنمط مخصص. |
| [getPrompt()](#getPrompt--) | شريط الحالة وتلميح الأداة للعنصر. |
| [getShapes()](#getShapes--) | مجموعة من كائنات Shape. |
| [getUniqueID()](#getUniqueID--) | معرف GUID يحدد القالب داخل المستند. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAlignName(int value)](#setAlignName-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getAlignName()](../../com.aspose.diagram/master\#getAlignName--) |
| [setBaseID(UUID value)](#setBaseID-java.util.UUID-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getBaseID()](../../com.aspose.diagram/master\#getBaseID--) |
| [setHidden(int value)](#setHidden-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getHidden()](../../com.aspose.diagram/master\#getHidden--) |
| [setID(int value)](#setID-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/master\#getID--) |
| [setIcon(byte[] value)](#setIcon-byte---) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIcon()](../../com.aspose.diagram/master\#getIcon--) |
| [setIconSize(int value)](#setIconSize-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIconSize()](../../com.aspose.diagram/master\#getIconSize--) |
| [setIconUpdate(int value)](#setIconUpdate-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIconUpdate()](../../com.aspose.diagram/master\#getIconUpdate--) |
| [setMatchByName(int value)](#setMatchByName-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMatchByName()](../../com.aspose.diagram/master\#getMatchByName--) |
| [setName(String value)](#setName-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getName()](../../com.aspose.diagram/master\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNameU()](../../com.aspose.diagram/master\#getNameU--) |
| [setPatternFlags(int value)](#setPatternFlags-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPatternFlags()](../../com.aspose.diagram/master\#getPatternFlags--) |
| [setPrompt(String value)](#setPrompt-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPrompt()](../../com.aspose.diagram/master\#getPrompt--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getUniqueID()](../../com.aspose.diagram/master\#getUniqueID--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Master() {#Master--}
```
public Master()
```


المُنشئ.

### deepClone() {#deepClone--}
```
public Object deepClone()
```


ينشئ نسخة عميقة من هذا المثيل.

**Returns:**
java.lang.Object -
### dispose() {#dispose--}
```
public void dispose()
```


ينفّذ مهامًا محددة من قبل التطبيق تتعلق بتحرير أو إطلاق أو إعادة ضبط الموارد غير المُدارة.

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
### getAlignName() {#getAlignName--}
```
public int getAlignName()
```


يحدد ما إذا كان نص الـ master في نافذة الـ stencil محاذيًا إلى اليسار أو اليمين أو الوسط.

**Returns:**
int
### getBaseID() {#getBaseID--}
```
public UUID getBaseID()
```


معرّف GUID (معرّف عالمي فريد) يحدد الـ master عبر المستندات.

**Returns:**
java.util.UUID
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
### getHidden() {#getHidden--}
```
public int getHidden()
```


يحدد ما إذا كان القالب مخفيًا في واجهة المستخدم.

**Returns:**
int
### getID() {#getID--}
```
public int getID()
```


المعرّف الفريد للعنصر داخل العنصر الأب.

**Returns:**
int
### getIcon() {#getIcon--}
```
public byte[] getIcon()
```


يحدد أيقونة ثنائية مشفرة بتنسيق MIME (Multipurpose Internet Mail Extensions) (بتنسيق .ico) لعنصر Master أو MasterShortcut في المستند.

**Returns:**
byte[]
### getIconSize() {#getIconSize--}
```
public int getIconSize()
```


حجم أيقونة العنصر.

**Returns:**
int
### getIconUpdate() {#getIconUpdate--}
```
public int getIconUpdate()
```


يحدد ما إذا كانت الأيقونة تُنشأ تلقائيًا من القالب نفسه.

**Returns:**
int
### getMatchByName() {#getMatchByName--}
```
public int getMatchByName()
```


تحدد سمة MatchByName كيفية اتخاذ Microsoft Visio قرار ما إذا كان القالب المستند موجودًا بالفعل عندما يتم إسقاط نسخة من القالب على صفحة الرسم. وتسمح التغييرات التي تُجرى على القالب المستند بأن تُطبق على النسخ الجديدة من القالب، حتى إذا تم سحب النسخ من ملف قالب مستقل.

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
### getPatternFlags() {#getPatternFlags--}
```
public int getPatternFlags()
```


تحدد سمة PatternFlags ما إذا كان القالب يتصرف كنمط مخصص.

**Returns:**
int
### getPrompt() {#getPrompt--}
```
public String getPrompt()
```


شريط الحالة وتلميح الأداة للعنصر.

**Returns:**
java.lang.String
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


مجموعة من كائنات Shape.

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


معرف GUID يحدد القالب داخل المستند.

**Returns:**
java.util.UUID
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




### setAlignName(int value) {#setAlignName-int-}
```
public void setAlignName(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getAlignName()](../../com.aspose.diagram/master\#getAlignName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setBaseID(UUID value) {#setBaseID-java.util.UUID-}
```
public void setBaseID(UUID value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getBaseID()](../../com.aspose.diagram/master\#getBaseID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.util.UUID |  |

### setHidden(int value) {#setHidden-int-}
```
public void setHidden(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getHidden()](../../com.aspose.diagram/master\#getHidden--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/master\#getID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setIcon(byte[] value) {#setIcon-byte---}
```
public void setIcon(byte[] value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIcon()](../../com.aspose.diagram/master\#getIcon--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | byte[] |  |

### setIconSize(int value) {#setIconSize-int-}
```
public void setIconSize(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIconSize()](../../com.aspose.diagram/master\#getIconSize--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setIconUpdate(int value) {#setIconUpdate-int-}
```
public void setIconUpdate(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIconUpdate()](../../com.aspose.diagram/master\#getIconUpdate--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setMatchByName(int value) {#setMatchByName-int-}
```
public void setMatchByName(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMatchByName()](../../com.aspose.diagram/master\#getMatchByName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getName()](../../com.aspose.diagram/master\#getName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getNameU()](../../com.aspose.diagram/master\#getNameU--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setPatternFlags(int value) {#setPatternFlags-int-}
```
public void setPatternFlags(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPatternFlags()](../../com.aspose.diagram/master\#getPatternFlags--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setPrompt(String value) {#setPrompt-java.lang.String-}
```
public void setPrompt(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getPrompt()](../../com.aspose.diagram/master\#getPrompt--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getUniqueID()](../../com.aspose.diagram/master\#getUniqueID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.util.UUID |  |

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

