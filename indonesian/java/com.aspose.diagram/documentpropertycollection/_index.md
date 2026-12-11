---
title: "DocumentPropertyCollection"
second_title: "Aspose.Diagram untuk Java API Reference"
description: "Kelas dasar untuk koleksi."
type: docs
weight: 135
url: /id/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

Kelas dasar untuk koleksi.
## Metode

| Metode | Deskripsi |
| --- | --- |
| [clear()](#clear--) | Menghapus semua properti dari koleksi. |
| [contains(String name)](#contains-java.lang.String-) | Mengembalikan true jika properti dengan nama yang ditentukan ada dalam koleksi. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Mengembalikan objek [DocumentProperty](../../com.aspose.diagram/documentproperty) berdasarkan indeks. |
| [get(String name)](#get-java.lang.String-) | Mengembalikan objek [DocumentProperty](../../com.aspose.diagram/documentproperty) berdasarkan nama properti. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Mendapatkan jumlah item dalam koleksi. |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | Mendapatkan indeks properti berdasarkan nama. |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | Menghapus properti pada indeks yang ditentukan. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


Menghapus semua properti dari koleksi.

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


Mengembalikan true jika properti dengan nama yang ditentukan ada dalam koleksi.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | java.lang.String | Nama properti yang tidak sensitif huruf besar/kecil. |

**Returns:**
boolean - True jika properti ada dalam koleksi; false jika tidak.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public DocumentProperty get(int index)
```


Mengembalikan objek [DocumentProperty](../../com.aspose.diagram/documentproperty) berdasarkan indeks.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| index | int | Indeks berbasis nol dari [DocumentProperty](../../com.aspose.diagram/documentproperty) yang akan diambil. |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


Mengembalikan objek [DocumentProperty](../../com.aspose.diagram/documentproperty) berdasarkan nama properti.

Mengembalikan null jika properti dengan nama yang ditentukan tidak ditemukan.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | java.lang.String | Nama properti yang tidak sensitif huruf besar/kecil untuk diambil. |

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


Mendapatkan jumlah item dalam koleksi.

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


Mendapatkan indeks properti berdasarkan nama.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | java.lang.String | Nama properti yang tidak sensitif huruf besar/kecil. |

**Returns:**
int - Indeks berbasis nol. Nilai negatif jika tidak ditemukan.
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


Menghapus properti pada indeks yang ditentukan.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| indeks | int | Indeks berbasis nol. |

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
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

