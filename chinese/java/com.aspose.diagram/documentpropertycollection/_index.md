---
title: "DocumentPropertyCollection"
second_title: "Aspose.Diagram for Java API Reference"
description: "集合的基类。"
type: docs
weight: 135
url: /zh/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

集合的基类。
## 方法

| 方法 | 描述 |
| --- | --- |
| [clear()](#clear--) | 从集合中移除所有属性。 |
| [contains(String name)](#contains-java.lang.String-) | 如果集合中存在具有指定名称的属性，则返回 true。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | 通过索引返回一个 [DocumentProperty](../../com.aspose.diagram/documentproperty) 对象。 |
| [get(String name)](#get-java.lang.String-) | 通过属性名称返回一个 [DocumentProperty](../../com.aspose.diagram/documentproperty) 对象。 |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | 获取集合中项目的数量。 |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | 通过名称获取属性的索引。 |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | 在指定索引处移除属性。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


从集合中移除所有属性。

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


如果集合中存在具有指定名称的属性，则返回 true。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | java.lang.String | 属性的大小写不敏感名称。 |

**Returns:**
boolean - 如果属性存在于集合中则为 True；否则为 false。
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
### get(int index) {#get-int-}
```
public DocumentProperty get(int index)
```


通过索引返回一个 [DocumentProperty](../../com.aspose.diagram/documentproperty) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| index | int | 要检索的 [DocumentProperty](../../com.aspose.diagram/documentproperty) 的零基索引。 |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


通过属性名称返回一个 [DocumentProperty](../../com.aspose.diagram/documentproperty) 对象。

如果未找到具有指定名称的属性，则返回 null。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | java.lang.String | 要检索的属性的大小写不敏感名称。 |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCount() {#getCount--}
```
public int getCount()
```


获取集合中项目的数量。

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(String name) {#indexOf-java.lang.String-}
```
public int indexOf(String name)
```


通过名称获取属性的索引。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | java.lang.String | 属性的大小写不敏感名称。 |

**Returns:**
int - 零基索引。如果未找到则为负值。
### iterator() {#iterator--}
```
public Iterator iterator()
```




**Returns:**
java.util.Iterator - 
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```


在指定索引处移除属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | int | 零基索引。 |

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

