---
title: "MasterCollection"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "マスターコレクション。"
type: docs
weight: 258
url: /ja/java/com.aspose.diagram/mastercollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class MasterCollection extends Collection<Master>
```

マスターコレクション。
## メソッド

| メソッド | 説明 |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(Master master)](#add-com.aspose.diagram.Master-) | コレクションに Master オブジェクトを追加します。 |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getInnerList()](#getInnerList--) |  |
| [getMaster(int ID)](#getMaster-int-) | 指定されたIDの要素を取得します。 |
| [getMasterByName(String name)](#getMasterByName-java.lang.String-) | 名前でマスターを取得します。 |
| [getMasterShortcuts()](#getMasterShortcuts--) | MasterShortcut コレクション。 |
| [getMaxRelID()](#getMaxRelID--) | コレクション内の最大 rel ID を取得します。 |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [isExist(String name)](#isExist-java.lang.String-) | コレクションにマスターが存在するかどうか。 |
| [isExistRelId(String relID)](#isExistRelId-java.lang.String-) | コレクションにマスターの rel ID が存在するかどうか。 |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(Master master)](#remove-com.aspose.diagram.Master-) | コレクションから Master オブジェクトを削除します。 |
| [removeAt(int index)](#removeAt-int-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### add(T o) {#add-T-}
```
public int add(T o)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(Master master) {#add-com.aspose.diagram.Master-}
```
public int add(Master master)
```


コレクションに Master オブジェクトを追加します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| master | [Master](../../com.aspose.diagram/master) |  |

**Returns:**
int -
### clear() {#clear--}
```
public void clear()
```




### contains(Object o) {#contains-java.lang.Object-}
```
public boolean contains(Object o)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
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
public T get(int index)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| インデックス | int |  |

**Returns:**
T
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




**Returns:**
int
### getInnerList() {#getInnerList--}
```
public ArrayList<T> getInnerList()
```




**Returns:**
java.util.ArrayList<T>
### getMaster(int ID) {#getMaster-int-}
```
public Master getMaster(int ID)
```


指定されたIDの要素を取得します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ID | int |  |

**Returns:**
[Master](../../com.aspose.diagram/master) - 
### getMasterByName(String name) {#getMasterByName-java.lang.String-}
```
public Master getMasterByName(String name)
```


名前でマスターを取得します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 名前 | java.lang.String |  |

**Returns:**
[Master](../../com.aspose.diagram/master) - 
### getMasterShortcuts() {#getMasterShortcuts--}
```
public MasterShortcutCollection getMasterShortcuts()
```


MasterShortcut コレクション。

**Returns:**
[MasterShortcutCollection](../../com.aspose.diagram/mastershortcutcollection)
### getMaxRelID() {#getMaxRelID--}
```
public int getMaxRelID()
```


コレクション内の最大 rel ID を取得します。

**Returns:**
int -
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




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| インデックス | int |  |

**Returns:**
boolean
### isExist(String name) {#isExist-java.lang.String-}
```
public boolean isExist(String name)
```


コレクションにマスターが存在するかどうか。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 名前 | java.lang.String |  |

**Returns:**
boolean -
### isExistRelId(String relID) {#isExistRelId-java.lang.String-}
```
public boolean isExistRelId(String relID)
```


コレクションにマスターの rel ID が存在するかどうか。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| relID | java.lang.String |  |

**Returns:**
boolean -
### iterator() {#iterator--}
```
public Iterator<T> iterator()
```




**Returns:**
java.util.Iterator<T>
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(Master master) {#remove-com.aspose.diagram.Master-}
```
public void remove(Master master)
```


コレクションから Master オブジェクトを削除します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| master | [Master](../../com.aspose.diagram/master) |  |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| インデックス | int |  |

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

