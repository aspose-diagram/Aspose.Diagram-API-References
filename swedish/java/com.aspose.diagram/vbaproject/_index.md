---
title: "VbaProject"
second_title: "Aspose.Diagram för Java API-referens"
description: "Representerar VBA-projektet."
type: docs
weight: 457
url: /sv/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

Representerar VBA-projektet.
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | Hämtar alla [VbaModule](../../com.aspose.diagram/vbamodule) objekt. |
| [getName()](#getName--) | namnet på VBA-projektet. |
| [getReferences()](#getReferences--) | Hämtar alla referenser till VBA-projektet. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | Anger om detta VBA-projekt är skyddat. |
| [isSigned()](#isSigned--) | Anger om VBA-kod är signerad eller inte. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | Skyddar eller avskyddar detta VBA-projekt. |
| [setName(String value)](#setName-java.lang.String-) | För beskrivningen av denna egenskap, se [getName()](../../com.aspose.diagram/vbaproject\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | Signera detta VBA-projekt med en DigitalSignature |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | Validerar skyddslösenord. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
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


Hämtar alla [VbaModule](../../com.aspose.diagram/vbamodule) objekt.

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


namnet på VBA-projektet.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


Hämtar alla referenser till VBA-projektet.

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


Anger om detta VBA-projekt är skyddat.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Anger om VBA-kod är signerad eller inte.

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


Skyddar eller avskyddar detta VBA-projekt. Om islockedForViewing är sant, får lösenordet inte vara null.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| islockedForViewing | boolean | anger om låser projektet för visning. |
| lösenord | java.lang.String | Om värdet är null avskyddar detta VBA-projekt, annars skyddar detta VBA-projekt. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


För beskrivningen av denna egenskap, se [getName()](../../com.aspose.diagram/vbaproject\#getName--)

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


Signera detta VBA-projekt med en DigitalSignature

**Parameters:**
| Parameter | Typ | Beskrivning |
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


Validerar skyddslösenord.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| lösenord | java.lang.String | lösenordet |

**Returns:**
boolesk - Om lösenordet är skyddslösenordet för detta VBA-projekt
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

