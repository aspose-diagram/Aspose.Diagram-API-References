---
title: "Issue"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Belgedeki tek bir doğrulama sorununu temsil eder."
type: docs
weight: 218
url: /tr/java/com.aspose.diagram/issue/
---

**Inheritance:**
java.lang.Object
```
public class Issue
```

Belgedeki tek bir doğrulama sorununu temsil eder.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [Issue()](#Issue--) | Yapıcı |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getID()](#getID--) | Doğrulama sorununun benzersiz tanımlayıcısını belirtir. |
| [getIgnored()](#getIgnored--) | Doğrulama sorununun şu anda göz ardı edilip edilmediğini belirtir. |
| [getIssueTarget()](#getIssueTarget--) | Üst doğrulama sorununun hedefine bağlı olarak, üst doğrulama sorununun ilişkili olduğu sayfayı veya hem sayfayı hem de şekli belirtir. |
| [getRuleInfo()](#getRuleInfo--) | Üst doğrulama sorununun ilgili olduğu doğrulama kuralı hakkında bilgi belirtir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setID(long value)](#setID-long-) | Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/issue\#getID--) adresine bakın. |
| [setIgnored(int value)](#setIgnored-int-) | Bu özelliğin açıklaması için lütfen [getIgnored()](../../com.aspose.diagram/issue\#getIgnored--) adresine bakın. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Issue() {#Issue--}
```
public Issue()
```


Yapıcı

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
### getID() {#getID--}
```
public long getID()
```


Doğrulama sorununun benzersiz tanımlayıcısını belirtir.

**Returns:**
long
### getIgnored() {#getIgnored--}
```
public int getIgnored()
```


Doğrulama sorununun şu anda göz ardı edilip edilmediğini belirtir. Varsayılan değer False'tur.

**Returns:**
int
### getIssueTarget() {#getIssueTarget--}
```
public IssueTarget getIssueTarget()
```


Üst doğrulama sorununun hedefine bağlı olarak, üst doğrulama sorunu ile ilişkili olan sayfayı ya da hem sayfayı hem de şekli belirtir. Eğer üst doğrulama sorununun hedefi bir belge ise, IssueTarget ne bir sayfa ne de bir şekil belirtir.

**Returns:**
[IssueTarget](../../com.aspose.diagram/issuetarget)
### getRuleInfo() {#getRuleInfo--}
```
public RuleInfo getRuleInfo()
```


Üst doğrulama sorununun ilgili olduğu doğrulama kuralı hakkında bilgi belirtir.

**Returns:**
[RuleInfo](../../com.aspose.diagram/ruleinfo)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Bu özelliğin açıklaması için lütfen [getID()](../../com.aspose.diagram/issue\#getID--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | long |  |

### setIgnored(int value) {#setIgnored-int-}
```
public void setIgnored(int value)
```


Bu özelliğin açıklaması için lütfen [getIgnored()](../../com.aspose.diagram/issue\#getIgnored--) adresine bakın.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

