---
title: "VbaProject"
second_title: "Aspose.Diagram voor Java API-referentie"
description: "Stelt het VBA-project voor."
type: docs
weight: 457
url: /nl/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

Stelt het VBA-project voor.
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | Haalt alle [VbaModule](../../com.aspose.diagram/vbamodule) objecten. |
| [getName()](#getName--) | de naam van het VBA-project. |
| [getReferences()](#getReferences--) | Haalt alle verwijzingen van het VBA-project op. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | Geeft aan of dit VBA-project beschermd is. |
| [isSigned()](#isSigned--) | Geeft aan of VBA-code ondertekend is of niet. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | Beschermt of maakt dit VBA-project onbeschermd. |
| [setName(String value)](#setName-java.lang.String-) | Voor de beschrijving van deze eigenschap, zie [getName()](../../com.aspose.diagram/vbaproject\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | Onderteken dit VBA-project met een DigitalSignature |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | Valideert beschermingswachtwoord. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Beschrijving |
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


Haalt alle [VbaModule](../../com.aspose.diagram/vbamodule) objecten.

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


de naam van het VBA-project.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


Haalt alle verwijzingen van het VBA-project op.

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


Geeft aan of dit VBA-project beschermd is.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Geeft aan of VBA-code ondertekend is of niet.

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


Beschermt of maakt dit VBA-project onbeschermd. Als islockedForViewing true is, mag het wachtwoord niet null zijn.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| islockedForViewing | boolean | geeft aan of het project vergrendelt voor weergave. |
| wachtwoord | java.lang.String | Als de waarde null is, maakt dit VBA-project onbeschermd, anders beschermt het VBA-project. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Voor de beschrijving van deze eigenschap, zie [getName()](../../com.aspose.diagram/vbaproject\#getName--)

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


Onderteken dit VBA-project met een DigitalSignature

**Parameters:**
| Parameter | Type | Beschrijving |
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


Valideert beschermingswachtwoord.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| wachtwoord | java.lang.String | het wachtwoord |

**Returns:**
boolean - Of het wachtwoord het beschermingswachtwoord van dit VBA-project is
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

