---
title: "VbaProject"
second_title: "Aspose.Diagram untuk Java API Reference"
description: "Mewakili proyek VBA."
type: docs
weight: 457
url: /id/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

Mewakili proyek VBA.
## Metode

| Metode | Deskripsi |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | Mendapatkan semua objek [VbaModule](../../com.aspose.diagram/vbamodule). |
| [getName()](#getName--) | nama proyek VBA. |
| [getReferences()](#getReferences--) | Mendapatkan semua referensi proyek VBA. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | Menunjukkan apakah proyek VBA ini dilindungi. |
| [isSigned()](#isSigned--) | Menunjukkan apakah VBAcode ditandatangani atau tidak. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | Melindungi atau membuka perlindungan proyek VBA ini. |
| [setName(String value)](#setName-java.lang.String-) | Untuk deskripsi properti ini, silakan lihat [getName()](../../com.aspose.diagram/vbaproject\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | Tandatangani proyek VBA ini dengan DigitalSignature |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | Memvalidasi kata sandi perlindungan. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Tipe | Deskripsi |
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


Mendapatkan semua objek [VbaModule](../../com.aspose.diagram/vbamodule).

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


nama proyek VBA.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


Mendapatkan semua referensi proyek VBA.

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


Menunjukkan apakah proyek VBA ini dilindungi.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Menunjukkan apakah VBAcode ditandatangani atau tidak.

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


Melindungi atau membuka perlindungan proyek VBA ini. Jika islockedForViewing bernilai true, kata sandi tidak boleh null.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| islockedForViewing | boolean | menunjukkan apakah mengunci proyek untuk tampilan. |
| password | java.lang.String | Jika nilai null, membuka perlindungan proyek VBA ini, jika tidak melindungi proyek VBA ini. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Untuk deskripsi properti ini, silakan lihat [getName()](../../com.aspose.diagram/vbaproject\#getName--)

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


Tandatangani proyek VBA ini dengan DigitalSignature

**Parameters:**
| Parameter | Tipe | Deskripsi |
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


Memvalidasi kata sandi perlindungan.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| password | java.lang.String | kata sandi |

**Returns:**
boolean - Apakah kata sandi adalah kata sandi perlindungan proyek VBA ini
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

