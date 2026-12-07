---
title: "DocumentPropertyCollection"
second_title: "Aspose.Diagram for Java API-Referenz"
description: "Basisklasse für Sammlungen."
type: docs
weight: 135
url: /de/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

Basisklasse für Sammlungen.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [clear()](#clear--) | Entfernt alle Eigenschaften aus der Sammlung. |
| [contains(String name)](#contains-java.lang.String-) | Gibt true zurück, wenn eine Eigenschaft mit dem angegebenen Namen in der Sammlung existiert. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Gibt ein [DocumentProperty](../../com.aspose.diagram/documentproperty)-Objekt nach Index zurück. |
| [get(String name)](#get-java.lang.String-) | Gibt ein [DocumentProperty](../../com.aspose.diagram/documentproperty)-Objekt nach dem Namen der Eigenschaft zurück. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Ermittelt die Anzahl der Elemente in der Sammlung. |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | Ermittelt den Index einer Eigenschaft nach Namen. |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | Entfernt eine Eigenschaft am angegebenen Index. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


Entfernt alle Eigenschaften aus der Sammlung.

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


Gibt true zurück, wenn eine Eigenschaft mit dem angegebenen Namen in der Sammlung existiert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| name | java.lang.String | Der nicht-groß-/kleinschreibungssensible Name der Eigenschaft. |

**Returns:**
boolean - True, wenn die Eigenschaft in der Sammlung existiert; sonst false.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public DocumentProperty get(int index)
```


Gibt ein [DocumentProperty](../../com.aspose.diagram/documentproperty)-Objekt nach Index zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| index | int | Nullbasierter Index des zu holenden [DocumentProperty](../../com.aspose.diagram/documentproperty). |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


Gibt ein [DocumentProperty](../../com.aspose.diagram/documentproperty)-Objekt nach dem Namen der Eigenschaft zurück.

Gibt null zurück, wenn eine Eigenschaft mit dem angegebenen Namen nicht gefunden wird.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| name | java.lang.String | Der nicht-groß-/kleinschreibungssensible Name der abzurufenden Eigenschaft. |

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


Ermittelt die Anzahl der Elemente in der Sammlung.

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


Ermittelt den Index einer Eigenschaft nach Namen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| name | java.lang.String | Der nicht-groß-/kleinschreibungssensible Name der Eigenschaft. |

**Returns:**
int - Der nullbasierte Index. Negativer Wert, wenn nicht gefunden.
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


Entfernt eine Eigenschaft am angegebenen Index.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Index | int | Der nullbasierte Index. |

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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

