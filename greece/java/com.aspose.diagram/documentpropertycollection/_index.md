---
title: "DocumentPropertyCollection"
second_title: "Aspose.Diagram για Java API Reference"
description: "Βασική κλάση για συλλογές."
type: docs
weight: 135
url: /el/java/com.aspose.diagram/documentpropertycollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public abstract class DocumentPropertyCollection implements Iterable
```

Βασική κλάση για συλλογές.
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [clear()](#clear--) | Αφαιρεί όλες τις ιδιότητες από τη συλλογή. |
| [contains(String name)](#contains-java.lang.String-) | Επιστρέφει true εάν μια ιδιότητα με το καθορισμένο όνομα υπάρχει στη συλλογή. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Επιστρέφει ένα αντικείμενο [DocumentProperty](../../com.aspose.diagram/documentproperty) με βάση το δείκτη. |
| [get(String name)](#get-java.lang.String-) | Επιστρέφει ένα αντικείμενο [DocumentProperty](../../com.aspose.diagram/documentproperty) με βάση το όνομα της ιδιότητας. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Λαμβάνει τον αριθμό των στοιχείων στη συλλογή. |
| [hashCode()](#hashCode--) |  |
| [indexOf(String name)](#indexOf-java.lang.String-) | Λαμβάνει το δείκτη μιας ιδιότητας με βάση το όνομα. |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeAt(int index)](#removeAt-int-) | Αφαιρεί μια ιδιότητα στο καθορισμένο δείκτη. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clear() {#clear--}
```
public void clear()
```


Αφαιρεί όλες τις ιδιότητες από τη συλλογή.

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


Επιστρέφει true εάν μια ιδιότητα με το καθορισμένο όνομα υπάρχει στη συλλογή.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | java.lang.String | Το όνομα της ιδιότητας χωρίς διάκριση πεζών‑κεφαλαίων. |

**Returns:**
boolean - True εάν η ιδιότητα υπάρχει στη συλλογή· false διαφορετικά.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public DocumentProperty get(int index)
```


Επιστρέφει ένα αντικείμενο [DocumentProperty](../../com.aspose.diagram/documentproperty) με βάση το δείκτη.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| index | int | Δείκτης μηδενικής βάσης του [DocumentProperty](../../com.aspose.diagram/documentproperty) που θα ανακτηθεί. |

**Returns:**
[DocumentProperty](../../com.aspose.diagram/documentproperty)
### get(String name) {#get-java.lang.String-}
```
public DocumentProperty get(String name)
```


Επιστρέφει ένα αντικείμενο [DocumentProperty](../../com.aspose.diagram/documentproperty) με βάση το όνομα της ιδιότητας.

Επιστρέφει null εάν δεν βρεθεί ιδιότητα με το καθορισμένο όνομα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | java.lang.String | Το όνομα της ιδιότητας χωρίς διάκριση πεζών‑κεφαλαίων για ανάκτηση. |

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


Λαμβάνει τον αριθμό των στοιχείων στη συλλογή.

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


Λαμβάνει το δείκτη μιας ιδιότητας με βάση το όνομα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | java.lang.String | Το όνομα της ιδιότητας χωρίς διάκριση πεζών‑κεφαλαίων. |

**Returns:**
int - Ο δείκτης μηδενικής βάσης. Αρνητική τιμή εάν δεν βρεθεί.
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


Αφαιρεί μια ιδιότητα στο καθορισμένο δείκτη.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| index | int | Ο δείκτης μηδενικής βάσης. |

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
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

