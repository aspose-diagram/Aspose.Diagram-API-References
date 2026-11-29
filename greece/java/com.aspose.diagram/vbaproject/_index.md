---
title: "VbaProject"
second_title: "Aspose.Diagram για Java API Reference"
description: "Αναπαριστά το έργο VBA."
type: docs
weight: 457
url: /el/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

Αναπαριστά το έργο VBA.
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | Λαμβάνει όλα τα [VbaModule](../../com.aspose.diagram/vbamodule) αντικείμενα. |
| [getName()](#getName--) | το όνομα του έργου VBA. |
| [getReferences()](#getReferences--) | Λαμβάνει όλες τις αναφορές του έργου VBA. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | Δείχνει εάν αυτό το έργο VBA είναι προστατευμένο. |
| [isSigned()](#isSigned--) | Δείχνει εάν ο κώδικας VBA είναι υπογεγραμμένος ή όχι. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | Προστατεύει ή αφαιρεί την προστασία αυτού του έργου VBA. |
| [setName(String value)](#setName-java.lang.String-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getName()](../../com.aspose.diagram/vbaproject\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | Υπογράψτε αυτό το έργο VBA με μια DigitalSignature |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | Επικυρώνει τον κωδικό προστασίας. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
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


Λαμβάνει όλα τα [VbaModule](../../com.aspose.diagram/vbamodule) αντικείμενα.

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


το όνομα του έργου VBA.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


Λαμβάνει όλες τις αναφορές του έργου VBA.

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


Δείχνει εάν αυτό το έργο VBA είναι προστατευμένο.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Δείχνει εάν ο κώδικας VBA είναι υπογεγραμμένος ή όχι.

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


Προστατεύει ή αφαιρεί την προστασία αυτού του έργου VBA. Εάν το islockedForViewing είναι αληθές, ο κωδικός δεν μπορεί να είναι null.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| islockedForViewing | boolean | Δείχνει εάν κλειδώνει το έργο για προβολή. |
| password | java.lang.String | Εάν η τιμή είναι null, αφαιρεί την προστασία αυτού του έργου VBA, διαφορετικά προστατεύει αυτό το έργο VBA. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getName()](../../com.aspose.diagram/vbaproject\#getName--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


Υπογράψτε αυτό το έργο VBA με μια DigitalSignature

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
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


Επικυρώνει τον κωδικό προστασίας.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| password | java.lang.String | ο κωδικός |

**Returns:**
boolean - Είτε ο κωδικός είναι ο κωδικός προστασίας αυτού του έργου VBA
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

