---
title: "विदेशी"
second_title: "Aspose.Diagram for Java API Reference"
description: "Microsoft Visio दस्तावेज़ में उपयोग किए गए किसी अन्य प्रोग्राम के ऑब्जेक्ट की चौड़ाई और ऊँचाई निर्दिष्ट करने वाले तत्व शामिल करता है।"
type: docs
weight: 173
url: /hi/java/com.aspose.diagram/foreign/
---

**Inheritance:**
java.lang.Object
```
public class Foreign
```

Microsoft Visio दस्तावेज़ में उपयोग किए गए किसी अन्य प्रोग्राम से आए ऑब्जेक्ट की चौड़ाई और ऊँचाई निर्दिष्ट करने वाले तत्व शामिल हैं। साथ ही उन तत्वों को भी शामिल करता है जो ऑब्जेक्ट की छवि के उसके सीमाओं के भीतर ऑफ़सेट दूरी को निर्दिष्ट करते हैं।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [deepClone()](#deepClone--) | इस उदाहरण की गहरी प्रति बनाता है। |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। |
| [getImgHeight()](#getImgHeight--) | ऑब्जेक्ट की सीमा के भीतर उसकी छवि की ऊँचाई निर्धारित करता है। |
| [getImgOffsetX()](#getImgOffsetX--) | ऑब्जेक्ट की सीमा के मूल बिंदु से क्षैतिज रूप से उसकी ऑफ़सेट दूरी निर्धारित करता है। |
| [getImgOffsetY()](#getImgOffsetY--) | ऑब्जेक्ट की सीमा के मूल बिंदु से लंबवत रूप से उसकी ऑफ़सेट दूरी निर्धारित करता है। |
| [getImgWidth()](#getImgWidth--) | ऑब्जेक्ट की सीमा के भीतर उसकी छवि की चौड़ाई निर्धारित करता है। |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/foreign\#getDel--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### deepClone() {#deepClone--}
```
public Object deepClone()
```


इस उदाहरण की गहरी प्रति बनाता है।

**Returns:**
java.lang.Object -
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
### getDel() {#getDel--}
```
public int getDel()
```


एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। मान 1 दर्शाता है कि तत्व स्थानीय रूप से हटाया गया था।

**Returns:**
int
### getImgHeight() {#getImgHeight--}
```
public DoubleValue getImgHeight()
```


ऑब्जेक्ट की सीमा के भीतर उसकी छवि की ऊँचाई निर्धारित करता है। डिफ़ॉल्ट सूत्र है: F="Height\*1".

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getImgOffsetX() {#getImgOffsetX--}
```
public DoubleValue getImgOffsetX()
```


ऑब्जेक्ट की सीमा के मूल बिंदु से क्षैतिज रूप से उसकी ऑफ़सेट दूरी निर्धारित करता है। डिफ़ॉल्ट मान 0 है; डिफ़ॉल्ट सूत्र है F="ImgWidth\*0".

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getImgOffsetY() {#getImgOffsetY--}
```
public DoubleValue getImgOffsetY()
```


ऑब्जेक्ट की सीमा के मूल बिंदु से लंबवत रूप से उसकी ऑफ़सेट दूरी निर्धारित करता है। डिफ़ॉल्ट मान 0 है; डिफ़ॉल्ट सूत्र है F="ImgHeight\*0".

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getImgWidth() {#getImgWidth--}
```
public DoubleValue getImgWidth()
```


ऑब्जेक्ट की छवि की चौड़ाई को उसकी सीमा के भीतर निर्धारित करता है। डिफ़ॉल्ट फ़ॉर्मूला है: F=\"Width\\*1\"।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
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




### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/foreign\#getDel--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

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

