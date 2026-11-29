---
title: "MasterCollection"
second_title: "Aspose.Diagram for Java API Reference"
description: "마스터 컬렉션."
type: docs
weight: 258
url: /ko/java/com.aspose.diagram/mastercollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class MasterCollection extends Collection<Master>
```

마스터 컬렉션.
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(Master master)](#add-com.aspose.diagram.Master-) | Add the Master object in the collection. |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getInnerList()](#getInnerList--) |  |
| [getMaster(int ID)](#getMaster-int-) | Gets the element at the specified ID. |
| [getMasterByName(String name)](#getMasterByName-java.lang.String-) | Get master by name. |
| [getMasterShortcuts()](#getMasterShortcuts--) | MasterShortcut 컬렉션. |
| [getMaxRelID()](#getMaxRelID--) | get the max rel id in the collection. |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [isExist(String name)](#isExist-java.lang.String-) | Is exist master in the collection. |
| [isExistRelId(String relID)](#isExistRelId-java.lang.String-) | Is exist master rel id in the collection. |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(Master master)](#remove-com.aspose.diagram.Master-) | Remove the Master object from the collection. |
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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(Master master) {#add-com.aspose.diagram.Master-}
```
public int add(Master master)
```


Add the Master object in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public T get(int index)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 인덱스 | int |  |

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


Gets the element at the specified ID.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| ID | int |  |

**Returns:**
[Master](../../com.aspose.diagram/master) - 
### getMasterByName(String name) {#getMasterByName-java.lang.String-}
```
public Master getMasterByName(String name)
```


Get master by name.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| name | java.lang.String |  |

**Returns:**
[Master](../../com.aspose.diagram/master) - 
### getMasterShortcuts() {#getMasterShortcuts--}
```
public MasterShortcutCollection getMasterShortcuts()
```


MasterShortcut 컬렉션.

**Returns:**
[MasterShortcutCollection](../../com.aspose.diagram/mastershortcutcollection)
### getMaxRelID() {#getMaxRelID--}
```
public int getMaxRelID()
```


get the max rel id in the collection.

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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 인덱스 | int |  |

**Returns:**
boolean
### isExist(String name) {#isExist-java.lang.String-}
```
public boolean isExist(String name)
```


Is exist master in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| name | java.lang.String |  |

**Returns:**
boolean -
### isExistRelId(String relID) {#isExistRelId-java.lang.String-}
```
public boolean isExistRelId(String relID)
```


Is exist master rel id in the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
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


Remove the Master object from the collection.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| master | [Master](../../com.aspose.diagram/master) |  |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 인덱스 | int |  |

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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

