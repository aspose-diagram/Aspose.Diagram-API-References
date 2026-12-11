---
title: "VbaProject"
second_title: "Aspose.Diagram para Java API Reference"
description: "Representa el proyecto VBA."
type: docs
weight: 457
url: /es/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

Representa el proyecto VBA.
## Métodos

| Método | Descripción |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | Obtiene todos los objetos [VbaModule](../../com.aspose.diagram/vbamodule). |
| [getName()](#getName--) | el nombre del proyecto VBA. |
| [getReferences()](#getReferences--) | Obtiene todas las referencias del proyecto VBA. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | Indica si este proyecto VBA está protegido. |
| [isSigned()](#isSigned--) | Indica si VBAcode está firmado o no. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | Protege o desprotege este proyecto VBA. |
| [setName(String value)](#setName-java.lang.String-) | Para la descripción de esta propiedad, consulte [getName()](../../com.aspose.diagram/vbaproject\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | Firme este proyecto VBA con una DigitalSignature |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | Valida la contraseña de protección. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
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


Obtiene todos los objetos [VbaModule](../../com.aspose.diagram/vbamodule).

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


el nombre del proyecto VBA.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


Obtiene todas las referencias del proyecto VBA.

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


Indica si este proyecto VBA está protegido.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Indica si VBAcode está firmado o no.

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


Protege o desprotege este proyecto VBA. Si islockedForViewing es verdadero, la contraseña no puede ser nula.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| islockedForViewing | boolean | indica si bloquea el proyecto para visualización. |
| password | java.lang.String | Si el valor es nulo, desprotege este proyecto VBA; de lo contrario, protege este proyecto VBA. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Para la descripción de esta propiedad, consulte [getName()](../../com.aspose.diagram/vbaproject\#getName--)

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


Firme este proyecto VBA con una DigitalSignature

**Parameters:**
| Parámetro | Tipo | Descripción |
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


Valida la contraseña de protección.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| password | java.lang.String | la contraseña |

**Returns:**
boolean - Indica si password es la contraseña de protección de este proyecto VBA
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

