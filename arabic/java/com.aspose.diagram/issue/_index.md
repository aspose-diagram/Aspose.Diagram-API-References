---
title: "Issue"
second_title: "مرجع Aspose.Diagram لـ Java API"
description: "يمثل مشكلة تحقق واحدة في المستند."
type: docs
weight: 218
url: /ar/java/com.aspose.diagram/issue/
---

**Inheritance:**
java.lang.Object
```
public class Issue
```

يمثل مشكلة تحقق واحدة في المستند.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Issue()](#Issue--) | المُنشئ |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getID()](#getID--) | يحدد المعرف الفريد لمشكلة التحقق. |
| [getIgnored()](#getIgnored--) | يحدد ما إذا كانت مشكلة التحقق مُهملة حاليًا. |
| [getIssueTarget()](#getIssueTarget--) | اعتمادًا على هدف مشكلة التحقق الأصلية، يحدد إما الصفحة، أو كلًا من الصفحة والشكل، المرتبطين بمشكلة التحقق الأصلية. |
| [getRuleInfo()](#getRuleInfo--) | يحدد معلومات حول قاعدة التحقق التي تتعلق بمسألة التحقق الأصلية. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setID(long value)](#setID-long-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/issue\#getID--) |
| [setIgnored(int value)](#setIgnored-int-) | للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIgnored()](../../com.aspose.diagram/issue\#getIgnored--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Issue() {#Issue--}
```
public Issue()
```


المُنشئ

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| معامل | النوع | الوصف |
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


يحدد المعرف الفريد لمشكلة التحقق.

**Returns:**
long
### getIgnored() {#getIgnored--}
```
public int getIgnored()
```


يحدد ما إذا كانت مشكلة التحقق مُهملة حاليًا. القيمة الافتراضية هي False.

**Returns:**
int
### getIssueTarget() {#getIssueTarget--}
```
public IssueTarget getIssueTarget()
```


اعتمادًا على هدف مشكلة التحقق الأصلية، يتم تحديد إما الصفحة أو كلًا من الصفحة والشكل المرتبط بمشكلة التحقق الأصلية. إذا كان هدف مشكلة التحقق الأصلية هو مستند، فإن IssueTarget لا يحدد ولا صفحة ولا شكل.

**Returns:**
[IssueTarget](../../com.aspose.diagram/issuetarget)
### getRuleInfo() {#getRuleInfo--}
```
public RuleInfo getRuleInfo()
```


يحدد معلومات حول قاعدة التحقق التي تتعلق بمسألة التحقق الأصلية.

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


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getID()](../../com.aspose.diagram/issue\#getID--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | long |  |

### setIgnored(int value) {#setIgnored-int-}
```
public void setIgnored(int value)
```


للحصول على وصف هذه الخاصية، يرجى الاطلاع على [getIgnored()](../../com.aspose.diagram/issue\#getIgnored--)

**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| القيمة | int |  |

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
| معامل | النوع | الوصف |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| معامل | النوع | الوصف |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

