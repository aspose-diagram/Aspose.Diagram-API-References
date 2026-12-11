---
title: "LoadOptions"
second_title: "Aspose.Diagram για Java API Reference"
description: "Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά τη φόρτωση ενός διαγράμματος σε αντικείμενο Diagram."
type: docs
weight: 250
url: /el/java/com.aspose.diagram/loadoptions/
---

**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

Επιτρέπει τον καθορισμό πρόσθετων επιλογών κατά τη φόρτωση ενός διαγράμματος σε αντικείμενο Diagram.
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [LoadOptions()](#LoadOptions--) | Αρχικοποιεί ένα νέο στιγμιότυπο αυτής της κλάσης με προεπιλεγμένες τιμές. |
| [LoadOptions(int format)](#LoadOptions-int-) | Αρχικοποιεί ένα νέο στιγμιότυπο αυτής της κλάσης με το καθορισμένο μορφότυπο. |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontConfigs()](#getFontConfigs--) | ατομικές ρυθμίσεις γραμματοσειράς. |
| [getInterruptMonitor()](#getInterruptMonitor--) | ο παρακολουθητής διακοπής. |
| [getLoadFilter()](#getLoadFilter--) | Το φίλτρο για να υποδείξει πώς να φορτωθούν τα δεδομένα. |
| [getLoadFormat()](#getLoadFormat--) | Καθορίζει το μορφότυπο του διαγράμματος που θα φορτωθεί. |
| [getLocale()](#getLocale--) | Η Locale που χρησιμοποιείται για το διάγραμμα τη στιγμή που φορτώθηκε το αρχείο. |
| [getPages()](#getPages--) | Καθορίζει το ευρετήριο των σελίδων που θα φορτωθούν. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFontConfigs(IndividualFontConfigs value)](#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) |
| [setLoadFilter(LoadFilter value)](#setLoadFilter-com.aspose.diagram.LoadFilter-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) |
| [setLoadFormat(int value)](#setLoadFormat-int-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) |
| [setLocale(Locale value)](#setLocale-java.util.Locale-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) |
| [setPages(ArrayList value)](#setPages-java.util.ArrayList-) | Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getPages()](../../com.aspose.diagram/loadoptions\#getPages--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


Αρχικοποιεί ένα νέο στιγμιότυπο αυτής της κλάσης με προεπιλεγμένες τιμές. Το προεπιλεγμένο μορφότυπο αρχείου ορίζεται ως Aspose.Diagram.LoadFileFormat.

### LoadOptions(int format) {#LoadOptions-int-}
```
public LoadOptions(int format)
```


Αρχικοποιεί ένα νέο στιγμιότυπο αυτής της κλάσης με το καθορισμένο μορφότυπο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| μορφότυπο | int | Aspose.Diagram.LoadFileFormat μορφότυπο αρχείου. |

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
### getFontConfigs() {#getFontConfigs--}
```
public IndividualFontConfigs getFontConfigs()
```


ατομικές ρυθμίσεις γραμματοσειράς. Λειτουργεί μόνο για το [Diagram](../../com.aspose.diagram/diagram) που χρησιμοποιεί αυτό το [LoadOptions](../../com.aspose.diagram/loadoptions) για τη φόρτωση.

**Returns:**
[IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


ο παρακολουθητής διακοπής.

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getLoadFilter() {#getLoadFilter--}
```
public LoadFilter getLoadFilter()
```


Το φίλτρο για να υποδείξει πώς να φορτωθούν τα δεδομένα.

**Returns:**
[LoadFilter](../../com.aspose.diagram/loadfilter)
### getLoadFormat() {#getLoadFormat--}
```
public int getLoadFormat()
```


Καθορίζει το μορφότυπο του διαγράμματος που θα φορτωθεί. Το προεπιλεγμένο είναι Aspose.Diagram.LoadFileFormat. Ανάγνωση/εγγραφή Aspose.Diagram.LoadFileFormat.

**Returns:**
int
### getLocale() {#getLocale--}
```
public Locale getLocale()
```


Η Locale που χρησιμοποιείται για το διάγραμμα τη στιγμή που φορτώθηκε το αρχείο.

**Returns:**
java.util.Locale
### getPages() {#getPages--}
```
public ArrayList getPages()
```


Καθορίζει το ευρετήριο των σελίδων που θα φορτωθούν.

**Returns:**
java.util.ArrayList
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




### setFontConfigs(IndividualFontConfigs value) {#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-}
```
public void setFontConfigs(IndividualFontConfigs value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs) |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setLoadFilter(LoadFilter value) {#setLoadFilter-com.aspose.diagram.LoadFilter-}
```
public void setLoadFilter(LoadFilter value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [LoadFilter](../../com.aspose.diagram/loadfilter) |  |

### setLoadFormat(int value) {#setLoadFormat-int-}
```
public void setLoadFormat(int value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### setLocale(Locale value) {#setLocale-java.util.Locale-}
```
public void setLocale(Locale value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.util.Locale |  |

### setPages(ArrayList value) {#setPages-java.util.ArrayList-}
```
public void setPages(ArrayList value)
```


Για την περιγραφή αυτής της ιδιότητας, παρακαλώ δείτε [getPages()](../../com.aspose.diagram/loadoptions\#getPages--)

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.util.ArrayList |  |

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

