---
title: "DataColumn"
second_title: "Aspose.Diagram for Java API Reference"
description: "Visio उपयोगकर्ता इंटरफ़ेस में External Data विंडो में डेटा कॉलम कैसे दिखता है, इसे परिभाषित करता है और कॉलम के डेटा को उसके डेटा प्रकार और स्वरूपण को परिभाषित करके योग्य बनाता है।"
type: docs
weight: 113
url: /hi/java/com.aspose.diagram/datacolumn/
---

**Inheritance:**
java.lang.Object
```
public class DataColumn
```

Visio उपयोगकर्ता इंटरफ़ेस में External Data विंडो में डेटा कॉलम कैसे दिखता है, इसे परिभाषित करता है और कॉलम के डेटा को उसके डेटा प्रकार और स्वरूपण को परिभाषित करके योग्य बनाता है।
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [DataColumn()](#DataColumn--) | कंस्ट्रक्टर। |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendar()](#getCalendar--) | डेटा कॉलम का कैलेंडर आईडी। |
| [getClass()](#getClass--) |  |
| [getColumnNameID()](#getColumnNameID--) | डेटा कॉलम का बाहरी नाम। |
| [getCurrency()](#getCurrency--) | डेटा कॉलम का मुद्रा आईडी। |
| [getDataType()](#getDataType--) | डेटा कॉलम में डेटा का प्रकार। |
| [getDegree()](#getDegree--) | इकाइयों की डिग्री (पावर) को निर्दिष्ट करता है, उदाहरण के लिए वर्ग या घन। |
| [getDisplayOrder()](#getDisplayOrder--) | बाहरी डेटा विंडो में डेटा कॉलम की प्रदर्शित स्थिति को परिभाषित करता है, सबसे बाएँ कॉलम (0) से सबसे दाएँ कॉलम (सबसे बड़ा मान) तक। |
| [getDisplayWidth()](#getDisplayWidth--) | बाहरी डेटा विंडो में डेटा कॉलम की चौड़ाई। |
| [getHyperlink()](#getHyperlink--) | जब आकार डेटा से जुड़ा हो तो डेटा कॉलम आकार में हाइपरलिंक बनाता है या नहीं। |
| [getLabel()](#getLabel--) | डेटा कॉलम का लेबल। |
| [getLangID()](#getLangID--) | डेटा कॉलम की भाषा आईडी। |
| [getMapped()](#getMapped--) | निर्दिष्ट करता है कि कॉलम बाहरी डेटा विंडो में दिखाई देता है या नहीं। |
| [getName()](#getName--) | डेटा कॉलम का आंतरिक नाम। |
| [getOrigLabel()](#getOrigLabel--) | आधारभूत ADO इंटरफ़ेस द्वारा Visio को लौटाया गया कॉलम लेबल। |
| [getUnitType()](#getUnitType--) | डेटा कॉलम में डेटा का इकाई प्रकार। |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCalendar(int value)](#setCalendar-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें \{@link DataColumn\#(getCalendar() & 0xFFFF)\} |
| [setColumnNameID(String value)](#setColumnNameID-java.lang.String-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getColumnNameID()](../../com.aspose.diagram/datacolumn\#getColumnNameID--) |
| [setCurrency(int value)](#setCurrency-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें \{@link DataColumn\#(getCurrency() & 0xFFFF)\} |
| [setDataType(int value)](#setDataType-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें \{@link DataColumn\#(getDataType() & 0xFFFF)\} |
| [setDegree(long value)](#setDegree-long-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getDegree()](../../com.aspose.diagram/datacolumn\#getDegree--) |
| [setDisplayOrder(long value)](#setDisplayOrder-long-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getDisplayOrder()](../../com.aspose.diagram/datacolumn\#getDisplayOrder--) |
| [setDisplayWidth(long value)](#setDisplayWidth-long-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getDisplayWidth()](../../com.aspose.diagram/datacolumn\#getDisplayWidth--) |
| [setHyperlink(int value)](#setHyperlink-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getHyperlink()](../../com.aspose.diagram/datacolumn\#getHyperlink--) |
| [setLabel(String value)](#setLabel-java.lang.String-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getLabel()](../../com.aspose.diagram/datacolumn\#getLabel--) |
| [setLangID(long value)](#setLangID-long-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getLangID()](../../com.aspose.diagram/datacolumn\#getLangID--) |
| [setMapped(int value)](#setMapped-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getMapped()](../../com.aspose.diagram/datacolumn\#getMapped--) |
| [setName(String value)](#setName-java.lang.String-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getName()](../../com.aspose.diagram/datacolumn\#getName--) |
| [setOrigLabel(String value)](#setOrigLabel-java.lang.String-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getOrigLabel()](../../com.aspose.diagram/datacolumn\#getOrigLabel--) |
| [setUnitType(String value)](#setUnitType-java.lang.String-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getUnitType()](../../com.aspose.diagram/datacolumn\#getUnitType--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DataColumn() {#DataColumn--}
```
public DataColumn()
```


कंस्ट्रक्टर।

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
### getCalendar() {#getCalendar--}
```
public int getCalendar()
```


डेटा कॉलम का कैलेंडर आईडी।

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColumnNameID() {#getColumnNameID--}
```
public String getColumnNameID()
```


डेटा कॉलम का बाहरी नाम। यह बाहरी डेटा विंडो में शीर्षकों और डेटा ग्राफ़िक्स में लेबल में दिखाई देता है।

**Returns:**
java.lang.String
### getCurrency() {#getCurrency--}
```
public int getCurrency()
```


डेटा कॉलम का मुद्रा आईडी।

**Returns:**
int
### getDataType() {#getDataType--}
```
public int getDataType()
```


डेटा कॉलम में डेटा का प्रकार।

**Returns:**
int
### getDegree() {#getDegree--}
```
public long getDegree()
```


इकाइयों की डिग्री (पावर) निर्दिष्ट करता है, उदाहरण के लिए वर्ग या घन। डिफ़ॉल्ट (गुण नहीं होने पर) 1 है।

**Returns:**
long
### getDisplayOrder() {#getDisplayOrder--}
```
public long getDisplayOrder()
```


बाहरी डेटा विंडो में डेटा कॉलम की प्रदर्शित स्थिति को परिभाषित करता है, सबसे बाएँ कॉलम (0) से सबसे दाएँ कॉलम (सबसे बड़ा मान) तक।

**Returns:**
long
### getDisplayWidth() {#getDisplayWidth--}
```
public long getDisplayWidth()
```


बाहरी डेटा विंडो में डेटा कॉलम की चौड़ाई।

**Returns:**
long
### getHyperlink() {#getHyperlink--}
```
public int getHyperlink()
```


जब आकार डेटा से जुड़ा हो तो डेटा कॉलम आकार में हाइपरलिंक बनाता है या नहीं।

**Returns:**
int
### getLabel() {#getLabel--}
```
public String getLabel()
```


डेटा कॉलम का लेबल।

**Returns:**
java.lang.String
### getLangID() {#getLangID--}
```
public long getLangID()
```


डेटा कॉलम की भाषा आईडी।

**Returns:**
long
### getMapped() {#getMapped--}
```
public int getMapped()
```


निर्दिष्ट करता है कि कॉलम बाहरी डेटा विंडो में दिखाई देता है या नहीं। कॉलम को दिखाई देने के लिए True (1); न दिखने के लिए false (0)। डिफ़ॉल्ट (गुण नहीं होने पर) कॉलम को दिखाई देने के लिए है।

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


डेटा कॉलम का आंतरिक नाम। जब आकार को डेटा पंक्ति से जोड़ा जाता है, तो आकार में जोड़े गए shape-data आइटम (कस्टम प्रॉपर्टी) के पंक्ति नाम के रूप में उपयोग होता है।

**Returns:**
java.lang.String
### getOrigLabel() {#getOrigLabel--}
```
public String getOrigLabel()
```


आधारभूत ADO इंटरफ़ेस द्वारा Visio को लौटाया गया कॉलम लेबल।

**Returns:**
java.lang.String
### getUnitType() {#getUnitType--}
```
public String getUnitType()
```


डेटा कॉलम में डेटा का इकाई प्रकार।

**Returns:**
java.lang.String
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




### setCalendar(int value) {#setCalendar-int-}
```
public void setCalendar(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें \{@link DataColumn\#(getCalendar() & 0xFFFF)\}

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setColumnNameID(String value) {#setColumnNameID-java.lang.String-}
```
public void setColumnNameID(String value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getColumnNameID()](../../com.aspose.diagram/datacolumn\#getColumnNameID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setCurrency(int value) {#setCurrency-int-}
```
public void setCurrency(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें \{@link DataColumn\#(getCurrency() & 0xFFFF)\}

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setDataType(int value) {#setDataType-int-}
```
public void setDataType(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें \{@link DataColumn\#(getDataType() & 0xFFFF)\}

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setDegree(long value) {#setDegree-long-}
```
public void setDegree(long value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getDegree()](../../com.aspose.diagram/datacolumn\#getDegree--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | long |  |

### setDisplayOrder(long value) {#setDisplayOrder-long-}
```
public void setDisplayOrder(long value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getDisplayOrder()](../../com.aspose.diagram/datacolumn\#getDisplayOrder--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | long |  |

### setDisplayWidth(long value) {#setDisplayWidth-long-}
```
public void setDisplayWidth(long value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getDisplayWidth()](../../com.aspose.diagram/datacolumn\#getDisplayWidth--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | long |  |

### setHyperlink(int value) {#setHyperlink-int-}
```
public void setHyperlink(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getHyperlink()](../../com.aspose.diagram/datacolumn\#getHyperlink--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setLabel(String value) {#setLabel-java.lang.String-}
```
public void setLabel(String value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getLabel()](../../com.aspose.diagram/datacolumn\#getLabel--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setLangID(long value) {#setLangID-long-}
```
public void setLangID(long value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getLangID()](../../com.aspose.diagram/datacolumn\#getLangID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | long |  |

### setMapped(int value) {#setMapped-int-}
```
public void setMapped(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getMapped()](../../com.aspose.diagram/datacolumn\#getMapped--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getName()](../../com.aspose.diagram/datacolumn\#getName--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setOrigLabel(String value) {#setOrigLabel-java.lang.String-}
```
public void setOrigLabel(String value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getOrigLabel()](../../com.aspose.diagram/datacolumn\#getOrigLabel--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setUnitType(String value) {#setUnitType-java.lang.String-}
```
public void setUnitType(String value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getUnitType()](../../com.aspose.diagram/datacolumn\#getUnitType--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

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

