---
title: "MasterCollection"
second_title: "Aspose.Diagram for Java API Reference"
description: "Коллекция мастеров."
type: docs
weight: 258
url: /ru/java/com.aspose.diagram/mastercollection/
---

**Inheritance:**
java.lang.Object, com.aspose.diagram.Collection
```
public class MasterCollection extends Collection<Master>
```

Коллекция мастеров.
## Методы

| Метод | Описание |
| --- | --- |
| [add(T o)](#add-T-) |  |
| [add(Master master)](#add-com.aspose.diagram.Master-) | Добавьте объект Master в коллекцию. |
| [clear()](#clear--) |  |
| [contains(Object o)](#contains-java.lang.Object-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) |  |
| [getInnerList()](#getInnerList--) |  |
| [getMaster(int ID)](#getMaster-int-) | Получает элемент с указанным ID. |
| [getMasterByName(String name)](#getMasterByName-java.lang.String-) | Получить master по имени. |
| [getMasterShortcuts()](#getMasterShortcuts--) | Коллекция MasterShortcut. |
| [getMaxRelID()](#getMaxRelID--) | получить максимальный rel id в коллекции. |
| [hashCode()](#hashCode--) |  |
| [indexOf(Object o)](#indexOf-java.lang.Object-) |  |
| [isExist(int index)](#isExist-int-) |  |
| [isExist(String name)](#isExist-java.lang.String-) | Существует master в коллекции. |
| [isExistRelId(String relID)](#isExistRelId-java.lang.String-) | Существует rel id master в коллекции. |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(Master master)](#remove-com.aspose.diagram.Master-) | Удалите объект Master из коллекции. |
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| o | T |  |

**Returns:**
int
### add(Master master) {#add-com.aspose.diagram.Master-}
```
public int add(Master master)
```


Добавьте объект Master в коллекцию.

**Parameters:**
| Параметр | Тип | Описание |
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public T get(int index)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | int |  |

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


Получает элемент с указанным ID.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| ID | int |  |

**Returns:**
[Master](../../com.aspose.diagram/master) - 
### getMasterByName(String name) {#getMasterByName-java.lang.String-}
```
public Master getMasterByName(String name)
```


Получить master по имени.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String |  |

**Returns:**
[Master](../../com.aspose.diagram/master) - 
### getMasterShortcuts() {#getMasterShortcuts--}
```
public MasterShortcutCollection getMasterShortcuts()
```


Коллекция MasterShortcut.

**Returns:**
[MasterShortcutCollection](../../com.aspose.diagram/mastershortcutcollection)
### getMaxRelID() {#getMaxRelID--}
```
public int getMaxRelID()
```


получить максимальный rel id в коллекции.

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
int
### isExist(int index) {#isExist-int-}
```
public boolean isExist(int index)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | int |  |

**Returns:**
boolean
### isExist(String name) {#isExist-java.lang.String-}
```
public boolean isExist(String name)
```


Существует master в коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String |  |

**Returns:**
boolean -
### isExistRelId(String relID) {#isExistRelId-java.lang.String-}
```
public boolean isExistRelId(String relID)
```


Существует rel id master в коллекции.

**Parameters:**
| Параметр | Тип | Описание |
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


Удалите объект Master из коллекции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| master | [Master](../../com.aspose.diagram/master) |  |

### removeAt(int index) {#removeAt-int-}
```
public void removeAt(int index)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | int |  |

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

