---
title: "CollectionBase"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "強く型付けされたコレクションの抽象基底クラスを提供します。"
type: docs
weight: 52
url: /ja/java/com.aspose.diagram/collectionbase/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class CollectionBase implements Iterable
```

強く型付けされたコレクションの抽象基底クラスを提供します。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [CollectionBase()](#CollectionBase--) | CollectionBase クラスの新しいインスタンスをデフォルトの初期容量で初期化します。 |
| [CollectionBase(int capacity)](#CollectionBase-int-) | CollectionBase クラスの新しいインスタンスを指定された容量で初期化します。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [add(Object o)](#add-java.lang.Object-) | CollectionBase インスタンスに項目を追加します。 |
| [clear()](#clear--) | CollectionBase インスタンスからすべてのオブジェクトを削除します。 |
| [contains(Object o)](#contains-java.lang.Object-) | インスタンスがこのオブジェクトを含むかどうかを返します。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | 指定された位置の項目を取得します。 |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | CollectionBase インスタンスに含まれる要素数を取得します。 |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) | CollectionBase インスタンス内の特定の項目のインデックスを決定します。 |
| [iterator()](#iterator--) | CollectionBase インスタンスを反復処理する列挙子を返します。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | 指定されたインデックスの項目を削除します。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CollectionBase() {#CollectionBase--}
```
public CollectionBase()
```


CollectionBase クラスの新しいインスタンスをデフォルトの初期容量で初期化します。

### CollectionBase(int capacity) {#CollectionBase-int-}
```
public CollectionBase(int capacity)
```


CollectionBase クラスの新しいインスタンスを指定された容量で初期化します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 容量 | int | 新しいリストが最初に格納できる要素数。 |

### add(Object o) {#add-java.lang.Object-}
```
public int add(Object o)
```


CollectionBase インスタンスに項目を追加します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| o | java.lang.Object | CollectionBase インスタンスに追加するオブジェクト。 |

**Returns:**
int - 新しい要素が挿入された位置。
### clear() {#clear--}
```
public void clear()
```


CollectionBase インスタンスからすべてのオブジェクトを削除します。

### contains(Object o) {#contains-java.lang.Object-}
```
public boolean contains(Object o)
```


インスタンスがこのオブジェクトを含むかどうかを返します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| o | java.lang.Object | テストオブジェクト |

**Returns:**
boolean - インスタンスがこのオブジェクトを含むかどうか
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
public Object get(int index)
```


指定された位置の項目を取得します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| インデックス | int | 指定された位置インデックス。 |

**Returns:**
java.lang.Object - 指定された位置の項目。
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


CollectionBase インスタンスに含まれる要素数を取得します。

**Returns:**
int - CollectionBase インスタンスに含まれる要素数。
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(Object o) {#indexOf-java.lang.Object-}
```
public int indexOf(Object o)
```


CollectionBase インスタンス内の特定の項目のインデックスを決定します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| o | java.lang.Object | CollectionBase インスタンス内の特定の項目のインデックスを決定します。 |

**Returns:**
int - リストで値が見つかった場合のインデックス。見つからない場合は -1。
### iterator() {#iterator--}
```
public Iterator iterator()
```


CollectionBase インスタンスを反復処理する列挙子を返します。

**Returns:**
java.util.Iterator - CollectionBase インスタンス用のイテレータ。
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


指定されたインデックスの項目を削除します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| インデックス | int | 削除する項目のゼロベースインデックス。 |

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

