---
title: "StreamProviderOptions"
second_title: "Aspose.Diagram για Java API Reference"
description: "Αντιπροσωπεύει τις επιλογές ροής."
type: docs
weight: 413
url: /el/java/com.aspose.diagram/streamprovideroptions/
---

**Inheritance:**
java.lang.Object
```
public class StreamProviderOptions
```

Αντιπροσωπεύει τις επιλογές ροής.
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [StreamProviderOptions()](#StreamProviderOptions--) |  |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefaultPath()](#getDefaultPath--) | Η προεπιλεγμένη διαδρομή (URL) που αποθηκεύεται στο παραγόμενο αρχείο html για την αναφερόμενη πηγή. |
| [getStream()](#getStream--) | Λαμβάνει/Ορίζει τη ροή εξόδου για την εγγραφή των αποθηκευμένων δεδομένων |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCustomPath(String value)](#setCustomPath-java.lang.String-) | Η προσαρμοσμένη διαδρομή (URL) του χρήστη που αποθηκεύεται στο παραγόμενο αρχείο html για την αναφερόμενη πηγή. |
| [setStream(OutputStream value)](#setStream-java.io.OutputStream-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getStream()](../../com.aspose.diagram/streamprovideroptions\#getStream--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### StreamProviderOptions() {#StreamProviderOptions--}
```
public StreamProviderOptions()
```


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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultPath() {#getDefaultPath--}
```
public String getDefaultPath()
```


Η προεπιλεγμένη διαδρομή (URL) που αποθηκεύεται στο παραγόμενο αρχείο html για την αναφερόμενη πηγή. Για παράδειγμα, τα δεδομένα του φύλλου αποθηκεύονται στο xxx\_files/sheet001.htm, το url που χρησιμοποιείται στο κύριο αρχείο html πρέπει να είναι όπως "src=\"xxx\_files/sheet001.htm\"".

**Returns:**
java.lang.String
### getStream() {#getStream--}
```
public OutputStream getStream()
```


Λαμβάνει/Ορίζει τη ροή εξόδου για την εγγραφή των αποθηκευμένων δεδομένων

**Returns:**
java.io.OutputStream
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setCustomPath(String value) {#setCustomPath-java.lang.String-}
```
public void setCustomPath(String value)
```


Η προσαρμοσμένη διαδρομή (URL) του χρήστη που αποθηκεύεται στο παραγόμενο αρχείο html για την αναφερόμενη πηγή. Εάν δεν οριστεί από τον χρήστη, θα χρησιμοποιηθεί η DefaultPath. Για παράδειγμα, τα δεδομένα του φύλλου θα αποθηκευτούν από τον χρήστη στο d:/sheet001.htm, το url που χρησιμοποιείται στο κύριο αρχείο html πρέπει να είναι "d:/sheet001.htm" ή άλλη έγκυρη σχετική διαδρομή που μπορεί να προσπελαστεί από το κύριο αρχείο html.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### setStream(OutputStream value) {#setStream-java.io.OutputStream-}
```
public void setStream(OutputStream value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getStream()](../../com.aspose.diagram/streamprovideroptions\#getStream--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.io.OutputStream |  |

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

