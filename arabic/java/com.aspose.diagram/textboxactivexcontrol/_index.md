---
title: "TextBoxActiveXControl"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يمثل عنصر تحكم ActiveX لصندوق النص."
type: docs
weight: 424
url: /ar/java/com.aspose.diagram/textboxactivexcontrol/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.ActiveXControlBase](../../com.aspose.diagram/activexcontrolbase), [com.aspose.diagram.ActiveXControl](../../com.aspose.diagram/activexcontrol)
```
public class TextBoxActiveXControl extends ActiveXControl
```

يمثل عنصر تحكم ActiveX لصندوق النص.
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBackOleColor()](#getBackOleColor--) | لون OLE للخلفية. |
| [getBorderOleColor()](#getBorderOleColor--) | لون OLE للخلفية. |
| [getBorderStyle()](#getBorderStyle--) | نوع الحدود المستخدمة من قبل التحكم. |
| [getClass()](#getClass--) |  |
| [getData()](#getData--) | البيانات الثنائية للتحكم. |
| [getDropButtonStyle()](#getDropButtonStyle--) | يحدد الرمز المعروض على زر السقوط. |
| [getEnterFieldBehavior()](#getEnterFieldBehavior--) | يحدد سلوك الاختيار عند دخول التحكم. |
| [getEnterKeyBehavior()](#getEnterKeyBehavior--) | يحدد سلوك مفتاح ENTER. |
| [getForeOleColor()](#getForeOleColor--) | لون OLE للمقدمة. |
| [getHeight()](#getHeight--) | ارتفاع التحكم بوحدة النقاط. |
| [getHideSelection()](#getHideSelection--) | يشير إلى ما إذا كان النص المحدد في التحكم يظهر مميزًا عندما لا يكون للتحكم تركيز. |
| [getIMEMode()](#getIMEMode--) | وضع وقت التشغيل الافتراضي لمحرر طريقة الإدخال للتحكم عند استلامه للتركيز. |
| [getIntegralHeight()](#getIntegralHeight--) | يشير إلى ما إذا كان التحكم سيعرض فقط أسطر النص الكاملة دون إظهار أي أسطر جزئية. |
| [getMaxLength()](#getMaxLength--) | الحد الأقصى لعدد الأحرف |
| [getMouseIcon()](#getMouseIcon--) | أيقونة مخصصة لعرضها كمؤشر الفأرة للتحكم. |
| [getMousePointer()](#getMousePointer--) | نوع الأيقونة المعروضة كمؤشر الفأرة للتحكم. |
| [getPasswordChar()](#getPasswordChar--) | حرف يُعرض بدلاً من الأحرف التي تم إدخالها. |
| [getScrollBars()](#getScrollBars--) | يشير إلى ما إذا كان التحكم يحتوي على أشرطة تمرير عمودية، أشرطة تمرير أفقية، كلاهما، أو لا شيء. |
| [getShowDropButtonTypeWhen()](#getShowDropButtonTypeWhen--) | يحدد الرمز المعروض على زر السقوط. |
| [getSpecialEffect()](#getSpecialEffect--) | التأثير الخاص بالتحكم. |
| [getTabKeyBehavior()](#getTabKeyBehavior--) | يشير إلى ما إذا كان مسموحًا بأحرف الجدولة في نص التحكم. |
| [getText()](#getText--) | نص التحكم. |
| [getType()](#getType--) | يحصل على نوع التحكم ActiveX. |
| [getWidth()](#getWidth--) | عرض التحكم بوحدة النقطة. |
| [hashCode()](#hashCode--) |  |
| [isAutoSize()](#isAutoSize--) | يشير إلى ما إذا كان التحكم سيعيد تحجيم نفسه تلقائيًا لعرض محتوياته بالكامل. |
| [isAutoTab()](#isAutoTab--) | يشير إلى ما إذا كان التركيز سيتحرك تلقائيًا إلى التحكم التالي عندما يُدخل المستخدم الحد الأقصى لعدد الأحرف. |
| [isAutoWordSelected()](#isAutoWordSelected--) | يحدد الوحدة الأساسية المستخدمة لتوسيع التحديد. |
| [isDragBehaviorEnabled()](#isDragBehaviorEnabled--) | يشير إلى ما إذا كان السحب والإفلات مفعلاً للتحكم. |
| [isEditable()](#isEditable--) | يشير إلى ما إذا كان المستخدم يمكنه الكتابة في التحكم. |
| [isEnabled()](#isEnabled--) | يشير إلى ما إذا كان التحكم يمكنه استلام التركيز والاستجابة للأحداث التي يولدها المستخدم. |
| [isLocked()](#isLocked--) | يشير إلى ما إذا كانت البيانات في التحكم مقفلة للتحرير. |
| [isMultiLine()](#isMultiLine--) | يشير إلى ما إذا كان التحكم يمكنه عرض أكثر من سطر نص واحد. |
| [isTransparent()](#isTransparent--) | يشير إلى ما إذا كان التحكم شفافًا. |
| [isWordWrapped()](#isWordWrapped--) | يشير إلى ما إذا كانت محتويات العنصر تُلتف تلقائيًا في نهاية السطر. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAutoSize(boolean value)](#setAutoSize-boolean-) | لوصف هذه الخاصية، يرجى الاطلاع على [isAutoSize()](../../com.aspose.diagram/activexcontrol\#isAutoSize--) |
| [setAutoTab(boolean value)](#setAutoTab-boolean-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [isAutoTab()](../../com.aspose.diagram/textboxactivexcontrol\#isAutoTab--) |
| [setAutoWordSelected(boolean value)](#setAutoWordSelected-boolean-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [isAutoWordSelected()](../../com.aspose.diagram/textboxactivexcontrol\#isAutoWordSelected--) |
| [setBackOleColor(int value)](#setBackOleColor-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--) |
| [setBorderOleColor(int value)](#setBorderOleColor-int-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getBorderOleColor()](../../com.aspose.diagram/textboxactivexcontrol\#getBorderOleColor--) |
| [setBorderStyle(int value)](#setBorderStyle-int-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getBorderStyle()](../../com.aspose.diagram/textboxactivexcontrol\#getBorderStyle--) |
| [setDragBehaviorEnabled(boolean value)](#setDragBehaviorEnabled-boolean-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [isDragBehaviorEnabled()](../../com.aspose.diagram/textboxactivexcontrol\#isDragBehaviorEnabled--) |
| [setDropButtonStyle(int value)](#setDropButtonStyle-int-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getDropButtonStyle()](../../com.aspose.diagram/textboxactivexcontrol\#getDropButtonStyle--) |
| [setEditable(boolean value)](#setEditable-boolean-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [isEditable()](../../com.aspose.diagram/textboxactivexcontrol\#isEditable--) |
| [setEnabled(boolean value)](#setEnabled-boolean-) | لوصف هذه الخاصية، يرجى الاطلاع على [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--) |
| [setEnterFieldBehavior(boolean value)](#setEnterFieldBehavior-boolean-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getEnterFieldBehavior()](../../com.aspose.diagram/textboxactivexcontrol\#getEnterFieldBehavior--) |
| [setEnterKeyBehavior(boolean value)](#setEnterKeyBehavior-boolean-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getEnterKeyBehavior()](../../com.aspose.diagram/textboxactivexcontrol\#getEnterKeyBehavior--) |
| [setForeOleColor(int value)](#setForeOleColor-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--) |
| [setHeight(double value)](#setHeight-double-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--) |
| [setHideSelection(boolean value)](#setHideSelection-boolean-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getHideSelection()](../../com.aspose.diagram/textboxactivexcontrol\#getHideSelection--) |
| [setIMEMode(int value)](#setIMEMode-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--) |
| [setIntegralHeight(boolean value)](#setIntegralHeight-boolean-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getIntegralHeight()](../../com.aspose.diagram/textboxactivexcontrol\#getIntegralHeight--) |
| [setLocked(boolean value)](#setLocked-boolean-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) |
| [setMaxLength(int value)](#setMaxLength-int-) | للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getMaxLength()](../../com.aspose.diagram/textboxactivexcontrol\#getMaxLength--) |
| [setMouseIcon(byte[] value)](#setMouseIcon-byte---) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--) |
| [setMousePointer(int value)](#setMousePointer-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--) |
| [setMultiLine(boolean value)](#setMultiLine-boolean-) | لوصف هذه الخاصية، يرجى الاطلاع على [isMultiLine()](../../com.aspose.diagram/textboxactivexcontrol\#isMultiLine--) |
| [setPasswordChar(char value)](#setPasswordChar-char-) | لوصف هذه الخاصية، يرجى الاطلاع على [getPasswordChar()](../../com.aspose.diagram/textboxactivexcontrol\#getPasswordChar--) |
| [setScrollBars(int value)](#setScrollBars-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getScrollBars()](../../com.aspose.diagram/textboxactivexcontrol\#getScrollBars--) |
| [setShowDropButtonTypeWhen(int value)](#setShowDropButtonTypeWhen-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getShowDropButtonTypeWhen()](../../com.aspose.diagram/textboxactivexcontrol\#getShowDropButtonTypeWhen--) |
| [setSpecialEffect(int value)](#setSpecialEffect-int-) | لوصف هذه الخاصية، يرجى الاطلاع على [getSpecialEffect()](../../com.aspose.diagram/textboxactivexcontrol\#getSpecialEffect--) |
| [setTabKeyBehavior(boolean value)](#setTabKeyBehavior-boolean-) | لوصف هذه الخاصية، يرجى الاطلاع على [getTabKeyBehavior()](../../com.aspose.diagram/textboxactivexcontrol\#getTabKeyBehavior--) |
| [setText(String value)](#setText-java.lang.String-) | لوصف هذه الخاصية، يرجى الاطلاع على [getText()](../../com.aspose.diagram/textboxactivexcontrol\#getText--) |
| [setTransparent(boolean value)](#setTransparent-boolean-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--) |
| [setWidth(double value)](#setWidth-double-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWidth()](../../com.aspose.diagram/activexcontrolbase\#getWidth--) |
| [setWordWrapped(boolean value)](#setWordWrapped-boolean-) | لوصف هذه الخاصية، يرجى الاطلاع على [isWordWrapped()](../../com.aspose.diagram/textboxactivexcontrol\#isWordWrapped--) |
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
### getBackOleColor() {#getBackOleColor--}
```
public int getBackOleColor()
```


لون OLE للخلفية.

**Returns:**
int
### getBorderOleColor() {#getBorderOleColor--}
```
public int getBorderOleColor()
```


لون OLE للخلفية.

**Returns:**
int
### getBorderStyle() {#getBorderStyle--}
```
public int getBorderStyle()
```


نوع الحدود المستخدمة من قبل التحكم.

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getData() {#getData--}
```
public byte[] getData()
```


البيانات الثنائية للتحكم.

**Returns:**
byte[]
### getDropButtonStyle() {#getDropButtonStyle--}
```
public int getDropButtonStyle()
```


يحدد الرمز المعروض على زر السقوط.

**Returns:**
int
### getEnterFieldBehavior() {#getEnterFieldBehavior--}
```
public boolean getEnterFieldBehavior()
```


يحدد سلوك التحديد عند دخول التحكم. True يعني أن التحديد يبقى دون تغيير منذ آخر مرة كان فيها التحكم نشطًا. False يعني أنه سيتم تحديد كل النص داخل التحكم عند الدخول إليه.

**Returns:**
boolean
### getEnterKeyBehavior() {#getEnterKeyBehavior--}
```
public boolean getEnterKeyBehavior()
```


يحدد سلوك مفتاح ENTER. true يعني أن الضغط على ENTER سيُنشئ سطرًا جديدًا. false يعني أن الضغط على ENTER سينقل التركيز إلى العنصر التالي في ترتيب التبويب.

**Returns:**
boolean
### getForeOleColor() {#getForeOleColor--}
```
public int getForeOleColor()
```


لون OLE للواجهة الأمامية. لا ينطبق على عنصر التحكم Image.

**Returns:**
int
### getHeight() {#getHeight--}
```
public double getHeight()
```


ارتفاع التحكم بوحدة النقاط.

**Returns:**
double
### getHideSelection() {#getHideSelection--}
```
public boolean getHideSelection()
```


يشير إلى ما إذا كان النص المحدد في التحكم يظهر مميزًا عندما لا يكون للتحكم تركيز.

**Returns:**
boolean
### getIMEMode() {#getIMEMode--}
```
public int getIMEMode()
```


وضع وقت التشغيل الافتراضي لمحرر طريقة الإدخال للتحكم عند استلامه للتركيز.

**Returns:**
int
### getIntegralHeight() {#getIntegralHeight--}
```
public boolean getIntegralHeight()
```


يشير إلى ما إذا كان التحكم سيعرض فقط أسطر النص الكاملة دون إظهار أي أسطر جزئية.

**Returns:**
boolean
### getMaxLength() {#getMaxLength--}
```
public int getMaxLength()
```


الحد الأقصى لعدد الأحرف

**Returns:**
int
### getMouseIcon() {#getMouseIcon--}
```
public byte[] getMouseIcon()
```


أيقونة مخصصة لعرضها كمؤشر الفأرة للتحكم.

**Returns:**
byte[]
### getMousePointer() {#getMousePointer--}
```
public int getMousePointer()
```


نوع الأيقونة المعروضة كمؤشر الفأرة للتحكم.

**Returns:**
int
### getPasswordChar() {#getPasswordChar--}
```
public char getPasswordChar()
```


حرف يُعرض بدلاً من الأحرف التي تم إدخالها.

**Returns:**
حرف
### getScrollBars() {#getScrollBars--}
```
public int getScrollBars()
```


يشير إلى ما إذا كان التحكم يحتوي على أشرطة تمرير عمودية، أشرطة تمرير أفقية، كلاهما، أو لا شيء.

**Returns:**
int
### getShowDropButtonTypeWhen() {#getShowDropButtonTypeWhen--}
```
public int getShowDropButtonTypeWhen()
```


يحدد الرمز المعروض على زر السقوط.

**Returns:**
int
### getSpecialEffect() {#getSpecialEffect--}
```
public int getSpecialEffect()
```


التأثير الخاص بالتحكم.

**Returns:**
int
### getTabKeyBehavior() {#getTabKeyBehavior--}
```
public boolean getTabKeyBehavior()
```


يشير إلى ما إذا كان مسموحًا بأحرف الجدولة في نص التحكم.

**Returns:**
boolean
### getText() {#getText--}
```
public String getText()
```


نص التحكم.

**Returns:**
java.lang.String
### getType() {#getType--}
```
public int getType()
```


يحصل على نوع التحكم ActiveX.

**Returns:**
int
### getWidth() {#getWidth--}
```
public double getWidth()
```


عرض التحكم بوحدة النقطة.

**Returns:**
double
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isAutoSize() {#isAutoSize--}
```
public boolean isAutoSize()
```


يشير إلى ما إذا كان التحكم سيعيد تحجيم نفسه تلقائيًا لعرض محتوياته بالكامل.

**Returns:**
boolean
### isAutoTab() {#isAutoTab--}
```
public boolean isAutoTab()
```


يشير إلى ما إذا كان التركيز سيتحرك تلقائيًا إلى التحكم التالي عندما يُدخل المستخدم الحد الأقصى لعدد الأحرف.

**Returns:**
boolean
### isAutoWordSelected() {#isAutoWordSelected--}
```
public boolean isAutoWordSelected()
```


يحدد الوحدة الأساسية المستخدمة لتوسيع التحديد. True يحدد أن الوحدة الأساسية هي حرف واحد. false يحدد أن الوحدة الأساسية هي كلمة كاملة.

**Returns:**
boolean
### isDragBehaviorEnabled() {#isDragBehaviorEnabled--}
```
public boolean isDragBehaviorEnabled()
```


يشير إلى ما إذا كان السحب والإفلات مفعلاً للتحكم.

**Returns:**
boolean
### isEditable() {#isEditable--}
```
public boolean isEditable()
```


يشير إلى ما إذا كان المستخدم يمكنه الكتابة في التحكم.

**Returns:**
boolean
### isEnabled() {#isEnabled--}
```
public boolean isEnabled()
```


يشير إلى ما إذا كان التحكم يمكنه استلام التركيز والاستجابة للأحداث التي يولدها المستخدم.

**Returns:**
boolean
### isLocked() {#isLocked--}
```
public boolean isLocked()
```


يشير إلى ما إذا كانت البيانات في التحكم مقفلة للتحرير.

**Returns:**
boolean
### isMultiLine() {#isMultiLine--}
```
public boolean isMultiLine()
```


يشير إلى ما إذا كان التحكم يمكنه عرض أكثر من سطر نص واحد.

**Returns:**
boolean
### isTransparent() {#isTransparent--}
```
public boolean isTransparent()
```


يشير إلى ما إذا كان التحكم شفافًا.

**Returns:**
boolean
### isWordWrapped() {#isWordWrapped--}
```
public boolean isWordWrapped()
```


يشير إلى ما إذا كانت محتويات العنصر تُلتف تلقائيًا في نهاية السطر.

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




### setAutoSize(boolean value) {#setAutoSize-boolean-}
```
public void setAutoSize(boolean value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [isAutoSize()](../../com.aspose.diagram/activexcontrol\#isAutoSize--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setAutoTab(boolean value) {#setAutoTab-boolean-}
```
public void setAutoTab(boolean value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [isAutoTab()](../../com.aspose.diagram/textboxactivexcontrol\#isAutoTab--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setAutoWordSelected(boolean value) {#setAutoWordSelected-boolean-}
```
public void setAutoWordSelected(boolean value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [isAutoWordSelected()](../../com.aspose.diagram/textboxactivexcontrol\#isAutoWordSelected--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setBackOleColor(int value) {#setBackOleColor-int-}
```
public void setBackOleColor(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setBorderOleColor(int value) {#setBorderOleColor-int-}
```
public void setBorderOleColor(int value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getBorderOleColor()](../../com.aspose.diagram/textboxactivexcontrol\#getBorderOleColor--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setBorderStyle(int value) {#setBorderStyle-int-}
```
public void setBorderStyle(int value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getBorderStyle()](../../com.aspose.diagram/textboxactivexcontrol\#getBorderStyle--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setDragBehaviorEnabled(boolean value) {#setDragBehaviorEnabled-boolean-}
```
public void setDragBehaviorEnabled(boolean value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [isDragBehaviorEnabled()](../../com.aspose.diagram/textboxactivexcontrol\#isDragBehaviorEnabled--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setDropButtonStyle(int value) {#setDropButtonStyle-int-}
```
public void setDropButtonStyle(int value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getDropButtonStyle()](../../com.aspose.diagram/textboxactivexcontrol\#getDropButtonStyle--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setEditable(boolean value) {#setEditable-boolean-}
```
public void setEditable(boolean value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [isEditable()](../../com.aspose.diagram/textboxactivexcontrol\#isEditable--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setEnabled(boolean value) {#setEnabled-boolean-}
```
public void setEnabled(boolean value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setEnterFieldBehavior(boolean value) {#setEnterFieldBehavior-boolean-}
```
public void setEnterFieldBehavior(boolean value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getEnterFieldBehavior()](../../com.aspose.diagram/textboxactivexcontrol\#getEnterFieldBehavior--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setEnterKeyBehavior(boolean value) {#setEnterKeyBehavior-boolean-}
```
public void setEnterKeyBehavior(boolean value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getEnterKeyBehavior()](../../com.aspose.diagram/textboxactivexcontrol\#getEnterKeyBehavior--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setForeOleColor(int value) {#setForeOleColor-int-}
```
public void setForeOleColor(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setHeight(double value) {#setHeight-double-}
```
public void setHeight(double value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setHideSelection(boolean value) {#setHideSelection-boolean-}
```
public void setHideSelection(boolean value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getHideSelection()](../../com.aspose.diagram/textboxactivexcontrol\#getHideSelection--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setIMEMode(int value) {#setIMEMode-int-}
```
public void setIMEMode(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setIntegralHeight(boolean value) {#setIntegralHeight-boolean-}
```
public void setIntegralHeight(boolean value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getIntegralHeight()](../../com.aspose.diagram/textboxactivexcontrol\#getIntegralHeight--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setLocked(boolean value) {#setLocked-boolean-}
```
public void setLocked(boolean value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setMaxLength(int value) {#setMaxLength-int-}
```
public void setMaxLength(int value)
```


للتعرف على وصف هذه الخاصية، يرجى الاطلاع على [getMaxLength()](../../com.aspose.diagram/textboxactivexcontrol\#getMaxLength--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setMouseIcon(byte[] value) {#setMouseIcon-byte---}
```
public void setMouseIcon(byte[] value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | byte[] |  |

### setMousePointer(int value) {#setMousePointer-int-}
```
public void setMousePointer(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setMultiLine(boolean value) {#setMultiLine-boolean-}
```
public void setMultiLine(boolean value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [isMultiLine()](../../com.aspose.diagram/textboxactivexcontrol\#isMultiLine--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setPasswordChar(char value) {#setPasswordChar-char-}
```
public void setPasswordChar(char value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getPasswordChar()](../../com.aspose.diagram/textboxactivexcontrol\#getPasswordChar--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | حرف |  |

### setScrollBars(int value) {#setScrollBars-int-}
```
public void setScrollBars(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getScrollBars()](../../com.aspose.diagram/textboxactivexcontrol\#getScrollBars--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setShowDropButtonTypeWhen(int value) {#setShowDropButtonTypeWhen-int-}
```
public void setShowDropButtonTypeWhen(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getShowDropButtonTypeWhen()](../../com.aspose.diagram/textboxactivexcontrol\#getShowDropButtonTypeWhen--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setSpecialEffect(int value) {#setSpecialEffect-int-}
```
public void setSpecialEffect(int value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getSpecialEffect()](../../com.aspose.diagram/textboxactivexcontrol\#getSpecialEffect--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

### setTabKeyBehavior(boolean value) {#setTabKeyBehavior-boolean-}
```
public void setTabKeyBehavior(boolean value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getTabKeyBehavior()](../../com.aspose.diagram/textboxactivexcontrol\#getTabKeyBehavior--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setText(String value) {#setText-java.lang.String-}
```
public void setText(String value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [getText()](../../com.aspose.diagram/textboxactivexcontrol\#getText--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### setTransparent(boolean value) {#setTransparent-boolean-}
```
public void setTransparent(boolean value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

### setWidth(double value) {#setWidth-double-}
```
public void setWidth(double value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getWidth()](../../com.aspose.diagram/activexcontrolbase\#getWidth--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | double |  |

### setWordWrapped(boolean value) {#setWordWrapped-boolean-}
```
public void setWordWrapped(boolean value)
```


لوصف هذه الخاصية، يرجى الاطلاع على [isWordWrapped()](../../com.aspose.diagram/textboxactivexcontrol\#isWordWrapped--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | boolean |  |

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

