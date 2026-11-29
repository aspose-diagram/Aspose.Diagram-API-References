---
title: "DocumentPropertyCollection"
second_title: "Aspose.Diagram för Java API-referens"
description: "Bas‑klass för samlingar."
type: docs
weight: 135
url: /sv/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

Bas‑klass för samlingar.
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [clear()](#clear--) | Tar bort alla egenskaper från samlingen. |
| [contains(String name)](#contains-java.lang.String-) | Returnerar true om en egenskap med det angivna namnet finns i samlingen. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Returnerar ett [DocumentProperty](../../com.aspose.diagram/documentproperty) objekt efter index. |
| [get(String name)](#get-java.lang.String-) | Returnerar ett [DocumentProperty](../../com.aspose.diagram/documentproperty) objekt efter egenskapens namn. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Hämtar antalet objekt i samlingen. |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | Hämtar indexet för en egenskap efter namn. |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | Tar bort en egenskap på det angivna indexet. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


Tar bort alla egenskaper från samlingen.

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


Returnerar true om en egenskap med det angivna namnet finns i samlingen.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | java.lang.String | Det skiftlägesokänsliga namnet på egenskapen. |

**Returns:**
boolean - True om egenskapen finns i samlingen; false annars.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public DocumentProperty get(int index)
```


Returnerar ett [DocumentProperty](../../com.aspose.diagram/documentproperty) objekt efter index.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| index | int | Nollbaserat index för den [DocumentProperty](../../com.aspose.diagram/documentproperty) som ska hämtas. |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


Returnerar ett [DocumentProperty](../../com.aspose.diagram/documentproperty) objekt efter egenskapens namn.

Returnerar null om en egenskap med det angivna namnet inte hittas.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | java.lang.String | Det skiftlägesokänsliga namnet på egenskapen som ska hämtas. |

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


Hämtar antalet objekt i samlingen.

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


Hämtar indexet för en egenskap efter namn.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | java.lang.String | Det skiftlägesokänsliga namnet på egenskapen. |

**Returns:**
int - Det nollbaserade indexet. Negativt värde om inte hittat.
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


Tar bort en egenskap på det angivna indexet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| index | int | Det nollbaserade indexet. |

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

