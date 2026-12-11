---
title: "DocumentPropertyCollection"
second_title: "Aspose.Diagram voor Java API-referentie"
description: "Basisklasse voor collecties."
type: docs
weight: 135
url: /nl/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

Basisklasse voor collecties.
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [clear()](#clear--) | Verwijdert alle eigenschappen uit de collectie. |
| [contains(String name)](#contains-java.lang.String-) | Retourneert true als een eigenschap met de opgegeven naam bestaat in de collectie. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Retourneert een [DocumentProperty](../../com.aspose.diagram/documentproperty) object op index. |
| [get(String name)](#get-java.lang.String-) | Retourneert een [DocumentProperty](../../com.aspose.diagram/documentproperty) object op de naam van de eigenschap. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Haalt het aantal items op in de collectie. |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | Haalt de index van een eigenschap op op naam. |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | Verwijdert een eigenschap op de opgegeven index. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


Verwijdert alle eigenschappen uit de collectie.

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


Retourneert true als een eigenschap met de opgegeven naam bestaat in de collectie.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | java.lang.String | De hoofdletterongevoelige naam van de eigenschap. |

**Returns:**
boolean - True als de eigenschap bestaat in de collectie; anders false.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public DocumentProperty get(int index)
```


Retourneert een [DocumentProperty](../../com.aspose.diagram/documentproperty) object op index.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| index | int | Nulgebaseerde index van de [DocumentProperty](../../com.aspose.diagram/documentproperty) om op te halen. |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


Retourneert een [DocumentProperty](../../com.aspose.diagram/documentproperty) object op de naam van de eigenschap.

Retourneert null als een eigenschap met de opgegeven naam niet wordt gevonden.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | java.lang.String | De hoofdletterongevoelige naam van de op te halen eigenschap. |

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


Haalt het aantal items op in de collectie.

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


Haalt de index van een eigenschap op op naam.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | java.lang.String | De hoofdletterongevoelige naam van de eigenschap. |

**Returns:**
int - De nulgebaseerde index. Negatieve waarde als niet gevonden.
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


Verwijdert een eigenschap op de opgegeven index.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| index | int | De nulgebaseerde index. |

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
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

