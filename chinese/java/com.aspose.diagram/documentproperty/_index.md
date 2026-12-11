---
title: "DocumentProperty"
second_title: "Aspose.Diagram for Java API Reference"
description: "表示自定义或内置的文档属性。"
type: docs
weight: 134
url: /zh/java/com.aspose.diagram/documentproperty/
---

**Inheritance:**
java.lang.Object
```
public class DocumentProperty
```

表示自定义或内置的文档属性。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getName()](#getName--) | 返回属性的名称。 |
| [getSource()](#getSource--) | 链接的内容源。 |
| [getValue()](#getValue--) | 属性的值。 |
| [hashCode()](#hashCode--) |  |
| [isGeneratedName()](#isGeneratedName--) | 如果此属性在 OLE2 存储中没有名称，并且仅为公共 API 生成了唯一名称，则返回 true。 |
| [isLinkedToContent()](#isLinkedToContent--) | 指示此属性是否链接到内容 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setValue(Object value)](#setValue-java.lang.Object-) | 有关此属性的描述，请参阅 [getValue()](../../com.aspose.diagram/documentproperty\#getValue--) |
| [toBool()](#toBool--) | 返回属性值，类型为 bool。 |
| [toDateTime()](#toDateTime--) | 返回属性值，类型为本地时区的 DateTime。 |
| [toDouble()](#toDouble--) | 返回属性值，类型为 double。 |
| [toInt()](#toInt--) | 返回属性值，类型为 integer。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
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
### getName() {#getName--}
```
public String getName()
```


返回属性的名称。

**Returns:**
java.lang.String
### getSource() {#getSource--}
```
public String getSource()
```


链接的内容源。

**Returns:**
java.lang.String
### getValue() {#getValue--}
```
public Object getValue()
```


属性的值。

**Returns:**
java.lang.Object
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isGeneratedName() {#isGeneratedName--}
```
public boolean isGeneratedName()
```


如果此属性在 OLE2 存储中没有名称，并且仅为公共 API 生成了唯一名称，则返回 true。

**Returns:**
boolean
### isLinkedToContent() {#isLinkedToContent--}
```
public boolean isLinkedToContent()
```


指示此属性是否链接到内容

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




### setValue(Object value) {#setValue-java.lang.Object-}
```
public void setValue(Object value)
```


有关此属性的描述，请参阅 [getValue()](../../com.aspose.diagram/documentproperty\#getValue--)

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Object |  |

### toBool() {#toBool--}
```
public boolean toBool()
```


返回属性值，类型为 bool。

如果属性类型不是 PropertyType.Boolean，则抛出异常。

**Returns:**
boolean
### toDateTime() {#toDateTime--}
```
public DateTime toDateTime()
```


返回属性值，类型为本地时区的 DateTime。

如果属性类型不是 PropertyType.Date，则抛出异常。

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### toDouble() {#toDouble--}
```
public double toDouble()
```


返回属性值，类型为 double。如果属性类型不是 PropertyType.Float，则抛出异常。

**Returns:**
double
### toInt() {#toInt--}
```
public int toInt()
```


返回属性值，类型为 integer。如果属性类型不是 PropertyType.Number，则抛出异常。

**Returns:**
int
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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

