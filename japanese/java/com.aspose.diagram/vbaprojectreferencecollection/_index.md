---
title: "VbaProjectReferenceCollection"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "VBA プロジェクトのすべての参照を表します。"
type: docs
weight: 459
url: /ja/java/com.aspose.diagram/vbaprojectreferencecollection/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.CollectionBase](../../com.aspose.diagram/collectionbase)
```
public class VbaProjectReferenceCollection extends CollectionBase
```

VBA プロジェクトのすべての参照を表します。
## メソッド

| メソッド | 説明 |
| --- | --- |
| [add(Object o)](#add-java.lang.Object-) | CollectionBase インスタンスに項目を追加します。 |
| [addControlRefrernce(String name, String libid, String twiddledlibid, String extendedLibid)](#addControlRefrernce-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | ツイドルされた型ライブラリとその拡張型ライブラリへの参照を追加します。 |
| [addProjectRefrernce(String name, String absoluteLibid, String relativeLibid)](#addProjectRefrernce-java.lang.String-java.lang.String-java.lang.String-) | 外部 VBA プロジェクトへの参照を追加します。 |
| [addRegisteredReference(String name, String libid)](#addRegisteredReference-java.lang.String-java.lang.String-) | Automation タイプ ライブラリへの参照を追加します。 |
| [clear()](#clear--) | CollectionBase インスタンスからすべてのオブジェクトを削除します。 |
| [contains(Object o)](#contains-java.lang.Object-) | インスタンスがこのオブジェクトを含むかどうかを返します。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int i)](#get-int-) | インデックスでリスト内の参照を取得します。 |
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
### addControlRefrernce(String name, String libid, String twiddledlibid, String extendedLibid) {#addControlRefrernce-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public int addControlRefrernce(String name, String libid, String twiddledlibid, String extendedLibid)
```


ツイドルされた型ライブラリとその拡張型ライブラリへの参照を追加します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 名前 | java.lang.String | 参照の名前。 |
| libid | java.lang.String | Automation タイプ ライブラリの識別子。 |
| twiddledlibid | java.lang.String | twiddled タイプ ライブラリの識別子 |
| extendedLibid | java.lang.String | 拡張タイプ ライブラリの識別子 |

**Returns:**
int -
### addProjectRefrernce(String name, String absoluteLibid, String relativeLibid) {#addProjectRefrernce-java.lang.String-java.lang.String-java.lang.String-}
```
public int addProjectRefrernce(String name, String absoluteLibid, String relativeLibid)
```


外部 VBA プロジェクトへの参照を追加します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 名前 | java.lang.String | 参照の名前。 |
| absoluteLibid | java.lang.String | 絶対パスを持つ参照された VBA プロジェクト\u9225\u6a9a 識別子。 |
| relativeLibid | java.lang.String | 相対パスを持つ参照された VBA プロジェクト\u9225\u6a9a 識別子。 |

**Returns:**
int -
### addRegisteredReference(String name, String libid) {#addRegisteredReference-java.lang.String-java.lang.String-}
```
public int addRegisteredReference(String name, String libid)
```


Automation タイプ ライブラリへの参照を追加します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 名前 | java.lang.String | 参照の名前。 |
| libid | java.lang.String | Automation タイプ ライブラリの識別子。 |

**Returns:**
int -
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
### get(int i) {#get-int-}
```
public VbaProjectReference get(int i)
```


インデックスでリスト内の参照を取得します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| i | int | インデックス。 |

**Returns:**
[VbaProjectReference](../../com.aspose.diagram/vbaprojectreference) - 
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

