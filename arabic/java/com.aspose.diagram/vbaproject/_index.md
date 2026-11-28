---
title: "VbaProject"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يمثل مشروع VBA."
type: docs
weight: 457
url: /ar/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

يمثل مشروع VBA.
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | يحصل على جميع كائنات [VbaModule](../../com.aspose.diagram/vbamodule). |
| [getName()](#getName--) | اسم مشروع VBA. |
| [getReferences()](#getReferences--) | يحصل على جميع مراجع مشروع VBA. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | يشير إلى ما إذا كان مشروع VBA هذا محميًا. |
| [isSigned()](#isSigned--) | يشير إلى ما إذا كان VBAcode موقّعًا أم لا. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | يحمي أو يلغي حماية هذا مشروع VBA. |
| [setName(String value)](#setName-java.lang.String-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getName()](../../com.aspose.diagram/vbaproject\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | وقّع هذا مشروع VBA باستخدام DigitalSignature |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | يتحقق من صحة كلمة مرور الحماية. |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getModules() {#getModules--}
```
public VbaModuleCollection getModules()
```


يحصل على جميع كائنات [VbaModule](../../com.aspose.diagram/vbamodule).

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


اسم مشروع VBA.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


يحصل على جميع مراجع مشروع VBA.

**Returns:**
[VbaProjectReferenceCollection](../../com.aspose.diagram/vbaprojectreferencecollection)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isProtected() {#isProtected--}
```
public boolean isProtected()
```


يشير إلى ما إذا كان مشروع VBA هذا محميًا.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


يشير إلى ما إذا كان VBAcode موقّعًا أم لا.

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




### protect(boolean islockedForViewing, String password) {#protect-boolean-java.lang.String-}
```
public void protect(boolean islockedForViewing, String password)
```


يحمي أو يلغي حماية هذا مشروع VBA. إذا كان islockedForViewing صحيحًا، لا يمكن أن تكون كلمة المرور فارغة.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| islockedForViewing | boolean | يشير إلى ما إذا كان يقفل المشروع للعرض. |
| كلمة المرور | java.lang.String | إذا كانت القيمة فارغة، يلغي حماية هذا مشروع VBA، وإلا يحمي هذا مشروع VBA. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getName()](../../com.aspose.diagram/vbaproject\#getName--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


وقّع هذا مشروع VBA باستخدام DigitalSignature

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| digitalSignature | [DigitalSignature](../../com.aspose.diagram/digitalsignature) | DigitalSignature |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### validatePassword(String password) {#validatePassword-java.lang.String-}
```
public boolean validatePassword(String password)
```


يتحقق من صحة كلمة مرور الحماية.

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| كلمة المرور | java.lang.String | كلمة المرور |

**Returns:**
boolean - ما إذا كانت كلمة المرور هي كلمة مرور الحماية لهذا مشروع VBA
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

