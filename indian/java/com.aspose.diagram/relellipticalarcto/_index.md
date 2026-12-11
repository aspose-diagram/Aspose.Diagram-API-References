---
title: "RelEllipticalArcTo"
second_title: "Aspose.Diagram for Java API Reference"
description: "एक दीर्घवृत्तीय आर्क के बारे में जानकारी निर्दिष्ट करने वाले तत्व शामिल करता है। निर्देशांक सापेक्ष निर्देशांक के रूप में निर्दिष्ट किए जाते हैं।"
type: docs
weight: 338
url: /hi/java/com.aspose.diagram/relellipticalarcto/
---

**Inheritance:**
java.lang.Object, [com.aspose.diagram.Coordinate](../../com.aspose.diagram/coordinate)
```
public class RelEllipticalArcTo extends Coordinate
```

एक दीर्घवृत्तीय आर्क के बारे में जानकारी निर्दिष्ट करने वाले तत्व शामिल करता है। निर्देशांक सापेक्ष निर्देशांक के रूप में निर्दिष्ट किए जाते हैं।
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [RelEllipticalArcTo()](#RelEllipticalArcTo--) | एक उदाहरण बनाता है [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) वर्ग का। |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [deepClone()](#deepClone--) | इस उदाहरण की गहरी प्रति बनाता है। |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getA()](#getA--) | वक्र के नियंत्रण बिंदु का x-निर्देशांक। |
| [getB()](#getB--) | वक्र के नियंत्रण बिंदु का y-निर्देशांक। |
| [getC()](#getC--) | वक्र की प्रमुख धुरी का कोण उसके मूल के x-अक्ष के सापेक्ष। |
| [getClass()](#getClass--) |  |
| [getD()](#getD--) | वक्र की प्रमुख धुरी का अनुपात उसकी गौण धुरी से। |
| [getDel()](#getDel--) | एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। |
| [getIX()](#getIX--) | उसके पैरेंट तत्व के भीतर तत्व का शून्य-आधारित सूचकांक। |
| [getX()](#getX--) | अण्डाकार वक्र के समाप्ति शीर्ष बिंदु का x-निर्देशांक। |
| [getY()](#getY--) | अण्डाकार वक्र के समाप्ति शीर्ष बिंदु का y-निर्देशांक। |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setA(DoubleValue value)](#setA-com.aspose.diagram.DoubleValue-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getA()](../../com.aspose.diagram/relellipticalarcto\#getA--) |
| [setB(DoubleValue value)](#setB-com.aspose.diagram.DoubleValue-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getB()](../../com.aspose.diagram/relellipticalarcto\#getB--) |
| [setC(DoubleValue value)](#setC-com.aspose.diagram.DoubleValue-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getC()](../../com.aspose.diagram/relellipticalarcto\#getC--) |
| [setD(DoubleValue value)](#setD-com.aspose.diagram.DoubleValue-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getD()](../../com.aspose.diagram/relellipticalarcto\#getD--) |
| [setDel(int value)](#setDel-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/relellipticalarcto\#getDel--) |
| [setIX(int value)](#setIX-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getIX()](../../com.aspose.diagram/relellipticalarcto\#getIX--) |
| [setX(DoubleValue value)](#setX-com.aspose.diagram.DoubleValue-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getX()](../../com.aspose.diagram/relellipticalarcto\#getX--) |
| [setY(DoubleValue value)](#setY-com.aspose.diagram.DoubleValue-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getY()](../../com.aspose.diagram/relellipticalarcto\#getY--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### RelEllipticalArcTo() {#RelEllipticalArcTo--}
```
public RelEllipticalArcTo()
```


एक उदाहरण बनाता है [EllipticalArcTo](../../com.aspose.diagram/ellipticalarcto) वर्ग का।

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
### getA() {#getA--}
```
public DoubleValue getA()
```


वक्र के नियंत्रण बिंदु का x-निर्देशांक। नियंत्रण बिंदु को वक्र के प्रारंभ और समाप्ति शीर्ष बिंदुओं के बीच लगभग आधे स्थान पर स्थित करना सबसे अच्छा होता है। अन्यथा, नियंत्रण बिंदु से गुजरने के लिए वक्र अत्यधिक आकार में बढ़ सकता है, जिससे अप्रत्याशित परिणाम मिल सकते हैं।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getB() {#getB--}
```
public DoubleValue getB()
```


वक्र के नियंत्रण बिंदु का y-निर्देशांक।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getC() {#getC--}
```
public DoubleValue getC()
```


वक्र की प्रमुख धुरी का कोण उसके मूल के x-अक्ष के सापेक्ष।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getD() {#getD--}
```
public DoubleValue getD()
```


वक्र की प्रमुख धुरी का अनुपात उसकी गौण धुरी से। इन शब्दों के सामान्य अर्थ के बावजूद, प्रमुख धुरी को गौण धुरी से बड़ा होना आवश्यक नहीं है, इसलिए यह अनुपात 1 से बड़ा होना आवश्यक नहीं है। इस तत्व को 0 या उससे कम या 1000 से अधिक मान पर सेट करने से अप्रत्याशित परिणाम हो सकते हैं।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDel() {#getDel--}
```
public int getDel()
```


एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। मान 1 दर्शाता है कि तत्व स्थानीय रूप से हटाया गया था।

**Returns:**
int
### getIX() {#getIX--}
```
public int getIX()
```


उसके पैरेंट तत्व के भीतर तत्व का शून्य-आधारित सूचकांक।

**Returns:**
int
### getX() {#getX--}
```
public DoubleValue getX()
```


अण्डाकार वक्र के समाप्ति शीर्ष बिंदु का x-निर्देशांक।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getY() {#getY--}
```
public DoubleValue getY()
```


अण्डाकार वक्र के समाप्ति शीर्ष बिंदु का y-निर्देशांक।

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




### setA(DoubleValue value) {#setA-com.aspose.diagram.DoubleValue-}
```
public void setA(DoubleValue value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getA()](../../com.aspose.diagram/relellipticalarcto\#getA--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setB(DoubleValue value) {#setB-com.aspose.diagram.DoubleValue-}
```
public void setB(DoubleValue value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getB()](../../com.aspose.diagram/relellipticalarcto\#getB--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setC(DoubleValue value) {#setC-com.aspose.diagram.DoubleValue-}
```
public void setC(DoubleValue value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getC()](../../com.aspose.diagram/relellipticalarcto\#getC--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setD(DoubleValue value) {#setD-com.aspose.diagram.DoubleValue-}
```
public void setD(DoubleValue value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getD()](../../com.aspose.diagram/relellipticalarcto\#getD--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/relellipticalarcto\#getDel--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setIX(int value) {#setIX-int-}
```
public void setIX(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getIX()](../../com.aspose.diagram/relellipticalarcto\#getIX--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setX(DoubleValue value) {#setX-com.aspose.diagram.DoubleValue-}
```
public void setX(DoubleValue value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getX()](../../com.aspose.diagram/relellipticalarcto\#getX--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setY(DoubleValue value) {#setY-com.aspose.diagram.DoubleValue-}
```
public void setY(DoubleValue value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getY()](../../com.aspose.diagram/relellipticalarcto\#getY--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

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

