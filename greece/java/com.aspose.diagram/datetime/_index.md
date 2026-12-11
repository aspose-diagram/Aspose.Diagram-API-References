---
title: "DateTime"
second_title: "Aspose.Diagram για Java API Reference"
description: "Αναπαριστά μια στιγμή στο χρόνο, συνήθως εκφρασμένη ως ημερομηνία και ώρα της ημέρας."
type: docs
weight: 120
url: /el/java/com.aspose.diagram/datetime/
---

**Inheritance:**
java.lang.Object
```
public class DateTime
```

Αντιπροσωπεύει μια στιγμή στο χρόνο, συνήθως εκφρασμένη ως ημερομηνία και ώρα της ημέρας.
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [DateTime(int year, int month, int day)](#DateTime-int-int-int-) | Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο έτος, μήνα και ημέρα. |
| [DateTime(int year, int month, int day, int hour, int minute, int second)](#DateTime-int-int-int-int-int-int-) | Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο έτος, μήνα, ημέρα, ώρα, λεπτό και δευτερόλεπτο. |
| [DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond)](#DateTime-int-int-int-int-int-int-int-) | Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο έτος, μήνα, ημέρα, ώρα, λεπτό, δευτερόλεπτο και χιλιοστό του δευτερολέπτου. |
| [DateTime(Date date)](#DateTime-java.util.Date-) | Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο αντικείμενο Date. |
| [DateTime(Calendar cld)](#DateTime-java.util.Calendar-) | Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο αντικείμενο Calendar. |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [addDays(double value)](#addDays-double-) | Προσθέτει τον καθορισμένο αριθμό ημερών στην τιμή αυτού του στιγμιότυπου. |
| [addHours(double value)](#addHours-double-) | Προσθέτει τον καθορισμένο αριθμό ωρών στην τιμή αυτού του στιγμιότυπου. |
| [addMilliseconds(double value)](#addMilliseconds-double-) | Προσθέτει τον καθορισμένο αριθμό χιλιοστών του δευτερολέπτου στην τιμή αυτού του στιγμιότυπου. |
| [addMinutes(double value)](#addMinutes-double-) | Προσθέτει τον καθορισμένο αριθμό λεπτών στην τιμή αυτού του αντικειμένου. |
| [addMonths(int months)](#addMonths-int-) | Προσθέτει τον καθορισμένο αριθμό μηνών στην τιμή αυτού του αντικειμένου. |
| [addSeconds(double value)](#addSeconds-double-) | Προσθέτει τον καθορισμένο αριθμό δευτερολέπτων στην τιμή αυτού του αντικειμένου. |
| [addYears(int value)](#addYears-int-) | Προσθέτει τον καθορισμένο αριθμό ετών στην τιμή αυτού του αντικειμένου. |
| [compareTo(DateTime value)](#compareTo-com.aspose.diagram.DateTime-) | Συγκρίνει την τιμή αυτού του αντικειμένου με μια καθορισμένη τιμή DateTime και επιστρέφει έναν ακέραιο που υποδεικνύει εάν αυτό το αντικείμενο είναι νωρίτερα, το ίδιο ή αργότερα από την καθορισμένη τιμή DateTime. |
| [compareTo(Object value)](#compareTo-java.lang.Object-) | Συγκρίνει την τιμή αυτού του αντικειμένου με ένα καθορισμένο αντικείμενο που περιέχει μια καθορισμένη τιμή DateTime και επιστρέφει έναν ακέραιο που υποδεικνύει εάν αυτό το αντικείμενο είναι νωρίτερα, το ίδιο ή αργότερα από την καθορισμένη τιμή DateTime. |
| [equals(Object value)](#equals-java.lang.Object-) | Επιστρέφει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο είναι ίσο με ένα καθορισμένο αντικείμενο. |
| [getClass()](#getClass--) |  |
| [getDay()](#getDay--) | Αποκτά την ημέρα του μήνα που αντιπροσωπεύεται από αυτό το αντικείμενο. |
| [getDayOfWeek()](#getDayOfWeek--) | Αποκτά την ημέρα της εβδομάδας που αντιπροσωπεύεται από αυτό το αντικείμενο. |
| [getDayOfYear()](#getDayOfYear--) | Αποκτά την ημέρα του έτους που αντιπροσωπεύεται από αυτό το αντικείμενο. |
| [getHour()](#getHour--) | Αποκτά το στοιχείο ώρας της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο. |
| [getMillisecond()](#getMillisecond--) | Αποκτά το στοιχείο χιλιοστών του δευτερολέπτου της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο. |
| [getMinute()](#getMinute--) | Αποκτά το στοιχείο λεπτού της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο. |
| [getMonth()](#getMonth--) | Αποκτά το στοιχείο μήνα της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο. |
| [getNow()](#getNow--) | Αποκτά ένα αντικείμενο DateTime που είναι ορισμένο στην τρέχουσα ημερομηνία και ώρα σε αυτόν τον υπολογιστή, εκφρασμένο ως τοπική ώρα. |
| [getSecond()](#getSecond--) | Αποκτά το στοιχείο δευτερολέπτου της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο. |
| [getYear()](#getYear--) | Αποκτά το στοιχείο έτους της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο. |
| [hashCode()](#hashCode--) | Επιστρέφει τον κωδικό κατακερματισμού για αυτό το αντικείμενο. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toCalendar()](#toCalendar--) | Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime σε αντικείμενο Calendar. |
| [toDate()](#toDate--) | Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime σε αντικείμενο Date. |
| [toLocalTime()](#toLocalTime--) | Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime σε τοπική ώρα. |
| [toString()](#toString--) | Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime στην ισοδύναμη αναπαράσταση συμβολοσειράς. |
| [toUniversalTime()](#toUniversalTime--) | Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime σε Συντονισμένο Παγκόσμιο Χρόνο (UTC). |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DateTime(int year, int month, int day) {#DateTime-int-int-int-}
```
public DateTime(int year, int month, int day)
```


Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο έτος, μήνα και ημέρα.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| έτος | int | Το έτος (1 έως 9999). |
| μήνας | int | Ο μήνας (1 έως 12). |
| ημέρα | int | Η ημέρα (1 έως τον αριθμό των ημερών στο μήνα). |

### DateTime(int year, int month, int day, int hour, int minute, int second) {#DateTime-int-int-int-int-int-int-}
```
public DateTime(int year, int month, int day, int hour, int minute, int second)
```


Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο έτος, μήνα, ημέρα, ώρα, λεπτό και δευτερόλεπτο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| έτος | int | Το έτος (1 έως 9999). |
| μήνας | int | Ο μήνας (1 έως 12). |
| ημέρα | int | Η ημέρα (1 έως τον αριθμό των ημερών στο μήνα). |
| ώρα | int | Οι ώρες (0 έως 23). |
| λεπτό | int | Τα λεπτά (0 έως 59). |
| δευτερόλεπτο | int | Τα δευτερόλεπτα (0 έως 59). |

### DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond) {#DateTime-int-int-int-int-int-int-int-}
```
public DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond)
```


Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο έτος, μήνα, ημέρα, ώρα, λεπτό, δευτερόλεπτο και χιλιοστό του δευτερολέπτου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| έτος | int | Το έτος (1 έως 9999). |
| μήνας | int | Ο μήνας (1 έως 12). |
| ημέρα | int | Η ημέρα (1 έως τον αριθμό των ημερών στο μήνα). |
| ώρα | int | Οι ώρες (0 έως 23). |
| λεπτό | int | Τα λεπτά (0 έως 59). |
| δευτερόλεπτο | int | Τα δευτερόλεπτα (0 έως 59). |
| χιλιοστό του δευτερολέπτου | int | Τα χιλιοστά του δευτερολέπτου (0 έως 999). |

### DateTime(Date date) {#DateTime-java.util.Date-}
```
public DateTime(Date date)
```


Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο αντικείμενο Date.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ημερομηνία | java.util.Date | Το αντικείμενο Date |

### DateTime(Calendar cld) {#DateTime-java.util.Calendar-}
```
public DateTime(Calendar cld)
```


Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου DateTime με το καθορισμένο αντικείμενο Calendar.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| cld | java.util.Calendar | Το αντικείμενο Calendar |

### addDays(double value) {#addDays-double-}
```
public DateTime addDays(double value)
```


Προσθέτει τον καθορισμένο αριθμό ημερών στην τιμή αυτού του στιγμιότυπου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | double | Ένας αριθμός ολόκληρων και κλασματικών ημερών. Η παράμετρος value μπορεί να είναι αρνητική ή θετική. |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of days represented by value.
### addHours(double value) {#addHours-double-}
```
public DateTime addHours(double value)
```


Προσθέτει τον καθορισμένο αριθμό ωρών στην τιμή αυτού του στιγμιότυπου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | double | Ένας αριθμός ολόκληρων και κλασματικών ωρών. Η παράμετρος value μπορεί να είναι αρνητική ή θετική. |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of hours represented by value.
### addMilliseconds(double value) {#addMilliseconds-double-}
```
public DateTime addMilliseconds(double value)
```


Προσθέτει τον καθορισμένο αριθμό χιλιοστών του δευτερολέπτου στην τιμή αυτού του στιγμιότυπου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | double | Ένας αριθμός ολόκληρων και κλασματικών χιλιοστών του δευτερολέπτου. Η παράμετρος value μπορεί να είναι αρνητική ή θετική. Σημειώστε ότι αυτή η τιμή στρογγυλοποιείται στον πλησιέστερο ακέραιο. |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of milliseconds represented by value.
### addMinutes(double value) {#addMinutes-double-}
```
public DateTime addMinutes(double value)
```


Προσθέτει τον καθορισμένο αριθμό λεπτών στην τιμή αυτού του αντικειμένου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | double | Ένας αριθμός ολόκληρων και κλασματικών λεπτών. Η παράμετρος value μπορεί να είναι αρνητική ή θετική. |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of minutes represented by value.
### addMonths(int months) {#addMonths-int-}
```
public DateTime addMonths(int months)
```


Προσθέτει τον καθορισμένο αριθμό μηνών στην τιμή αυτού του αντικειμένου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| μήνες | int | Ένας αριθμός μηνών. Η παράμετρος months μπορεί να είναι αρνητική ή θετική. |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and months.
### addSeconds(double value) {#addSeconds-double-}
```
public DateTime addSeconds(double value)
```


Προσθέτει τον καθορισμένο αριθμό δευτερολέπτων στην τιμή αυτού του αντικειμένου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | double | Ένας αριθμός ολόκληρων και κλασματικών δευτερολέπτων. Η παράμετρος value μπορεί να είναι αρνητική ή θετική. |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of seconds represented by value.
### addYears(int value) {#addYears-int-}
```
public DateTime addYears(int value)
```


Προσθέτει τον καθορισμένο αριθμό ετών στην τιμή αυτού του αντικειμένου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int | Μερικά χρόνια. Η παράμετρος value μπορεί να είναι αρνητική ή θετική. |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of years represented by value.
### compareTo(DateTime value) {#compareTo-com.aspose.diagram.DateTime-}
```
public int compareTo(DateTime value)
```


Συγκρίνει την τιμή αυτού του αντικειμένου με μια καθορισμένη τιμή DateTime και επιστρέφει έναν ακέραιο που υποδεικνύει εάν αυτό το αντικείμενο είναι νωρίτερα, το ίδιο ή αργότερα από την καθορισμένη τιμή DateTime.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) | Ένα αντικείμενο DateTime για σύγκριση. |

**Returns:**
int - Ένας υπογεγραμμένος αριθμός που υποδεικνύει τις σχετικές τιμές αυτού του αντικειμένου και της παραμέτρου value. Περιγραφή τιμής Μικρότερο του μηδενός Αυτό το αντικείμενο είναι νωρίτερο από την value. Μηδέν Αυτό το αντικείμενο είναι ίσο με την value. Μεγαλύτερο του μηδενός Αυτό το αντικείμενο είναι μεταγενέστερο από την value.
### compareTo(Object value) {#compareTo-java.lang.Object-}
```
public int compareTo(Object value)
```


Συγκρίνει την τιμή αυτού του αντικειμένου με ένα καθορισμένο αντικείμενο που περιέχει μια καθορισμένη τιμή DateTime και επιστρέφει έναν ακέραιο που υποδεικνύει εάν αυτό το αντικείμενο είναι νωρίτερα, το ίδιο ή αργότερα από την καθορισμένη τιμή DateTime.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Object | Ένα κουβασμένο αντικείμενο DateTime για σύγκριση, ή null. |

**Returns:**
int - Ένας υπογεγραμμένος αριθμός που υποδεικνύει τις σχετικές τιμές αυτού του αντικειμένου και της value. Περιγραφή τιμής Μικρότερο του μηδενός Αυτό το αντικείμενο είναι νωρίτερο από την value. Μηδέν Αυτό το αντικείμενο είναι ίσο με την value. Μεγαλύτερο του μηδενός Αυτό το αντικείμενο είναι μεταγενέστερο από την value, ή η value είναι null.
### equals(Object value) {#equals-java.lang.Object-}
```
public boolean equals(Object value)
```


Επιστρέφει μια τιμή που υποδεικνύει εάν αυτό το αντικείμενο είναι ίσο με ένα καθορισμένο αντικείμενο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Object | Ένα αντικείμενο για σύγκριση με αυτό το αντικείμενο. |

**Returns:**
boolean - true εάν η value είναι μια παρουσία του DateTime και ισούται με την τιμή αυτού του αντικειμένου· διαφορετικά, false.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDay() {#getDay--}
```
public int getDay()
```


Αποκτά την ημέρα του μήνα που αντιπροσωπεύεται από αυτό το αντικείμενο.

**Returns:**
int - Το στοιχείο ημέρας, εκφρασμένο ως τιμή μεταξύ 1 και 31.
### getDayOfWeek() {#getDayOfWeek--}
```
public int getDayOfWeek()
```


Αποκτά την ημέρα της εβδομάδας που αντιπροσωπεύεται από αυτό το αντικείμενο.

**Returns:**
int - η ημέρα της εβδομάδας αυτής της τιμής DateTime.
### getDayOfYear() {#getDayOfYear--}
```
public int getDayOfYear()
```


Αποκτά την ημέρα του έτους που αντιπροσωπεύεται από αυτό το αντικείμενο.

**Returns:**
int - Η ημέρα του έτους, εκφρασμένη ως τιμή μεταξύ 1 και 366.
### getHour() {#getHour--}
```
public int getHour()
```


Αποκτά το στοιχείο ώρας της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο.

**Returns:**
int - Το στοιχείο ώρας, εκφρασμένο ως τιμή μεταξύ 0 και 23.
### getMillisecond() {#getMillisecond--}
```
public int getMillisecond()
```


Αποκτά το στοιχείο χιλιοστών του δευτερολέπτου της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο.

**Returns:**
int - Το στοιχείο χιλιοστών, εκφρασμένο ως τιμή μεταξύ 0 και 999.
### getMinute() {#getMinute--}
```
public int getMinute()
```


Αποκτά το στοιχείο λεπτού της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο.

**Returns:**
int - Το στοιχείο λεπτών, εκφρασμένο ως τιμή μεταξύ 0 και 59.
### getMonth() {#getMonth--}
```
public int getMonth()
```


Αποκτά το στοιχείο μήνα της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο.

**Returns:**
int - Το στοιχείο μήνα, εκφρασμένο ως τιμή μεταξύ 1 και 12.
### getNow() {#getNow--}
```
public static DateTime getNow()
```


Αποκτά ένα αντικείμενο DateTime που είναι ορισμένο στην τρέχουσα ημερομηνία και ώρα σε αυτόν τον υπολογιστή, εκφρασμένο ως τοπική ώρα.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the current local date and time.
### getSecond() {#getSecond--}
```
public int getSecond()
```


Αποκτά το στοιχείο δευτερολέπτου της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο.

**Returns:**
int - Τα δευτερόλεπτα, μεταξύ 0 και 59.
### getYear() {#getYear--}
```
public int getYear()
```


Αποκτά το στοιχείο έτους της ημερομηνίας που αντιπροσωπεύεται από αυτό το αντικείμενο.

**Returns:**
int - Το έτος, μεταξύ 1 και 9999.
### hashCode() {#hashCode--}
```
public int hashCode()
```


Επιστρέφει τον κωδικό κατακερματισμού για αυτό το αντικείμενο.

**Returns:**
int - Ένας 32-bit υπογεγραμμένος ακέραιος κωδικός κατακερματισμού.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### toCalendar() {#toCalendar--}
```
public Calendar toCalendar()
```


Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime σε αντικείμενο Calendar.

**Returns:**
[Calendar](../../java.util/calendar) - Calendar object
### toDate() {#toDate--}
```
public Date toDate()
```


Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime σε αντικείμενο Date.

**Returns:**
java.util.Date - Αντικείμενο Date
### toLocalTime() {#toLocalTime--}
```
public DateTime toLocalTime()
```


Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime σε τοπική ώρα.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object of local
### toString() {#toString--}
```
public String toString()
```


Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime στην ισοδύναμη αναπαράσταση συμβολοσειράς.

**Returns:**
java.lang.String - Μία αναπαράσταση συμβολοσειράς της τιμής του τρέχοντος αντικειμένου DateTime.
### toUniversalTime() {#toUniversalTime--}
```
public DateTime toUniversalTime()
```


Μετατρέπει την τιμή του τρέχοντος αντικειμένου DateTime σε Συντονισμένο Παγκόσμιο Χρόνο (UTC).

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object of UTC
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

