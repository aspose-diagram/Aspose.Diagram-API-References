---
title: "DocumentPropertyCollection"
second_title: "Aspose.Diagram for Java API Referansı"
description: "Koleksiyonlar için temel sınıf."
type: docs
weight: 135
url: /tr/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

Koleksiyonlar için temel sınıf.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [clear()](#clear--) | Koleksiyondaki tüm özellikleri kaldırır. |
| [contains(String name)](#contains-java.lang.String-) | Belirtilen ada sahip bir özellik koleksiyonda mevcutsa true döndürür. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | İndeks ile bir [DocumentProperty](../../com.aspose.diagram/documentproperty) nesnesi döndürür. |
| [get(String name)](#get-java.lang.String-) | Özelliğin adıyla bir [DocumentProperty](../../com.aspose.diagram/documentproperty) nesnesi döndürür. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Koleksiyondaki öğe sayısını alır. |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | Adına göre bir özelliğin indeksini alır. |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | Belirtilen indeksdeki bir özelliği kaldırır. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


Koleksiyondaki tüm özellikleri kaldırır.

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


Belirtilen ada sahip bir özellik koleksiyonda mevcutsa true döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| name | java.lang.String | Özelliğin büyük/küçük harfe duyarsız adı. |

**Returns:**
boolean - Özellik koleksiyonda mevcutsa True; aksi takdirde false.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public DocumentProperty get(int index)
```


İndeks ile bir [DocumentProperty](../../com.aspose.diagram/documentproperty) nesnesi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| index | int | Alınacak [DocumentProperty](../../com.aspose.diagram/documentproperty) öğesinin sıfır tabanlı indeksi. |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


Özelliğin adıyla bir [DocumentProperty](../../com.aspose.diagram/documentproperty) nesnesi döndürür.

Belirtilen ada sahip bir özellik bulunamazsa null döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| name | java.lang.String | Alınacak özelliğin büyük/küçük harfe duyarsız adı. |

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


Koleksiyondaki öğe sayısını alır.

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


Adına göre bir özelliğin indeksini alır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| name | java.lang.String | Özelliğin büyük/küçük harfe duyarsız adı. |

**Returns:**
int - Sıfır tabanlı indeks. Bulunamazsa negatif değer.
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


Belirtilen indeksdeki bir özelliği kaldırır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Sıfır tabanlı indeks. |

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
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

