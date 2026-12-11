---
title: "DateTime"
second_title: "Aspose.Diagram for Java API Reference"
description: "एक क्षण को दर्शाता है जो आमतौर पर एक तिथि और दिन के समय के रूप में व्यक्त किया जाता है।"
type: docs
weight: 120
url: /hi/java/com.aspose.diagram/datetime/
---

**Inheritance:**
java.lang.Object
```
public class DateTime
```

समय का एक क्षण दर्शाता है, आमतौर पर इसे तिथि और दिन के समय के रूप में व्यक्त किया जाता है।
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [DateTime(int year, int month, int day)](#DateTime-int-int-int-) | DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट वर्ष, माह और दिन के साथ आरंभ करता है। |
| [DateTime(int year, int month, int day, int hour, int minute, int second)](#DateTime-int-int-int-int-int-int-) | DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट वर्ष, माह, दिन, घंटा, मिनट और सेकंड के साथ आरंभ करता है। |
| [DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond)](#DateTime-int-int-int-int-int-int-int-) | DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट वर्ष, माह, दिन, घंटा, मिनट, सेकंड और मिलीसेकंड के साथ आरंभ करता है। |
| [DateTime(Date date)](#DateTime-java.util.Date-) | DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट Date ऑब्जेक्ट के साथ आरंभ करता है |
| [DateTime(Calendar cld)](#DateTime-java.util.Calendar-) | DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट Calendar ऑब्जेक्ट के साथ आरंभ करता है |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [addDays(double value)](#addDays-double-) | इस उदाहरण के मान में निर्दिष्ट संख्या के दिनों को जोड़ता है। |
| [addHours(double value)](#addHours-double-) | इस उदाहरण के मान में निर्दिष्ट संख्या के घंटों को जोड़ता है। |
| [addMilliseconds(double value)](#addMilliseconds-double-) | इस उदाहरण के मान में निर्दिष्ट संख्या के मिलीसेकंड को जोड़ता है। |
| [addMinutes(double value)](#addMinutes-double-) | इस उदाहरण के मान में निर्दिष्ट मिनटों की संख्या जोड़ता है। |
| [addMonths(int months)](#addMonths-int-) | इस उदाहरण के मान में निर्दिष्ट महीनों की संख्या जोड़ता है। |
| [addSeconds(double value)](#addSeconds-double-) | इस उदाहरण के मान में निर्दिष्ट सेकंडों की संख्या जोड़ता है। |
| [addYears(int value)](#addYears-int-) | इस उदाहरण के मान में निर्दिष्ट वर्षों की संख्या जोड़ता है। |
| [compareTo(DateTime value)](#compareTo-com.aspose.diagram.DateTime-) | इस उदाहरण के मान की तुलना निर्दिष्ट DateTime मान से करता है और एक पूर्णांक लौटाता है जो दर्शाता है कि यह उदाहरण पहले है, समान है, या बाद में है। |
| [compareTo(Object value)](#compareTo-java.lang.Object-) | इस उदाहरण के मान की तुलना निर्दिष्ट वस्तु से करता है जिसमें निर्दिष्ट DateTime मान होता है, और एक पूर्णांक लौटाता है जो दर्शाता है कि यह उदाहरण पहले है, समान है, या बाद में है। |
| [equals(Object value)](#equals-java.lang.Object-) | एक मान लौटाता है जो दर्शाता है कि यह उदाहरण निर्दिष्ट वस्तु के बराबर है या नहीं। |
| [getClass()](#getClass--) |  |
| [getDay()](#getDay--) | इस उदाहरण द्वारा दर्शाए गए महीने का दिन प्राप्त करता है। |
| [getDayOfWeek()](#getDayOfWeek--) | इस उदाहरण द्वारा दर्शाए गए सप्ताह का दिन प्राप्त करता है। |
| [getDayOfYear()](#getDayOfYear--) | इस उदाहरण द्वारा दर्शाए गए वर्ष का दिन प्राप्त करता है। |
| [getHour()](#getHour--) | इस उदाहरण द्वारा दर्शाए गए तिथि का घंटा घटक प्राप्त करता है। |
| [getMillisecond()](#getMillisecond--) | इस उदाहरण द्वारा दर्शाए गए तिथि का मिलीसेकंड घटक प्राप्त करता है। |
| [getMinute()](#getMinute--) | इस उदाहरण द्वारा दर्शाए गए तिथि का मिनट घटक प्राप्त करता है। |
| [getMonth()](#getMonth--) | इस उदाहरण द्वारा दर्शाए गए तिथि का महीना घटक प्राप्त करता है। |
| [getNow()](#getNow--) | एक DateTime ऑब्जेक्ट प्राप्त करता है जो इस कंप्यूटर पर वर्तमान तिथि और समय पर सेट होता है, स्थानीय समय के रूप में व्यक्त किया गया। |
| [getSecond()](#getSecond--) | इस उदाहरण द्वारा दर्शाए गए तिथि का सेकंड घटक प्राप्त करता है। |
| [getYear()](#getYear--) | इस उदाहरण द्वारा दर्शाए गए तिथि का वर्ष घटक प्राप्त करता है। |
| [hashCode()](#hashCode--) | इस उदाहरण के लिए हैश कोड लौटाता है। |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toCalendar()](#toCalendar--) | वर्तमान DateTime ऑब्जेक्ट के मान को Calendar ऑब्जेक्ट में परिवर्तित करता है। |
| [toDate()](#toDate--) | वर्तमान DateTime ऑब्जेक्ट के मान को Date ऑब्जेक्ट में परिवर्तित करता है। |
| [toLocalTime()](#toLocalTime--) | वर्तमान DateTime ऑब्जेक्ट के मान को स्थानीय समय में परिवर्तित करता है। |
| [toString()](#toString--) | वर्तमान DateTime ऑब्जेक्ट के मान को उसके समतुल्य स्ट्रिंग प्रतिनिधित्व में परिवर्तित करता है। |
| [toUniversalTime()](#toUniversalTime--) | वर्तमान DateTime ऑब्जेक्ट के मान को समन्वित सार्वभौमिक समय (UTC) में परिवर्तित करता है। |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DateTime(int year, int month, int day) {#DateTime-int-int-int-}
```
public DateTime(int year, int month, int day)
```


DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट वर्ष, माह और दिन के साथ आरंभ करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| वर्ष | int | वर्ष (1 से 9999 तक)। |
| महीना | int | महीना (1 से 12)। |
| दिन | int | दिन (1 से महीने में दिनों की संख्या तक)। |

### DateTime(int year, int month, int day, int hour, int minute, int second) {#DateTime-int-int-int-int-int-int-}
```
public DateTime(int year, int month, int day, int hour, int minute, int second)
```


DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट वर्ष, माह, दिन, घंटा, मिनट और सेकंड के साथ आरंभ करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| वर्ष | int | वर्ष (1 से 9999 तक)। |
| महीना | int | महीना (1 से 12)। |
| दिन | int | दिन (1 से महीने में दिनों की संख्या तक)। |
| घंटा | int | घंटे (0 से 23)। |
| मिनट | int | मिनट (0 से 59)। |
| सेकंड | int | सेकंड (0 से 59)। |

### DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond) {#DateTime-int-int-int-int-int-int-int-}
```
public DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond)
```


DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट वर्ष, माह, दिन, घंटा, मिनट, सेकंड और मिलीसेकंड के साथ आरंभ करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| वर्ष | int | वर्ष (1 से 9999 तक)। |
| महीना | int | महीना (1 से 12)। |
| दिन | int | दिन (1 से महीने में दिनों की संख्या तक)। |
| घंटा | int | घंटे (0 से 23)। |
| मिनट | int | मिनट (0 से 59)। |
| सेकंड | int | सेकंड (0 से 59)। |
| मिलीसेकंड | int | मिलीसेकंड (0 से 999)। |

### DateTime(Date date) {#DateTime-java.util.Date-}
```
public DateTime(Date date)
```


DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट Date ऑब्जेक्ट के साथ आरंभ करता है

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| तारीख | java.util.Date | Date ऑब्जेक्ट |

### DateTime(Calendar cld) {#DateTime-java.util.Calendar-}
```
public DateTime(Calendar cld)
```


DateTime ऑब्जेक्ट का नया उदाहरण निर्दिष्ट Calendar ऑब्जेक्ट के साथ आरंभ करता है

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| cld | java.util.Calendar | Calendar ऑब्जेक्ट |

### addDays(double value) {#addDays-double-}
```
public DateTime addDays(double value)
```


इस उदाहरण के मान में निर्दिष्ट संख्या के दिनों को जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double | पूर्ण और अंशीय दिनों की संख्या। मान पैरामीटर नकारात्मक या सकारात्मक हो सकता है। |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of days represented by value.
### addHours(double value) {#addHours-double-}
```
public DateTime addHours(double value)
```


इस उदाहरण के मान में निर्दिष्ट संख्या के घंटों को जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double | पूर्ण और अंशीय घंटों की संख्या। मान पैरामीटर नकारात्मक या सकारात्मक हो सकता है। |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of hours represented by value.
### addMilliseconds(double value) {#addMilliseconds-double-}
```
public DateTime addMilliseconds(double value)
```


इस उदाहरण के मान में निर्दिष्ट संख्या के मिलीसेकंड को जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double | पूर्ण और अंशीय मिलीसेकंड की संख्या। मान पैरामीटर नकारात्मक या सकारात्मक हो सकता है। ध्यान दें कि यह मान निकटतम पूर्णांक में गोल किया जाता है। |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of milliseconds represented by value.
### addMinutes(double value) {#addMinutes-double-}
```
public DateTime addMinutes(double value)
```


इस उदाहरण के मान में निर्दिष्ट मिनटों की संख्या जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double | पूर्ण और अंशीय मिनटों की संख्या। मान पैरामीटर नकारात्मक या सकारात्मक हो सकता है। |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of minutes represented by value.
### addMonths(int months) {#addMonths-int-}
```
public DateTime addMonths(int months)
```


इस उदाहरण के मान में निर्दिष्ट महीनों की संख्या जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| महीने | int | महीनों की संख्या। months पैरामीटर नकारात्मक या सकारात्मक हो सकता है। |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and months.
### addSeconds(double value) {#addSeconds-double-}
```
public DateTime addSeconds(double value)
```


इस उदाहरण के मान में निर्दिष्ट सेकंडों की संख्या जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double | पूर्ण और अंशीय सेकंड की संख्या। मान पैरामीटर नकारात्मक या सकारात्मक हो सकता है। |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of seconds represented by value.
### addYears(int value) {#addYears-int-}
```
public DateTime addYears(int value)
```


इस उदाहरण के मान में निर्दिष्ट वर्षों की संख्या जोड़ता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int | कई वर्षों की संख्या। value पैरामीटर नकारात्मक या सकारात्मक हो सकता है। |

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the sum of the date and time represented by this instance and the number of years represented by value.
### compareTo(DateTime value) {#compareTo-com.aspose.diagram.DateTime-}
```
public int compareTo(DateTime value)
```


इस उदाहरण के मान की तुलना निर्दिष्ट DateTime मान से करता है और एक पूर्णांक लौटाता है जो दर्शाता है कि यह उदाहरण पहले है, समान है, या बाद में है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) | तुलना करने के लिए एक DateTime ऑब्जेक्ट। |

**Returns:**
int - इस उदाहरण और value पैरामीटर के सापेक्ष मान दर्शाने वाला एक साइन्ड नंबर। मान विवरण शून्य से कम यह उदाहरण value से पहले है। शून्य यह उदाहरण value के समान है। शून्य से अधिक यह उदाहरण value के बाद है।
### compareTo(Object value) {#compareTo-java.lang.Object-}
```
public int compareTo(Object value)
```


इस उदाहरण के मान की तुलना निर्दिष्ट वस्तु से करता है जिसमें निर्दिष्ट DateTime मान होता है, और एक पूर्णांक लौटाता है जो दर्शाता है कि यह उदाहरण पहले है, समान है, या बाद में है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.Object | तुलना करने के लिए एक बॉक्स्ड DateTime ऑब्जेक्ट, या null। |

**Returns:**
int - इस उदाहरण और value के सापेक्ष मान दर्शाने वाला एक साइन्ड नंबर। मान विवरण शून्य से कम यह उदाहरण value से पहले है। शून्य यह उदाहरण value के समान है। शून्य से अधिक यह उदाहरण value के बाद है, या value null है।
### equals(Object value) {#equals-java.lang.Object-}
```
public boolean equals(Object value)
```


एक मान लौटाता है जो दर्शाता है कि यह उदाहरण निर्दिष्ट वस्तु के बराबर है या नहीं।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.Object | इस उदाहरण से तुलना करने के लिए एक ऑब्जेक्ट। |

**Returns:**
boolean - true यदि value DateTime का एक उदाहरण है और इस उदाहरण के मान के बराबर है; अन्यथा, false।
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


इस उदाहरण द्वारा दर्शाए गए महीने का दिन प्राप्त करता है।

**Returns:**
int - दिन घटक, जो 1 से 31 के बीच के मान के रूप में व्यक्त किया जाता है।
### getDayOfWeek() {#getDayOfWeek--}
```
public int getDayOfWeek()
```


इस उदाहरण द्वारा दर्शाए गए सप्ताह का दिन प्राप्त करता है।

**Returns:**
int - इस DateTime मान का सप्ताह का दिन।
### getDayOfYear() {#getDayOfYear--}
```
public int getDayOfYear()
```


इस उदाहरण द्वारा दर्शाए गए वर्ष का दिन प्राप्त करता है।

**Returns:**
int - वर्ष का दिन, जो 1 से 366 के बीच के मान के रूप में व्यक्त किया जाता है।
### getHour() {#getHour--}
```
public int getHour()
```


इस उदाहरण द्वारा दर्शाए गए तिथि का घंटा घटक प्राप्त करता है।

**Returns:**
int - घंटे का घटक, जो 0 से 23 के बीच के मान के रूप में व्यक्त किया जाता है।
### getMillisecond() {#getMillisecond--}
```
public int getMillisecond()
```


इस उदाहरण द्वारा दर्शाए गए तिथि का मिलीसेकंड घटक प्राप्त करता है।

**Returns:**
int - मिलीसेकंड का घटक, जो 0 से 999 के बीच के मान के रूप में व्यक्त किया जाता है।
### getMinute() {#getMinute--}
```
public int getMinute()
```


इस उदाहरण द्वारा दर्शाए गए तिथि का मिनट घटक प्राप्त करता है।

**Returns:**
int - मिनट का घटक, जो 0 से 59 के बीच के मान के रूप में व्यक्त किया जाता है।
### getMonth() {#getMonth--}
```
public int getMonth()
```


इस उदाहरण द्वारा दर्शाए गए तिथि का महीना घटक प्राप्त करता है।

**Returns:**
int - महीने का घटक, जो 1 से 12 के बीच के मान के रूप में व्यक्त किया जाता है।
### getNow() {#getNow--}
```
public static DateTime getNow()
```


एक DateTime ऑब्जेक्ट प्राप्त करता है जो इस कंप्यूटर पर वर्तमान तिथि और समय पर सेट होता है, स्थानीय समय के रूप में व्यक्त किया गया।

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object whose value is the current local date and time.
### getSecond() {#getSecond--}
```
public int getSecond()
```


इस उदाहरण द्वारा दर्शाए गए तिथि का सेकंड घटक प्राप्त करता है।

**Returns:**
int - सेकंड, जो 0 से 59 के बीच होते हैं।
### getYear() {#getYear--}
```
public int getYear()
```


इस उदाहरण द्वारा दर्शाए गए तिथि का वर्ष घटक प्राप्त करता है।

**Returns:**
int - वर्ष, जो 1 से 9999 के बीच है।
### hashCode() {#hashCode--}
```
public int hashCode()
```


इस उदाहरण के लिए हैश कोड लौटाता है।

**Returns:**
int - एक 32-बिट साइन्ड इंटेजर हैश कोड।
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


वर्तमान DateTime ऑब्जेक्ट के मान को Calendar ऑब्जेक्ट में परिवर्तित करता है।

**Returns:**
[Calendar](../../java.util/calendar) - Calendar object
### toDate() {#toDate--}
```
public Date toDate()
```


वर्तमान DateTime ऑब्जेक्ट के मान को Date ऑब्जेक्ट में परिवर्तित करता है।

**Returns:**
java.util.Date - डेट ऑब्जेक्ट
### toLocalTime() {#toLocalTime--}
```
public DateTime toLocalTime()
```


वर्तमान DateTime ऑब्जेक्ट के मान को स्थानीय समय में परिवर्तित करता है।

**Returns:**
[DateTime](../../com.aspose.diagram/datetime) - A DateTime object of local
### toString() {#toString--}
```
public String toString()
```


वर्तमान DateTime ऑब्जेक्ट के मान को उसके समतुल्य स्ट्रिंग प्रतिनिधित्व में परिवर्तित करता है।

**Returns:**
java.lang.String - वर्तमान DateTime ऑब्जेक्ट के मान का स्ट्रिंग प्रतिनिधित्व।
### toUniversalTime() {#toUniversalTime--}
```
public DateTime toUniversalTime()
```


वर्तमान DateTime ऑब्जेक्ट के मान को समन्वित सार्वभौमिक समय (UTC) में परिवर्तित करता है।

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
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

