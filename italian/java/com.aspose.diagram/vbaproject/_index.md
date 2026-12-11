---
title: "VbaProject"
second_title: "Aspose.Diagram per Java Riferimento API"
description: "Rappresenta il progetto VBA."
type: docs
weight: 457
url: /it/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

Rappresenta il progetto VBA.
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | Ottiene tutti gli oggetti [VbaModule](../../com.aspose.diagram/vbamodule). |
| [getName()](#getName--) | il nome del progetto VBA. |
| [getReferences()](#getReferences--) | Ottiene tutti i riferimenti del progetto VBA. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | Indica se questo progetto VBA è protetto. |
| [isSigned()](#isSigned--) | Indica se il codice VBA è firmato o meno. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | Protegge o rimuove la protezione di questo progetto VBA. |
| [setName(String value)](#setName-java.lang.String-) | Per la descrizione di questa proprietà, vedere [getName()](../../com.aspose.diagram/vbaproject\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | Firma questo progetto VBA con una DigitalSignature |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | Convalida la password di protezione. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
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


Ottiene tutti gli oggetti [VbaModule](../../com.aspose.diagram/vbamodule).

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


il nome del progetto VBA.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


Ottiene tutti i riferimenti del progetto VBA.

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


Indica se questo progetto VBA è protetto.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Indica se il codice VBA è firmato o meno.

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


Protegge o rimuove la protezione di questo progetto VBA. Se islockedForViewing è true, la password non può essere null.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| islockedForViewing | boolean | indica se blocca il progetto per la visualizzazione. |
| password | java.lang.String | Se il valore è null, rimuove la protezione di questo progetto VBA, altrimenti protegge questo progetto VBA. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Per la descrizione di questa proprietà, vedere [getName()](../../com.aspose.diagram/vbaproject\#getName--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


Firma questo progetto VBA con una DigitalSignature

**Parameters:**
| Parametro | Tipo | Descrizione |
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


Convalida la password di protezione.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| password | java.lang.String | la password |

**Returns:**
boolean - Se la password è la password di protezione di questo progetto VBA
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

