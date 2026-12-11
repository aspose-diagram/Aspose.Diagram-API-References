---
title: "LoadOptions"
second_title: "Aspose.Diagram for Java API Reference"
description: "डायग्राम ऑब्जेक्ट में डायग्राम लोड करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।"
type: docs
weight: 250
url: /hi/java/com.aspose.diagram/loadoptions/
---

**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

डायग्राम ऑब्जेक्ट में डायग्राम लोड करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [LoadOptions()](#LoadOptions--) | डिफ़ॉल्ट मानों के साथ इस क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [LoadOptions(int format)](#LoadOptions-int-) | निर्दिष्ट फ़ॉर्मेट के साथ इस क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontConfigs()](#getFontConfigs--) | व्यक्तिगत फ़ॉन्ट कॉन्फ़िगरेशन। |
| [getInterruptMonitor()](#getInterruptMonitor--) | इंटरप्ट मॉनिटर। |
| [getLoadFilter()](#getLoadFilter--) | डेटा लोड करने के तरीके को दर्शाने के लिए फ़िल्टर। |
| [getLoadFormat()](#getLoadFormat--) | लोड किए जाने वाले डायग्राम का फ़ॉर्मेट निर्दिष्ट करता है। |
| [getLocale()](#getLocale--) | फ़ाइल लोड होने के समय डायग्राम के लिए उपयोग किया गया लोकेल। |
| [getPages()](#getPages--) | लोड किए जाने वाले पृष्ठों का इंडेक्स निर्दिष्ट करता है। |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFontConfigs(IndividualFontConfigs value)](#setFontConfigs-com.aspose.diagram.IndividualFontConfigs-) | इस गुण का विवरण देखने के लिए कृपया देखें [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--) |
| [setInterruptMonitor(AbstractInterruptMonitor value)](#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-) | इस गुण का विवरण देखने के लिए कृपया देखें [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--) |
| [setLoadFilter(LoadFilter value)](#setLoadFilter-com.aspose.diagram.LoadFilter-) | इस गुण का विवरण देखने के लिए कृपया देखें [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--) |
| [setLoadFormat(int value)](#setLoadFormat-int-) | इस गुण का विवरण देखने के लिए कृपया देखें [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--) |
| [setLocale(Locale value)](#setLocale-java.util.Locale-) | इस गुण का विवरण देखने के लिए कृपया देखें [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--) |
| [setPages(ArrayList value)](#setPages-java.util.ArrayList-) | इस गुण का विवरण देखने के लिए कृपया देखें [getPages()](../../com.aspose.diagram/loadoptions\#getPages--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


डिफ़ॉल्ट मानों के साथ इस क्लास का एक नया इंस्टेंस प्रारंभ करता है। डिफ़ॉल्ट फ़ाइल फ़ॉर्मेट को Aspose.Diagram.LoadFileFormat के रूप में सेट किया गया है।

### LoadOptions(int format) {#LoadOptions-int-}
```
public LoadOptions(int format)
```


निर्दिष्ट फ़ॉर्मेट के साथ इस क्लास का एक नया इंस्टेंस प्रारंभ करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| फ़ॉर्मेट | int | Aspose.Diagram.LoadFileFormat फ़ाइल लोड फ़ॉर्मेट। |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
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


व्यक्तिगत फ़ॉन्ट कॉन्फ़िगरेशन। केवल उस [Diagram](../../com.aspose.diagram/diagram) के लिए काम करता है जो इस [LoadOptions](../../com.aspose.diagram/loadoptions) का उपयोग करके लोड किया जाता है।

**Returns:**
[IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs)
### getInterruptMonitor() {#getInterruptMonitor--}
```
public AbstractInterruptMonitor getInterruptMonitor()
```


इंटरप्ट मॉनिटर।

**Returns:**
[AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor)
### getLoadFilter() {#getLoadFilter--}
```
public LoadFilter getLoadFilter()
```


डेटा लोड करने के तरीके को दर्शाने के लिए फ़िल्टर।

**Returns:**
[LoadFilter](../../com.aspose.diagram/loadfilter)
### getLoadFormat() {#getLoadFormat--}
```
public int getLoadFormat()
```


लोड किए जाने वाले डायग्राम का फ़ॉर्मेट निर्दिष्ट करता है। डिफ़ॉल्ट है Aspose.Diagram.LoadFileFormat। पढ़ें/लिखें Aspose.Diagram.LoadFileFormat।

**Returns:**
int
### getLocale() {#getLocale--}
```
public Locale getLocale()
```


फ़ाइल लोड होने के समय डायग्राम के लिए उपयोग किया गया लोकेल।

**Returns:**
java.util.Locale
### getPages() {#getPages--}
```
public ArrayList getPages()
```


लोड किए जाने वाले पृष्ठों का इंडेक्स निर्दिष्ट करता है।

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


इस गुण का विवरण देखने के लिए कृपया देखें [getFontConfigs()](../../com.aspose.diagram/loadoptions\#getFontConfigs--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [IndividualFontConfigs](../../com.aspose.diagram/individualfontconfigs) |  |

### setInterruptMonitor(AbstractInterruptMonitor value) {#setInterruptMonitor-com.aspose.diagram.AbstractInterruptMonitor-}
```
public void setInterruptMonitor(AbstractInterruptMonitor value)
```


इस गुण का विवरण देखने के लिए कृपया देखें [getInterruptMonitor()](../../com.aspose.diagram/loadoptions\#getInterruptMonitor--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [AbstractInterruptMonitor](../../com.aspose.diagram/abstractinterruptmonitor) |  |

### setLoadFilter(LoadFilter value) {#setLoadFilter-com.aspose.diagram.LoadFilter-}
```
public void setLoadFilter(LoadFilter value)
```


इस गुण का विवरण देखने के लिए कृपया देखें [getLoadFilter()](../../com.aspose.diagram/loadoptions\#getLoadFilter--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [LoadFilter](../../com.aspose.diagram/loadfilter) |  |

### setLoadFormat(int value) {#setLoadFormat-int-}
```
public void setLoadFormat(int value)
```


इस गुण का विवरण देखने के लिए कृपया देखें [getLoadFormat()](../../com.aspose.diagram/loadoptions\#getLoadFormat--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setLocale(Locale value) {#setLocale-java.util.Locale-}
```
public void setLocale(Locale value)
```


इस गुण का विवरण देखने के लिए कृपया देखें [getLocale()](../../com.aspose.diagram/loadoptions\#getLocale--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.util.Locale |  |

### setPages(ArrayList value) {#setPages-java.util.ArrayList-}
```
public void setPages(ArrayList value)
```


इस गुण का विवरण देखने के लिए कृपया देखें [getPages()](../../com.aspose.diagram/loadoptions\#getPages--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.util.ArrayList |  |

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

