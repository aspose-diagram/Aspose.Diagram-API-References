---
title: "VbaProject"
second_title: "Aspose.Diagram for Java API Reference"
description: "Представляет проект VBA."
type: docs
weight: 457
url: /ru/java/com.aspose.diagram/vbaproject/
---

**Inheritance:**
java.lang.Object
```
public class VbaProject
```

Представляет проект VBA.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getModules()](#getModules--) | Получает все объекты [VbaModule](../../com.aspose.diagram/vbamodule). |
| [getName()](#getName--) | Имя VBA‑проекта. |
| [getReferences()](#getReferences--) | Получает все ссылки VBA‑проекта. |
| [hashCode()](#hashCode--) |  |
| [isProtected()](#isProtected--) | Указывает, защищён ли этот VBA‑проект. |
| [isSigned()](#isSigned--) | Указывает, подписан ли VBA‑код или нет. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [protect(boolean islockedForViewing, String password)](#protect-boolean-java.lang.String-) | Защищает или снимает защиту с этого VBA‑проекта. |
| [setName(String value)](#setName-java.lang.String-) | Для описания этого свойства, пожалуйста, см. [getName()](../../com.aspose.diagram/vbaproject\#getName--) |
| [sign(DigitalSignature digitalSignature)](#sign-com.aspose.diagram.DigitalSignature-) | Подпишите этот VBA‑проект с помощью DigitalSignature |
| [toString()](#toString--) |  |
| [validatePassword(String password)](#validatePassword-java.lang.String-) | Проверяет пароль защиты. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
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


Получает все объекты [VbaModule](../../com.aspose.diagram/vbamodule).

**Returns:**
[VbaModuleCollection](../../com.aspose.diagram/vbamodulecollection)
### getName() {#getName--}
```
public String getName()
```


Имя VBA‑проекта.

**Returns:**
java.lang.String
### getReferences() {#getReferences--}
```
public VbaProjectReferenceCollection getReferences()
```


Получает все ссылки VBA‑проекта.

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


Указывает, защищён ли этот VBA‑проект.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Указывает, подписан ли VBA‑код или нет.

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


Защищает или снимает защиту с этого VBA‑проекта. Если islockedForViewing равно true, пароль не может быть null.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| islockedForViewing | boolean | Указывает, блокирует ли проект для просмотра. |
| пароль | java.lang.String | Если значение равно null, снимает защиту с этого VBA‑проекта, иначе защищает этот VBA‑проект. |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Для описания этого свойства, пожалуйста, см. [getName()](../../com.aspose.diagram/vbaproject\#getName--)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### sign(DigitalSignature digitalSignature) {#sign-com.aspose.diagram.DigitalSignature-}
```
public void sign(DigitalSignature digitalSignature)
```


Подпишите этот VBA‑проект с помощью DigitalSignature

**Parameters:**
| Параметр | Тип | Описание |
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


Проверяет пароль защиты.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| пароль | java.lang.String | пароль |

**Returns:**
boolean - Является ли пароль паролем защиты этого VBA‑проекта
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

