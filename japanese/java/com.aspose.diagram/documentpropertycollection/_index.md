---
title: "DocumentPropertyCollection"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "コレクションの基底クラス。"
type: docs
weight: 135
url: /ja/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

コレクションの基底クラス。
## メソッド

| メソッド | 説明 |
| --- | --- |
| [clear()](#clear--) | コレクションからすべてのプロパティを削除します。 |
| [contains(String name)](#contains-java.lang.String-) | コレクションに指定された名前のプロパティが存在する場合、true を返します。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | インデックスで [DocumentProperty](../../com.aspose.diagram/documentproperty) オブジェクトを返します。 |
| [get(String name)](#get-java.lang.String-) | プロパティ名で [DocumentProperty](../../com.aspose.diagram/documentproperty) オブジェクトを返します。 |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | コレクション内の項目数を取得します。 |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | 名前でプロパティのインデックスを取得します。 |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | 指定されたインデックスのプロパティを削除します。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


コレクションからすべてのプロパティを削除します。

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


コレクションに指定された名前のプロパティが存在する場合、true を返します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 名前 | java.lang.String | プロパティの大文字小文字を区別しない名前。 |

**Returns:**
boolean - プロパティがコレクションに存在する場合は true、そうでない場合は false。
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public DocumentProperty get(int index)
```


インデックスで [DocumentProperty](../../com.aspose.diagram/documentproperty) オブジェクトを返します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| index | int | 取得する [DocumentProperty](../../com.aspose.diagram/documentproperty) のゼロベース インデックス。 |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


プロパティ名で [DocumentProperty](../../com.aspose.diagram/documentproperty) オブジェクトを返します。

指定された名前のプロパティが見つからない場合は null を返します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 名前 | java.lang.String | 取得するプロパティの大文字小文字を区別しない名前。 |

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


コレクション内の項目数を取得します。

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


名前でプロパティのインデックスを取得します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 名前 | java.lang.String | プロパティの大文字小文字を区別しない名前。 |

**Returns:**
int - ゼロベースのインデックス。見つからない場合は負の値。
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


指定されたインデックスのプロパティを削除します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| インデックス | int | ゼロベースのインデックス。 |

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
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

