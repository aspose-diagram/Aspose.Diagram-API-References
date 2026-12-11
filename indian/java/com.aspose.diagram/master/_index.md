---
title: "Master"
second_title: "Aspose.Diagram for Java API Reference"
description: "दस्तावेज़ के लिए एक मास्टर को परिभाषित करने वाले तत्वों को शामिल करता है।"
type: docs
weight: 257
url: /hi/java/com.aspose.diagram/master/
---

**Inheritance:**
java.lang.Object
```
public class Master
```

दस्तावेज़ के लिए master को परिभाषित करने वाले तत्व शामिल हैं। एक master स्टेंसिल पर एक आकार है जिसे आप चित्र बनाने के लिए बार‑बार उपयोग करते हैं। जब आप स्टेंसिल से किसी आकार को ड्राइंग पेज पर खींचते हैं, तो वह आकार उस master का एक उदाहरण बन जाता है, और master की एक स्थानीय प्रति दस्तावेज़ में शामिल हो जाती है।
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [Master()](#Master--) | कंस्ट्रक्टर। |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [deepClone()](#deepClone--) | इस उदाहरण की गहरी प्रति बनाता है। |
| [dispose()](#dispose--) | अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित एप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है। |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAlignName()](#getAlignName--) | निर्दिष्ट करता है कि स्टेंसिल विंडो में master का टेक्स्ट बाएँ, दाएँ या केंद्र में संरेखित है या नहीं। |
| [getBaseID()](#getBaseID--) | एक GUID (वैश्विक रूप से अद्वितीय पहचानकर्ता) जो विभिन्न दस्तावेज़ों में master की पहचान करता है। |
| [getClass()](#getClass--) |  |
| [getConnects()](#getConnects--) | ड्राइंग में दो आकारों के बीच प्रत्येक कनेक्शन के लिए एक Connect तत्व शामिल है। |
| [getHidden()](#getHidden--) | निर्दिष्ट करता है कि मास्टर उपयोगकर्ता इंटरफ़ेस में छिपा है या नहीं। |
| [getID()](#getID--) | तत्व के पैरेंट तत्व के भीतर अद्वितीय ID। |
| [getIcon()](#getIcon--) | एक दस्तावेज़ में Master या MasterShortcut तत्व के लिए MIME (Multipurpose Internet Mail Extensions) एन्कोडेड बाइनरी आइकन (.ico फ़ॉर्मेट में) निर्दिष्ट करता है। |
| [getIconSize()](#getIconSize--) | तत्व के आइकन का आकार। |
| [getIconUpdate()](#getIconUpdate--) | निर्दिष्ट करता है कि आइकन स्वचालित रूप से मास्टर स्वयं से उत्पन्न होता है या नहीं। |
| [getMatchByName()](#getMatchByName--) | MatchByName विशेषता निर्धारित करती है कि Microsoft Visio कैसे तय करता है कि जब मास्टर का एक इंस्टेंस ड्राइंग पेज पर ड्रॉप किया जाता है तो दस्तावेज़ मास्टर पहले से मौजूद है या नहीं। |
| [getName()](#getName--) | तत्व का नाम। |
| [getNameU()](#getNameU--) | तत्व का सार्वभौमिक नाम। |
| [getPageSheet()](#getPageSheet--) | एक पृष्ठ या मास्टर तत्व के लिए पृष्ठ शीट को परिभाषित करने वाले तत्वों को शामिल करता है। |
| [getPatternFlags()](#getPatternFlags--) | PatternFlags विशेषता निर्धारित करती है कि क्या मास्टर एक कस्टम पैटर्न के रूप में व्यवहार करता है। |
| [getPrompt()](#getPrompt--) | तत्व के लिए स्टेटस बार और टूल टिप प्रॉम्प्ट। |
| [getShapes()](#getShapes--) | Shape वस्तुओं का संग्रह। |
| [getUniqueID()](#getUniqueID--) | दस्तावेज़ में मास्टर की पहचान करने वाला GUID। |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAlignName(int value)](#setAlignName-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getAlignName()](../../com.aspose.diagram/master\#getAlignName--) |
| [setBaseID(UUID value)](#setBaseID-java.util.UUID-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getBaseID()](../../com.aspose.diagram/master\#getBaseID--) |
| [setHidden(int value)](#setHidden-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getHidden()](../../com.aspose.diagram/master\#getHidden--) |
| [setID(int value)](#setID-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getID()](../../com.aspose.diagram/master\#getID--) |
| [setIcon(byte[] value)](#setIcon-byte---) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getIcon()](../../com.aspose.diagram/master\#getIcon--) |
| [setIconSize(int value)](#setIconSize-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getIconSize()](../../com.aspose.diagram/master\#getIconSize--) |
| [setIconUpdate(int value)](#setIconUpdate-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getIconUpdate()](../../com.aspose.diagram/master\#getIconUpdate--) |
| [setMatchByName(int value)](#setMatchByName-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getMatchByName()](../../com.aspose.diagram/master\#getMatchByName--) |
| [setName(String value)](#setName-java.lang.String-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getName()](../../com.aspose.diagram/master\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getNameU()](../../com.aspose.diagram/master\#getNameU--) |
| [setPatternFlags(int value)](#setPatternFlags-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getPatternFlags()](../../com.aspose.diagram/master\#getPatternFlags--) |
| [setPrompt(String value)](#setPrompt-java.lang.String-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getPrompt()](../../com.aspose.diagram/master\#getPrompt--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getUniqueID()](../../com.aspose.diagram/master\#getUniqueID--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Master() {#Master--}
```
public Master()
```


कंस्ट्रक्टर।

### deepClone() {#deepClone--}
```
public Object deepClone()
```


इस उदाहरण की गहरी प्रति बनाता है।

**Returns:**
java.lang.Object -
### dispose() {#dispose--}
```
public void dispose()
```


अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित एप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है।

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
### getAlignName() {#getAlignName--}
```
public int getAlignName()
```


निर्दिष्ट करता है कि स्टेंसिल विंडो में master का टेक्स्ट बाएँ, दाएँ या केंद्र में संरेखित है या नहीं।

**Returns:**
int
### getBaseID() {#getBaseID--}
```
public UUID getBaseID()
```


एक GUID (वैश्विक रूप से अद्वितीय पहचानकर्ता) जो विभिन्न दस्तावेज़ों में master की पहचान करता है।

**Returns:**
java.util.UUID
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnects() {#getConnects--}
```
public ConnectCollection getConnects()
```


ड्राइंग में दो आकारों के बीच प्रत्येक कनेक्शन के लिए एक Connect तत्व शामिल है।

**Returns:**
[ConnectCollection](../../com.aspose.diagram/connectcollection)
### getHidden() {#getHidden--}
```
public int getHidden()
```


निर्दिष्ट करता है कि मास्टर उपयोगकर्ता इंटरफ़ेस में छिपा है या नहीं।

**Returns:**
int
### getID() {#getID--}
```
public int getID()
```


तत्व के पैरेंट तत्व के भीतर अद्वितीय ID।

**Returns:**
int
### getIcon() {#getIcon--}
```
public byte[] getIcon()
```


एक दस्तावेज़ में Master या MasterShortcut तत्व के लिए MIME (Multipurpose Internet Mail Extensions) एन्कोडेड बाइनरी आइकन (.ico फ़ॉर्मेट में) निर्दिष्ट करता है।

**Returns:**
byte[]
### getIconSize() {#getIconSize--}
```
public int getIconSize()
```


तत्व के आइकन का आकार।

**Returns:**
int
### getIconUpdate() {#getIconUpdate--}
```
public int getIconUpdate()
```


निर्दिष्ट करता है कि आइकन स्वचालित रूप से मास्टर स्वयं से उत्पन्न होता है या नहीं।

**Returns:**
int
### getMatchByName() {#getMatchByName--}
```
public int getMatchByName()
```


MatchByName विशेषता निर्धारित करती है कि Microsoft Visio कैसे तय करता है कि जब मास्टर का एक इंस्टेंस ड्राइंग पेज पर ड्रॉप किया जाता है तो दस्तावेज़ मास्टर पहले से मौजूद है या नहीं। यह अनुमति देता है कि दस्तावेज़ मास्टर में किए गए परिवर्तन नए मास्टर इंस्टेंस पर लागू हों, भले ही इंस्टेंस एक स्टैंड-अलोन स्टेंसिल फ़ाइल से ड्रैग किए गए हों।

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


तत्व का नाम।

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


तत्व का सार्वभौमिक नाम।

**Returns:**
java.lang.String
### getPageSheet() {#getPageSheet--}
```
public PageSheet getPageSheet()
```


एक पृष्ठ या मास्टर तत्व के लिए पृष्ठ शीट को परिभाषित करने वाले तत्वों को शामिल करता है।

**Returns:**
[PageSheet](../../com.aspose.diagram/pagesheet)
### getPatternFlags() {#getPatternFlags--}
```
public int getPatternFlags()
```


PatternFlags विशेषता निर्धारित करती है कि क्या मास्टर एक कस्टम पैटर्न के रूप में व्यवहार करता है।

**Returns:**
int
### getPrompt() {#getPrompt--}
```
public String getPrompt()
```


तत्व के लिए स्टेटस बार और टूल टिप प्रॉम्प्ट।

**Returns:**
java.lang.String
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Shape वस्तुओं का संग्रह।

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


दस्तावेज़ में मास्टर की पहचान करने वाला GUID।

**Returns:**
java.util.UUID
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




### setAlignName(int value) {#setAlignName-int-}
```
public void setAlignName(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getAlignName()](../../com.aspose.diagram/master\#getAlignName--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setBaseID(UUID value) {#setBaseID-java.util.UUID-}
```
public void setBaseID(UUID value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getBaseID()](../../com.aspose.diagram/master\#getBaseID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.util.UUID |  |

### setHidden(int value) {#setHidden-int-}
```
public void setHidden(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getHidden()](../../com.aspose.diagram/master\#getHidden--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getID()](../../com.aspose.diagram/master\#getID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setIcon(byte[] value) {#setIcon-byte---}
```
public void setIcon(byte[] value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getIcon()](../../com.aspose.diagram/master\#getIcon--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | byte[] |  |

### setIconSize(int value) {#setIconSize-int-}
```
public void setIconSize(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getIconSize()](../../com.aspose.diagram/master\#getIconSize--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setIconUpdate(int value) {#setIconUpdate-int-}
```
public void setIconUpdate(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getIconUpdate()](../../com.aspose.diagram/master\#getIconUpdate--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setMatchByName(int value) {#setMatchByName-int-}
```
public void setMatchByName(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getMatchByName()](../../com.aspose.diagram/master\#getMatchByName--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getName()](../../com.aspose.diagram/master\#getName--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getNameU()](../../com.aspose.diagram/master\#getNameU--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setPatternFlags(int value) {#setPatternFlags-int-}
```
public void setPatternFlags(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getPatternFlags()](../../com.aspose.diagram/master\#getPatternFlags--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setPrompt(String value) {#setPrompt-java.lang.String-}
```
public void setPrompt(String value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getPrompt()](../../com.aspose.diagram/master\#getPrompt--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getUniqueID()](../../com.aspose.diagram/master\#getUniqueID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.util.UUID |  |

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

