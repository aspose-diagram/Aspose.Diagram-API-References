---
title: "Layout"
second_title: "Aspose.Diagram for Java API Reference"
description: "आकार प्लेसमेंट और कनेक्टर रूटिंग सेटिंग्स को नियंत्रित करने वाले तत्वों को शामिल करता है।"
type: docs
weight: 225
url: /hi/java/com.aspose.diagram/layout/
---

**Inheritance:**
java.lang.Object
```
public class Layout
```

आकार प्लेसमेंट और कनेक्टर रूटिंग सेटिंग्स को नियंत्रित करने वाले तत्वों को शामिल करता है।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [deepClone()](#deepClone--) | इस उदाहरण की गहरी प्रति बनाता है। |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getConFixedCode()](#getConFixedCode--) | निर्धारित करता है कि कनेक्टर कब पुनः मार्गित होता है। |
| [getConLineJumpCode()](#getConLineJumpCode--) | निर्धारित करता है कि दो कनेक्टर एक-दूसरे को पार करने पर कनेक्टर कूदता है या नहीं, |
| [getConLineJumpDirX()](#getConLineJumpDirX--) | डायनेमिक कनेक्टर के क्षैतिज खंड पर होने वाले लाइन जंप की दिशा निर्धारित करता है। |
| [getConLineJumpDirY()](#getConLineJumpDirY--) | डायनेमिक कनेक्टर के लंबवत खंड पर होने वाले लाइन जंप की दिशा निर्धारित करता है। |
| [getConLineJumpStyle()](#getConLineJumpStyle--) | डायनेमिक कनेक्टर पर लाइन जंप की शैली निर्धारित करता है। |
| [getConLineRouteExt()](#getConLineRouteExt--) | कनेक्टर की उपस्थिति निर्धारित करता है। |
| [getDel()](#getDel--) | एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। |
| [getDisplayLevel()](#getDisplayLevel--) | आकार के लिए डिस्प्ले लेवल बैंड (Z-ऑर्डर समूहबद्धता की सापेक्ष सीमा) निर्धारित करता है। |
| [getRelationships()](#getRelationships--) | कंटेनर, सूची, कॉलआउट और आकारों के बीच संबंधों को संग्रहीत करता है। |
| [getShapeFixedCode()](#getShapeFixedCode--) | स्थापनीय आकार के लिए प्लेसमेंट व्यवहार को निर्दिष्ट करता है। |
| [getShapePermeablePlace()](#getShapePermeablePlace--) | निर्दिष्ट करता है कि जब उपयोगकर्ता ले आउट शैप्स (Shapes मेनू) चुनता है, तो प्लेसएबल शैप्स को किसी आकार के ऊपर रखा जा सकता है या नहीं। |
| [getShapePermeableX()](#getShapePermeableX--) | निर्दिष्ट करता है कि क्या एक कनेक्टर आकार के माध्यम से क्षैतिज रूप से मार्गित हो सकता है। |
| [getShapePermeableY()](#getShapePermeableY--) | निर्दिष्ट करता है कि क्या एक कनेक्टर आकार के माध्यम से लंबवत रूप से मार्गित हो सकता है। |
| [getShapePlaceFlip()](#getShapePlaceFlip--) | निर्दिष्ट करता है कि जब उपयोगकर्ता ले आउट शेप्स (Shapes मेनू) चुनता है तो पेज पर एक प्लेसेबल शैप कैसे फ़्लिप और/या घुमता है। |
| [getShapePlaceStyle()](#getShapePlaceStyle--) | बच्चों के लिए प्लेसमेंट स्टाइल निर्धारित करता है। |
| [getShapePlowCode()](#getShapePlowCode--) | निर्दिष्ट करता है कि जब आप ड्रॉइंग पेज पर किसी शैप के पास दूसरा प्लेसेबल शैप खींचते हैं तो वह शैप दूर हटता है या नहीं। |
| [getShapeRouteStyle()](#getShapeRouteStyle--) | ड्रॉइंग पेज पर एक कनेक्टर के लिए रूटिंग स्टाइल और दिशा निर्दिष्ट करता है। |
| [getShapeSplit()](#getShapeSplit--) | निर्धारित करता है कि क्या यह आकार उन विभाज्य आकारों को विभाजित कर सकता है। |
| [getShapeSplittable()](#getShapeSplittable--) | निर्धारित करता है कि क्या यह 1-डी आकार विभाजित किया जा सकता है। |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | इस गुण का विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/layout\#getDel--) |
| [setShapePlaceStyle(ShapePlaceStyle value)](#setShapePlaceStyle-com.aspose.diagram.ShapePlaceStyle-) | इस गुण का विवरण के लिए, कृपया देखें [getShapePlaceStyle()](../../com.aspose.diagram/layout\#getShapePlaceStyle--) |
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
### getConFixedCode() {#getConFixedCode--}
```
public ConFixedCode getConFixedCode()
```


निर्धारित करता है कि कनेक्टर कब पुनः मार्गित होता है।

**Returns:**
[ConFixedCode](../../com.aspose.diagram/confixedcode)
### getConLineJumpCode() {#getConLineJumpCode--}
```
public ConLineJumpCode getConLineJumpCode()
```


निर्धारित करता है कि दो कनेक्टर एक-दूसरे को पार करने पर कनेक्टर कूदता है या नहीं,

**Returns:**
[ConLineJumpCode](../../com.aspose.diagram/conlinejumpcode)
### getConLineJumpDirX() {#getConLineJumpDirX--}
```
public ConLineJumpDirX getConLineJumpDirX()
```


डायनेमिक कनेक्टर के क्षैतिज खंड पर होने वाले लाइन जंप की दिशा निर्धारित करता है।

**Returns:**
[ConLineJumpDirX](../../com.aspose.diagram/conlinejumpdirx)
### getConLineJumpDirY() {#getConLineJumpDirY--}
```
public ConLineJumpDirY getConLineJumpDirY()
```


डायनेमिक कनेक्टर के लंबवत खंड पर होने वाले लाइन जंप की दिशा निर्धारित करता है।

**Returns:**
[ConLineJumpDirY](../../com.aspose.diagram/conlinejumpdiry)
### getConLineJumpStyle() {#getConLineJumpStyle--}
```
public ConLineJumpStyle getConLineJumpStyle()
```


डायनेमिक कनेक्टर पर लाइन जंप की शैली निर्धारित करता है।

**Returns:**
[ConLineJumpStyle](../../com.aspose.diagram/conlinejumpstyle)
### getConLineRouteExt() {#getConLineRouteExt--}
```
public ConLineRouteExt getConLineRouteExt()
```


कनेक्टर की उपस्थिति निर्धारित करता है।

**Returns:**
[ConLineRouteExt](../../com.aspose.diagram/conlinerouteext)
### getDel() {#getDel--}
```
public int getDel()
```


एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। मान 1 दर्शाता है कि तत्व स्थानीय रूप से हटाया गया था।

**Returns:**
int
### getDisplayLevel() {#getDisplayLevel--}
```
public IntValue getDisplayLevel()
```


आकार के लिए डिस्प्ले लेवल बैंड (Z-ऑर्डर समूहबद्धता की सापेक्ष सीमा) निर्धारित करता है।

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getRelationships() {#getRelationships--}
```
public BoolValue getRelationships()
```


कंटेनर, सूची, कॉलआउट और आकारों के बीच संबंधों को संग्रहीत करता है।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapeFixedCode() {#getShapeFixedCode--}
```
public ShapeFixedCode getShapeFixedCode()
```


स्थापनीय आकार के लिए प्लेसमेंट व्यवहार को निर्दिष्ट करता है।

**Returns:**
[ShapeFixedCode](../../com.aspose.diagram/shapefixedcode)
### getShapePermeablePlace() {#getShapePermeablePlace--}
```
public BoolValue getShapePermeablePlace()
```


निर्दिष्ट करता है कि जब उपयोगकर्ता ले आउट शैप्स (Shapes मेनू) चुनता है, तो प्लेसएबल शैप्स को किसी आकार के ऊपर रखा जा सकता है या नहीं।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePermeableX() {#getShapePermeableX--}
```
public BoolValue getShapePermeableX()
```


निर्दिष्ट करता है कि क्या एक कनेक्टर आकार के माध्यम से क्षैतिज रूप से मार्गित हो सकता है।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePermeableY() {#getShapePermeableY--}
```
public BoolValue getShapePermeableY()
```


निर्दिष्ट करता है कि क्या एक कनेक्टर आकार के माध्यम से लंबवत रूप से मार्गित हो सकता है।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapePlaceFlip() {#getShapePlaceFlip--}
```
public ShapePlaceFlip getShapePlaceFlip()
```


निर्दिष्ट करता है कि जब उपयोगकर्ता ले आउट शेप्स (Shapes मेनू) चुनता है तो पेज पर एक प्लेसेबल शैप कैसे फ़्लिप और/या घुमता है।

**Returns:**
[ShapePlaceFlip](../../com.aspose.diagram/shapeplaceflip)
### getShapePlaceStyle() {#getShapePlaceStyle--}
```
public ShapePlaceStyle getShapePlaceStyle()
```


बच्चों के लिए प्लेसमेंट स्टाइल निर्धारित करता है।

**Returns:**
[ShapePlaceStyle](../../com.aspose.diagram/shapeplacestyle)
### getShapePlowCode() {#getShapePlowCode--}
```
public ShapePlowCode getShapePlowCode()
```


निर्दिष्ट करता है कि जब आप ड्रॉइंग पेज पर किसी शैप के पास दूसरा प्लेसेबल शैप खींचते हैं तो वह शैप दूर हटता है या नहीं।

**Returns:**
[ShapePlowCode](../../com.aspose.diagram/shapeplowcode)
### getShapeRouteStyle() {#getShapeRouteStyle--}
```
public ShapeRouteStyle getShapeRouteStyle()
```


ड्रॉइंग पेज पर एक कनेक्टर के लिए रूटिंग स्टाइल और दिशा निर्दिष्ट करता है।

**Returns:**
[ShapeRouteStyle](../../com.aspose.diagram/shaperoutestyle)
### getShapeSplit() {#getShapeSplit--}
```
public BoolValue getShapeSplit()
```


निर्धारित करता है कि क्या यह आकार उन विभाज्य आकारों को विभाजित कर सकता है।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getShapeSplittable() {#getShapeSplittable--}
```
public BoolValue getShapeSplittable()
```


निर्धारित करता है कि क्या यह 1-डी आकार विभाजित किया जा सकता है।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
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


इस गुण का विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/layout\#getDel--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setShapePlaceStyle(ShapePlaceStyle value) {#setShapePlaceStyle-com.aspose.diagram.ShapePlaceStyle-}
```
public void setShapePlaceStyle(ShapePlaceStyle value)
```


इस गुण का विवरण के लिए, कृपया देखें [getShapePlaceStyle()](../../com.aspose.diagram/layout\#getShapePlaceStyle--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [ShapePlaceStyle](../../com.aspose.diagram/shapeplacestyle) |  |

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

