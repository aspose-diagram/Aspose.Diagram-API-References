---
title: "坐标"
second_title: "Aspose.Diagram for Java API Reference"
description: "用于 x 和 y 坐标的抽象类。"
type: docs
weight: 106
url: /zh/java/com.aspose.diagram/coordinate/
---

**Inheritance:**
java.lang.Object
```
public abstract class Coordinate
```

用于 x 和 y 坐标的抽象类。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [Coordinate()](#Coordinate--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [deepClone()](#deepClone--) | 创建此实例的深度副本。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | 指示元素是否已在本地删除的标志。 |
| [getIX()](#getIX--) | 元素在其父元素中的零基索引。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | 有关此属性的描述，请参见 @PREF1\_ |
| [setIX(int value)](#setIX-int-) | 有关此属性的描述，请参见 @PREF0\_ |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Coordinate() {#Coordinate--}
```
public Coordinate()
```


### deepClone() {#deepClone--}
```
public Object deepClone()
```


创建此实例的深度副本。

**Returns:**
java.lang.Object -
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
### getDel() {#getDel--}
```
public abstract int getDel()
```


指示元素是否已在本地删除的标志。值为 1 表示该元素已在本地删除。

**Returns:**
int
### getIX() {#getIX--}
```
public abstract int getIX()
```


元素在其父元素中的零基索引。

**Returns:**
int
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




### setDel(int value) {#setDel-int-}
```
public abstract void setDel(int value)
```


有关此属性的描述，请参见 @PREF1\_

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### setIX(int value) {#setIX-int-}
```
public abstract void setIX(int value)
```


有关此属性的描述，请参见 @PREF0\_

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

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

