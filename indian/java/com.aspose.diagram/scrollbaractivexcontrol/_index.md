---
title: "ScrollBarActiveXControl"
second_title: "Aspose.Diagram for Java API Reference"
description: "ScrollBar नियंत्रण का प्रतिनिधित्व करता है।"
type: docs
weight: 375
url: /hi/java/com.aspose.diagram/scrollbaractivexcontrol/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.ActiveXControlBase](../../com.aspose.diagram/activexcontrolbase), [com.aspose.diagram.ActiveXControl](../../com.aspose.diagram/activexcontrol), [com.aspose.diagram.SpinButtonActiveXControl](../../com.aspose.diagram/spinbuttonactivexcontrol)
```
public class ScrollBarActiveXControl extends SpinButtonActiveXControl
```

ScrollBar नियंत्रण का प्रतिनिधित्व करता है।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBackOleColor()](#getBackOleColor--) | पृष्ठभूमि का ओले रंग। |
| [getClass()](#getClass--) |  |
| [getData()](#getData--) | नियंत्रण का बाइनरी डेटा। |
| [getForeOleColor()](#getForeOleColor--) | फ़ोरग्राउंड का ओले रंग। |
| [getHeight()](#getHeight--) | नियंत्रण की ऊँचाई पॉइंट्स की इकाई में। |
| [getIMEMode()](#getIMEMode--) | जब नियंत्रण फोकस प्राप्त करता है, तब उसके लिए Input Method Editor का डिफ़ॉल्ट रन‑टाइम मोड। |
| [getLargeChange()](#getLargeChange--) | Position गुण में परिवर्तन की मात्रा |
| [getMax()](#getMax--) | स्वीकार्य अधिकतम मान। |
| [getMin()](#getMin--) | स्वीकार्य न्यूनतम मान। |
| [getMouseIcon()](#getMouseIcon--) | नियंत्रण के लिए माउस पॉइंटर के रूप में प्रदर्शित करने हेतु एक कस्टम आइकन। |
| [getMousePointer()](#getMousePointer--) | नियंत्रण के लिए माउस पॉइंटर के रूप में प्रदर्शित आइकन का प्रकार। |
| [getOrientation()](#getOrientation--) | क्या SpinButton या ScrollBar लंबवत या क्षैतिज रूप से उन्मुख है। |
| [getPosition()](#getPosition--) | मान। |
| [getSmallChange()](#getSmallChange--) | Position गुण में परिवर्तन की मात्रा |
| [getType()](#getType--) | ActiveX नियंत्रण का प्रकार प्राप्त करता है। |
| [getWidth()](#getWidth--) | नियंत्रण की चौड़ाई पॉइंट इकाई में। |
| [hashCode()](#hashCode--) |  |
| [isAutoSize()](#isAutoSize--) | यह दर्शाता है कि नियंत्रण अपने सभी सामग्री को प्रदर्शित करने के लिए स्वचालित रूप से आकार बदलेगा या नहीं। |
| [isEnabled()](#isEnabled--) | यह दर्शाता है कि नियंत्रण फोकस प्राप्त कर सकता है और उपयोगकर्ता-जनित घटनाओं का उत्तर दे सकता है या नहीं। |
| [isLocked()](#isLocked--) | यह दर्शाता है कि नियंत्रण में डेटा संपादन के लिए लॉक है या नहीं। |
| [isTransparent()](#isTransparent--) | यह दर्शाता है कि नियंत्रण पारदर्शी है या नहीं। |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAutoSize(boolean value)](#setAutoSize-boolean-) | इस गुण का विवरण देखने के लिए कृपया देखें [isAutoSize()](../../com.aspose.diagram/activexcontrol\#isAutoSize--) |
| [setBackOleColor(int value)](#setBackOleColor-int-) | इस गुण का विवरण देखने के लिए कृपया देखें [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--) |
| [setEnabled(boolean value)](#setEnabled-boolean-) | इस गुण का विवरण देखने के लिए कृपया देखें [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--) |
| [setForeOleColor(int value)](#setForeOleColor-int-) | इस गुण के विवरण के लिए, कृपया देखें [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--) |
| [setHeight(double value)](#setHeight-double-) | इस गुण के विवरण के लिए, कृपया देखें [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--) |
| [setIMEMode(int value)](#setIMEMode-int-) | इस गुण के विवरण के लिए, कृपया देखें [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--) |
| [setLargeChange(int value)](#setLargeChange-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getLargeChange()](../../com.aspose.diagram/scrollbaractivexcontrol\#getLargeChange--) |
| [setLocked(boolean value)](#setLocked-boolean-) | इस गुण के विवरण के लिए, कृपया देखें [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--) |
| [setMax(int value)](#setMax-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getMax()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getMax--) |
| [setMin(int value)](#setMin-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getMin()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getMin--) |
| [setMouseIcon(byte[] value)](#setMouseIcon-byte---) | इस गुण के विवरण के लिए, कृपया देखें [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--) |
| [setMousePointer(int value)](#setMousePointer-int-) | इस गुण के विवरण के लिए, कृपया देखें [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--) |
| [setOrientation(int value)](#setOrientation-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getOrientation()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getOrientation--) |
| [setPosition(int value)](#setPosition-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getPosition()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getPosition--) |
| [setSmallChange(int value)](#setSmallChange-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getSmallChange()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getSmallChange--) |
| [setTransparent(boolean value)](#setTransparent-boolean-) | इस गुण के विवरण के लिए, कृपया देखें [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--) |
| [setWidth(double value)](#setWidth-double-) | इस गुण के विवरण के लिए, कृपया देखें [getWidth()](../../com.aspose.diagram/activexcontrolbase\#getWidth--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getBackOleColor() {#getBackOleColor--}
```
public int getBackOleColor()
```


पृष्ठभूमि का ओले रंग।

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getData() {#getData--}
```
public byte[] getData()
```


नियंत्रण का बाइनरी डेटा।

**Returns:**
byte[]
### getForeOleColor() {#getForeOleColor--}
```
public int getForeOleColor()
```


फ़ोरग्राउंड का ओले रंग। इमेज नियंत्रण पर लागू नहीं होता।

**Returns:**
int
### getHeight() {#getHeight--}
```
public double getHeight()
```


नियंत्रण की ऊँचाई पॉइंट्स की इकाई में।

**Returns:**
double
### getIMEMode() {#getIMEMode--}
```
public int getIMEMode()
```


जब नियंत्रण फोकस प्राप्त करता है, तब उसके लिए Input Method Editor का डिफ़ॉल्ट रन‑टाइम मोड।

**Returns:**
int
### getLargeChange() {#getLargeChange--}
```
public int getLargeChange()
```


Position गुण में परिवर्तन की मात्रा

**Returns:**
int
### getMax() {#getMax--}
```
public int getMax()
```


स्वीकार्य अधिकतम मान।

**Returns:**
int
### getMin() {#getMin--}
```
public int getMin()
```


स्वीकार्य न्यूनतम मान।

**Returns:**
int
### getMouseIcon() {#getMouseIcon--}
```
public byte[] getMouseIcon()
```


नियंत्रण के लिए माउस पॉइंटर के रूप में प्रदर्शित करने हेतु एक कस्टम आइकन।

**Returns:**
byte[]
### getMousePointer() {#getMousePointer--}
```
public int getMousePointer()
```


नियंत्रण के लिए माउस पॉइंटर के रूप में प्रदर्शित आइकन का प्रकार।

**Returns:**
int
### getOrientation() {#getOrientation--}
```
public int getOrientation()
```


क्या SpinButton या ScrollBar लंबवत या क्षैतिज रूप से उन्मुख है।

**Returns:**
int
### getPosition() {#getPosition--}
```
public int getPosition()
```


मान।

**Returns:**
int
### getSmallChange() {#getSmallChange--}
```
public int getSmallChange()
```


Position गुण में परिवर्तन की मात्रा

**Returns:**
int
### getType() {#getType--}
```
public int getType()
```


ActiveX नियंत्रण का प्रकार प्राप्त करता है।

**Returns:**
int
### getWidth() {#getWidth--}
```
public double getWidth()
```


नियंत्रण की चौड़ाई पॉइंट इकाई में।

**Returns:**
double
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isAutoSize() {#isAutoSize--}
```
public boolean isAutoSize()
```


यह दर्शाता है कि नियंत्रण अपने सभी सामग्री को प्रदर्शित करने के लिए स्वचालित रूप से आकार बदलेगा या नहीं।

**Returns:**
boolean
### isEnabled() {#isEnabled--}
```
public boolean isEnabled()
```


यह दर्शाता है कि नियंत्रण फोकस प्राप्त कर सकता है और उपयोगकर्ता-जनित घटनाओं का उत्तर दे सकता है या नहीं।

**Returns:**
boolean
### isLocked() {#isLocked--}
```
public boolean isLocked()
```


यह दर्शाता है कि नियंत्रण में डेटा संपादन के लिए लॉक है या नहीं।

**Returns:**
boolean
### isTransparent() {#isTransparent--}
```
public boolean isTransparent()
```


यह दर्शाता है कि नियंत्रण पारदर्शी है या नहीं।

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAutoSize(boolean value) {#setAutoSize-boolean-}
```
public void setAutoSize(boolean value)
```


इस गुण का विवरण देखने के लिए कृपया देखें [isAutoSize()](../../com.aspose.diagram/activexcontrol\#isAutoSize--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | boolean |  |

### setBackOleColor(int value) {#setBackOleColor-int-}
```
public void setBackOleColor(int value)
```


इस गुण का विवरण देखने के लिए कृपया देखें [getBackOleColor()](../../com.aspose.diagram/activexcontrolbase\#getBackOleColor--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setEnabled(boolean value) {#setEnabled-boolean-}
```
public void setEnabled(boolean value)
```


इस गुण का विवरण देखने के लिए कृपया देखें [isEnabled()](../../com.aspose.diagram/activexcontrol\#isEnabled--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | boolean |  |

### setForeOleColor(int value) {#setForeOleColor-int-}
```
public void setForeOleColor(int value)
```


इस गुण के विवरण के लिए, कृपया देखें [getForeOleColor()](../../com.aspose.diagram/activexcontrolbase\#getForeOleColor--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setHeight(double value) {#setHeight-double-}
```
public void setHeight(double value)
```


इस गुण के विवरण के लिए, कृपया देखें [getHeight()](../../com.aspose.diagram/activexcontrolbase\#getHeight--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double |  |

### setIMEMode(int value) {#setIMEMode-int-}
```
public void setIMEMode(int value)
```


इस गुण के विवरण के लिए, कृपया देखें [getIMEMode()](../../com.aspose.diagram/activexcontrol\#getIMEMode--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setLargeChange(int value) {#setLargeChange-int-}
```
public void setLargeChange(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getLargeChange()](../../com.aspose.diagram/scrollbaractivexcontrol\#getLargeChange--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setLocked(boolean value) {#setLocked-boolean-}
```
public void setLocked(boolean value)
```


इस गुण के विवरण के लिए, कृपया देखें [isLocked()](../../com.aspose.diagram/activexcontrol\#isLocked--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | boolean |  |

### setMax(int value) {#setMax-int-}
```
public void setMax(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getMax()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getMax--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setMin(int value) {#setMin-int-}
```
public void setMin(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getMin()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getMin--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setMouseIcon(byte[] value) {#setMouseIcon-byte---}
```
public void setMouseIcon(byte[] value)
```


इस गुण के विवरण के लिए, कृपया देखें [getMouseIcon()](../../com.aspose.diagram/activexcontrolbase\#getMouseIcon--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | byte[] |  |

### setMousePointer(int value) {#setMousePointer-int-}
```
public void setMousePointer(int value)
```


इस गुण के विवरण के लिए, कृपया देखें [getMousePointer()](../../com.aspose.diagram/activexcontrolbase\#getMousePointer--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setOrientation(int value) {#setOrientation-int-}
```
public void setOrientation(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getOrientation()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getOrientation--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setPosition(int value) {#setPosition-int-}
```
public void setPosition(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getPosition()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getPosition--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setSmallChange(int value) {#setSmallChange-int-}
```
public void setSmallChange(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getSmallChange()](../../com.aspose.diagram/spinbuttonactivexcontrol\#getSmallChange--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setTransparent(boolean value) {#setTransparent-boolean-}
```
public void setTransparent(boolean value)
```


इस गुण के विवरण के लिए, कृपया देखें [isTransparent()](../../com.aspose.diagram/activexcontrol\#isTransparent--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | boolean |  |

### setWidth(double value) {#setWidth-double-}
```
public void setWidth(double value)
```


इस गुण के विवरण के लिए, कृपया देखें [getWidth()](../../com.aspose.diagram/activexcontrolbase\#getWidth--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | double |  |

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

