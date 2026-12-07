---
title: "VbaProject"
second_title: "Aspose.Diagram for Java API-Referenz"
description: "Stellt das VBA-Projekt dar."
type: docs
weight: 457
url: /de/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

Stellt das VBA-Projekt dar.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | Liefert alle [VbaModule](../../com.aspose.diagram/vbamodule) Objekte. |
| [getName()](#getName--) | der Name des VBA-Projekts. |
| [getReferences()](#getReferences--) | Liefert alle Verweise des VBA-Projekts. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | Gibt an, ob dieses VBA-Projekt geschützt ist. |
| [isSigned()](#isSigned--) | Gibt an, ob VBAcode signiert ist oder nicht. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | Schützt oder hebt den Schutz dieses VBA-Projekts auf. |
| [setName(String value)](#setName-java.lang.String-) | Für die Beschreibung dieser Eigenschaft siehe bitte [getName()](../../com.aspose.diagram/vbaproject\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | Signiere dieses VBA-Projekt mit einer DigitalSignature |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | Validiert das Schutzkennwort. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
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


Liefert alle [VbaModule](../../com.aspose.diagram/vbamodule) Objekte.

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


der Name des VBA-Projekts.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


Liefert alle Verweise des VBA-Projekts.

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


Gibt an, ob dieses VBA-Projekt geschützt ist.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Gibt an, ob VBAcode signiert ist oder nicht.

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


Schützt oder hebt den Schutz dieses VBA-Projekts auf. Wenn islockedForViewing true ist, darf das Passwort nicht null sein.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| islockedForViewing | boolean | gibt an, ob das Projekt für die Ansicht gesperrt ist. |
| password | java.lang.String | Wenn der Wert null ist, wird der Schutz dieses VBA-Projekts aufgehoben, andernfalls wird dieses VBA-Projekt geschützt. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Für die Beschreibung dieser Eigenschaft siehe bitte [getName()](../../com.aspose.diagram/vbaproject\#getName--)

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


Signiere dieses VBA-Projekt mit einer DigitalSignature

**Parameters:**
| Parameter | Typ | Beschreibung |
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


Validiert das Schutzkennwort.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| password | java.lang.String | das Passwort |

**Returns:**
boolean - Gibt an, ob das Passwort das Schutzpasswort dieses VBA-Projekts ist
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

