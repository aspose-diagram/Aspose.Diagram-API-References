---
title: "VbaProject"
second_title: "Aspose.Diagram for Java API Referansı"
description: "VBA projesini temsil eder"
type: docs
weight: 457
url: /tr/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

VBA projesini temsil eder
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | Tüm [VbaModule](../../com.aspose.diagram/vbamodule) nesnelerini alır. |
| [getName()](#getName--) | VBA projesinin adı. |
| [getReferences()](#getReferences--) | VBA projesinin tüm referanslarını alır. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | Bu VBA projesinin korumalı olup olmadığını gösterir. |
| [isSigned()](#isSigned--) | VBAcode'un imzalı olup olmadığını gösterir. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | Bu VBA projesini korur veya korumasını kaldırır. |
| [setName(String value)](#setName-java.lang.String-) | Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/vbaproject\#getName--) adresine bakın. |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | Bu VBA projesini bir DigitalSignature ile imzalayın. |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | Koruma şifresini doğrular. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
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


Tüm [VbaModule](../../com.aspose.diagram/vbamodule) nesnelerini alır.

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


VBA projesinin adı.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


VBA projesinin tüm referanslarını alır.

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


Bu VBA projesinin korumalı olup olmadığını gösterir.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


VBAcode'un imzalı olup olmadığını gösterir.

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


Bu VBA projesini korur veya korumasını kaldırır. islockedForViewing doğru ise, şifre null olamaz.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| islockedForViewing | boolean | Projenin görüntüleme için kilitlenip kilitlenmediğini gösterir. |
| şifre | java.lang.String | Değer null ise, bu VBA projesinin korumasını kaldırır, aksi takdirde bu VBA projesini korur. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Bu özelliğin açıklaması için lütfen [getName()](../../com.aspose.diagram/vbaproject\#getName--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


Bu VBA projesini bir DigitalSignature ile imzalayın.

**Parameters:**
| Parametre | Tür | Açıklama |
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


Koruma şifresini doğrular.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| şifre | java.lang.String | şifre |

**Returns:**
boolean - Şifrenin bu VBA projesinin koruma şifresi olup olmadığını gösterir
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

