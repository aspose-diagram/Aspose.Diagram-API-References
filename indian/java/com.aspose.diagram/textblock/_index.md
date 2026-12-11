---
title: "TextBlock"
second_title: "Aspose.Diagram for Java API Reference"
description: "तत्वों को सम्मिलित करता है जो आकार के टेक्स्ट ब्लॉक में पाठ के संरेखण मार्जिन और डिफ़ॉल्ट टैब स्टॉप स्थितियों को निर्दिष्ट करते हैं।"
type: docs
weight: 423
url: /hi/java/com.aspose.diagram/textblock/
---

**Inheritance:**
java.lang.Object
```
public class TextBlock
```

ऐसे तत्व शामिल हैं जो आकार के टेक्स्ट ब्लॉक में पाठ की संरेखण, मार्जिन और डिफ़ॉल्ट टैब स्टॉप स्थितियों को निर्दिष्ट करते हैं।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [deepClone()](#deepClone--) | इस उदाहरण की गहरी प्रति बनाता है। |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBottomMargin()](#getBottomMargin--) | टेक्स्ट ब्लॉक की निचली सीमा और उसमें मौजूद अंतिम पंक्ति के बीच की दूरी निर्धारित करता है। |
| [getClass()](#getClass--) |  |
| [getDefaultTabStop()](#getDefaultTabStop--) | टेक्स्ट ब्लॉक में डिफ़ॉल्ट टैब स्टॉप के अंतराल को निर्दिष्ट करता है। |
| [getDel()](#getDel--) | एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। |
| [getLeftMargin()](#getLeftMargin--) | टेक्स्ट ब्लॉक की बायीं सीमा और उसमें मौजूद पाठ के बीच की दूरी को निर्दिष्ट करता है। |
| [getRightMargin()](#getRightMargin--) | पाठ ब्लॉक की दाएँ सीमा और उसमें मौजूद पाठ के बीच की दूरी निर्दिष्ट करता है। |
| [getTextBkgnd()](#getTextBkgnd--) | एक आकार के लिए पाठ पृष्ठभूमि रंग निर्दिष्ट करता है। |
| [getTextBkgndTrans()](#getTextBkgndTrans--) | एक आकार के पाठ ब्लॉक की पृष्ठभूमि रंग के लिए पारदर्शिता स्तर निर्दिष्ट करता है, 0 (पूरी तरह अपारदर्शी) से 1 (पूरी तरह पारदर्शी) तक। |
| [getTextDirection()](#getTextDirection--) | टेक्स्ट ब्लॉक में अक्षरों की दिशा निर्दिष्ट करता है। |
| [getTopMargin()](#getTopMargin--) | पाठ ब्लॉक की ऊपर की सीमा और उसमें मौजूद पहले पंक्ति के बीच की दूरी निर्दिष्ट करता है। |
| [getVerticalAlign()](#getVerticalAlign--) | पाठ ब्लॉक के भीतर पाठ की लंबवत संरेखण निर्दिष्ट करता है। |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBottomMargin(DoubleValue value)](#setBottomMargin-com.aspose.diagram.DoubleValue-) | इस गुण के विवरण के लिए, कृपया देखें [getBottomMargin()](../../com.aspose.diagram/textblock\#getBottomMargin--) |
| [setDefaultTabStop(DoubleValue value)](#setDefaultTabStop-com.aspose.diagram.DoubleValue-) | इस गुण के विवरण के लिए, कृपया देखें [getDefaultTabStop()](../../com.aspose.diagram/textblock\#getDefaultTabStop--) |
| [setDel(int value)](#setDel-int-) | इस गुण के विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/textblock\#getDel--) |
| [setLeftMargin(DoubleValue value)](#setLeftMargin-com.aspose.diagram.DoubleValue-) | इस गुण के विवरण के लिए, कृपया देखें [getLeftMargin()](../../com.aspose.diagram/textblock\#getLeftMargin--) |
| [setRightMargin(DoubleValue value)](#setRightMargin-com.aspose.diagram.DoubleValue-) | इस गुण के विवरण के लिए, कृपया देखें [getRightMargin()](../../com.aspose.diagram/textblock\#getRightMargin--) |
| [setTextBkgnd(ColorValue value)](#setTextBkgnd-com.aspose.diagram.ColorValue-) | इस गुण के विवरण के लिए, कृपया देखें [getTextBkgnd()](../../com.aspose.diagram/textblock\#getTextBkgnd--) |
| [setTextBkgndTrans(DoubleValue value)](#setTextBkgndTrans-com.aspose.diagram.DoubleValue-) | इस गुण के विवरण के लिए, कृपया देखें [getTextBkgndTrans()](../../com.aspose.diagram/textblock\#getTextBkgndTrans--) |
| [setTextDirection(TextDirection value)](#setTextDirection-com.aspose.diagram.TextDirection-) | इस गुण के विवरण के लिए, कृपया देखें [getTextDirection()](../../com.aspose.diagram/textblock\#getTextDirection--) |
| [setTopMargin(DoubleValue value)](#setTopMargin-com.aspose.diagram.DoubleValue-) | इस गुण के विवरण के लिए, कृपया देखें [getTopMargin()](../../com.aspose.diagram/textblock\#getTopMargin--) |
| [setVerticalAlign(VerticalAlign value)](#setVerticalAlign-com.aspose.diagram.VerticalAlign-) | इस गुण के विवरण के लिए, कृपया देखें [getVerticalAlign()](../../com.aspose.diagram/textblock\#getVerticalAlign--) |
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
### getBottomMargin() {#getBottomMargin--}
```
public DoubleValue getBottomMargin()
```


पाठ ब्लॉक की नीचे की सीमा और उसमें मौजूद अंतिम पंक्ति के बीच की दूरी निर्धारित करता है। डिफ़ॉल्ट 4 पॉइंट है। यह मान ड्राइंग के स्केल से स्वतंत्र है। यदि ड्राइंग को स्केल किया जाता है, तो नीचे की मार्जिन वही रहती है।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultTabStop() {#getDefaultTabStop--}
```
public DoubleValue getDefaultTabStop()
```


टेक्स्ट ब्लॉक में डिफ़ॉल्ट टैब स्टॉप के अंतराल को निर्दिष्ट करता है।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDel() {#getDel--}
```
public int getDel()
```


एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। मान 1 दर्शाता है कि तत्व स्थानीय रूप से हटाया गया था।

**Returns:**
int
### getLeftMargin() {#getLeftMargin--}
```
public DoubleValue getLeftMargin()
```


पाठ ब्लॉक की बाएँ सीमा और उसमें मौजूद पाठ के बीच की दूरी निर्दिष्ट करता है। यह मान ड्राइंग के स्केल से स्वतंत्र है। यदि ड्राइंग को स्केल किया जाता है, तो बाएँ मार्जिन वही रहता है।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getRightMargin() {#getRightMargin--}
```
public DoubleValue getRightMargin()
```


पाठ ब्लॉक की दाएँ सीमा और उसमें मौजूद पाठ के बीच की दूरी निर्दिष्ट करता है। यह मान ड्राइंग के स्केल से स्वतंत्र है। यदि ड्राइंग को स्केल किया जाता है, तो दाएँ मार्जिन वही रहता है।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getTextBkgnd() {#getTextBkgnd--}
```
public ColorValue getTextBkgnd()
```


एक आकार के लिए पाठ पृष्ठभूमि रंग निर्दिष्ट करता है।

**Returns:**
[ColorValue](../../com.aspose.diagram/colorvalue)
### getTextBkgndTrans() {#getTextBkgndTrans--}
```
public DoubleValue getTextBkgndTrans()
```


एक आकार के पाठ ब्लॉक की पृष्ठभूमि रंग के लिए पारदर्शिता स्तर निर्दिष्ट करता है, 0 (पूरी तरह अपारदर्शी) से 1 (पूरी तरह पारदर्शी) तक।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getTextDirection() {#getTextDirection--}
```
public TextDirection getTextDirection()
```


टेक्स्ट ब्लॉक में अक्षरों की दिशा निर्दिष्ट करता है।

**Returns:**
[TextDirection](../../com.aspose.diagram/textdirection)
### getTopMargin() {#getTopMargin--}
```
public DoubleValue getTopMargin()
```


पाठ ब्लॉक की ऊपर की सीमा और उसमें मौजूद पहले पंक्ति के बीच की दूरी निर्दिष्ट करता है।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getVerticalAlign() {#getVerticalAlign--}
```
public VerticalAlign getVerticalAlign()
```


पाठ ब्लॉक के भीतर पाठ की लंबवत संरेखण निर्दिष्ट करता है।

**Returns:**
[VerticalAlign](../../com.aspose.diagram/verticalalign)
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




### setBottomMargin(DoubleValue value) {#setBottomMargin-com.aspose.diagram.DoubleValue-}
```
public void setBottomMargin(DoubleValue value)
```


इस गुण के विवरण के लिए, कृपया देखें [getBottomMargin()](../../com.aspose.diagram/textblock\#getBottomMargin--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDefaultTabStop(DoubleValue value) {#setDefaultTabStop-com.aspose.diagram.DoubleValue-}
```
public void setDefaultTabStop(DoubleValue value)
```


इस गुण के विवरण के लिए, कृपया देखें [getDefaultTabStop()](../../com.aspose.diagram/textblock\#getDefaultTabStop--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


इस गुण के विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/textblock\#getDel--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setLeftMargin(DoubleValue value) {#setLeftMargin-com.aspose.diagram.DoubleValue-}
```
public void setLeftMargin(DoubleValue value)
```


इस गुण के विवरण के लिए, कृपया देखें [getLeftMargin()](../../com.aspose.diagram/textblock\#getLeftMargin--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setRightMargin(DoubleValue value) {#setRightMargin-com.aspose.diagram.DoubleValue-}
```
public void setRightMargin(DoubleValue value)
```


इस गुण के विवरण के लिए, कृपया देखें [getRightMargin()](../../com.aspose.diagram/textblock\#getRightMargin--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setTextBkgnd(ColorValue value) {#setTextBkgnd-com.aspose.diagram.ColorValue-}
```
public void setTextBkgnd(ColorValue value)
```


इस गुण के विवरण के लिए, कृपया देखें [getTextBkgnd()](../../com.aspose.diagram/textblock\#getTextBkgnd--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [ColorValue](../../com.aspose.diagram/colorvalue) |  |

### setTextBkgndTrans(DoubleValue value) {#setTextBkgndTrans-com.aspose.diagram.DoubleValue-}
```
public void setTextBkgndTrans(DoubleValue value)
```


इस गुण के विवरण के लिए, कृपया देखें [getTextBkgndTrans()](../../com.aspose.diagram/textblock\#getTextBkgndTrans--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setTextDirection(TextDirection value) {#setTextDirection-com.aspose.diagram.TextDirection-}
```
public void setTextDirection(TextDirection value)
```


इस गुण के विवरण के लिए, कृपया देखें [getTextDirection()](../../com.aspose.diagram/textblock\#getTextDirection--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [TextDirection](../../com.aspose.diagram/textdirection) |  |

### setTopMargin(DoubleValue value) {#setTopMargin-com.aspose.diagram.DoubleValue-}
```
public void setTopMargin(DoubleValue value)
```


इस गुण के विवरण के लिए, कृपया देखें [getTopMargin()](../../com.aspose.diagram/textblock\#getTopMargin--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [DoubleValue](../../com.aspose.diagram/doublevalue) |  |

### setVerticalAlign(VerticalAlign value) {#setVerticalAlign-com.aspose.diagram.VerticalAlign-}
```
public void setVerticalAlign(VerticalAlign value)
```


इस गुण के विवरण के लिए, कृपया देखें [getVerticalAlign()](../../com.aspose.diagram/textblock\#getVerticalAlign--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [VerticalAlign](../../com.aspose.diagram/verticalalign) |  |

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

