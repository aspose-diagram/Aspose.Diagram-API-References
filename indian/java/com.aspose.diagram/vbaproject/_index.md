---
title: "VbaProject"
second_title: "Aspose.Diagram for Java API Reference"
description: "VBA प्रोजेक्ट का प्रतिनिधित्व करता है।"
type: docs
weight: 457
url: /hi/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

VBA प्रोजेक्ट का प्रतिनिधित्व करता है।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | सभी [VbaModule](../../com.aspose.diagram/vbamodule) वस्तुओं को प्राप्त करता है। |
| [getName()](#getName--) | VBA प्रोजेक्ट का नाम। |
| [getReferences()](#getReferences--) | VBA प्रोजेक्ट के सभी संदर्भों को प्राप्त करता है। |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | यह दर्शाता है कि यह VBA प्रोजेक्ट संरक्षित है या नहीं। |
| [isSigned()](#isSigned--) | यह दर्शाता है कि VBAcode पर हस्ताक्षर किया गया है या नहीं। |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | इस VBA प्रोजेक्ट को सुरक्षित या असुरक्षित करता है। |
| [setName(String value)](#setName-java.lang.String-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getName()](../../com.aspose.diagram/vbaproject\\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | DigitalSignature द्वारा इस VBA प्रोजेक्ट पर हस्ताक्षर करें |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | सुरक्षा पासवर्ड को मान्य करता है। |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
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


सभी [VbaModule](../../com.aspose.diagram/vbamodule) वस्तुओं को प्राप्त करता है।

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


VBA प्रोजेक्ट का नाम।

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


VBA प्रोजेक्ट के सभी संदर्भों को प्राप्त करता है।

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


यह दर्शाता है कि यह VBA प्रोजेक्ट संरक्षित है या नहीं।

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


यह दर्शाता है कि VBAcode पर हस्ताक्षर किया गया है या नहीं।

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


इस VBA प्रोजेक्ट को सुरक्षित या असुरक्षित करता है। यदि islockedForViewing सत्य है, तो पासवर्ड शून्य नहीं हो सकता।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| islockedForViewing | boolean | यह दर्शाता है कि प्रोजेक्ट को देखने के लिए लॉक किया गया है या नहीं। |
| पासवर्ड | java.lang.String | यदि मान शून्य है, तो इस VBA प्रोजेक्ट को असुरक्षित करता है, अन्यथा इस VBA प्रोजेक्ट को सुरक्षित करता है। |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getName()](../../com.aspose.diagram/vbaproject\\#getName--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


DigitalSignature द्वारा इस VBA प्रोजेक्ट पर हस्ताक्षर करें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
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


सुरक्षा पासवर्ड को मान्य करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पासवर्ड | java.lang.String | पासवर्ड |

**Returns:**
बूलियन - क्या पासवर्ड इस VBA प्रोजेक्ट का सुरक्षा पासवर्ड है
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

