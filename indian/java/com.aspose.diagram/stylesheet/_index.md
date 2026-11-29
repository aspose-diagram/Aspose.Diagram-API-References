---
title: "StyleSheet"
second_title: "Aspose.Diagram for Java API Reference"
description: "दस्तावेज़ में परिभाषित एक स्टाइल का प्रतिनिधित्व करता है।"
type: docs
weight: 416
url: /hi/java/com.aspose.diagram/stylesheet/
---

**Inheritance:**
java.lang.Object
```
public class StyleSheet
```

दस्तावेज़ में परिभाषित एक स्टाइल का प्रतिनिधित्व करता है।
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [StyleSheet()](#StyleSheet--) | कंस्ट्रक्टर। |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [deepClone()](#deepClone--) | इस उदाहरण की गहरी प्रति बनाता है। |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getChars()](#getChars--) | Char तत्वों का संग्रह शामिल करता है। |
| [getClass()](#getClass--) |  |
| [getConnectionABCDs()](#getConnectionABCDs--) | ConnectionABCD तत्वों का संग्रह शामिल करता है। |
| [getConnections()](#getConnections--) | Connection तत्वों का संग्रह शामिल करता है। |
| [getEvent()](#getEvent--) | ऐसे तत्व शामिल हैं जो आकार इवेंट्स को नियंत्रित करने वाले फ़ॉर्मूले निर्दिष्ट करते हैं। |
| [getFill()](#getFill--) | आकार और उसके ड्रॉप शैडो के वर्तमान फ़िल फ़ॉर्मेटिंग मानों को शामिल करता है, जिसमें पैटर्न, फ़ोरग्राउंड रंग, और बैकग्राउंड रंग शामिल हैं। |
| [getFillStyle()](#getFillStyle--) | StyleSheet तत्व जिससे यह शैली fill formatting विरासत में लेती है। |
| [getForeign()](#getForeign--) | Microsoft Visio दस्तावेज़ में उपयोग किए गए किसी अन्य प्रोग्राम के ऑब्जेक्ट की चौड़ाई और ऊँचाई निर्दिष्ट करने वाले तत्व शामिल करता है। |
| [getForeignData()](#getForeignData--) | Windows मेटाफाइल, बिटमैप, या OLE डेटा जैसे चित्र डेटा के MIME (Multipurpose Internet Mail Extensions) एन्कोडेड BLOB को शामिल करता है। |
| [getGroup()](#getGroup--) | ऐसे तत्व शामिल हैं जो यह नियंत्रित करते हैं कि आप समूह में आकार कैसे जोड़ते हैं, समूह के सदस्यों को कैसे स्थानांतरित करते हैं, और समूहों का चयन कैसे करते हैं। |
| [getHelp()](#getHelp--) | ऐसे तत्व शामिल हैं जो Shape तत्व की हेल्प फ़ाइल विषय और कॉपीराइट जानकारी निर्दिष्ट करते हैं। |
| [getID()](#getID--) | तत्व के पैरेंट तत्व के भीतर अद्वितीय ID। |
| [getImage()](#getImage--) | एक बिटमैप के लिए गामा, चमक, कंट्रास्ट, ब्लर, शार्पन, डिनॉइज़, और ट्रांसपेरेंसी मानों को शामिल करता है। |
| [getLayout()](#getLayout--) | आकार प्लेसमेंट और कनेक्टर रूटिंग सेटिंग्स को नियंत्रित करने वाले तत्वों को शामिल करता है। |
| [getLine()](#getLine--) | ऐसे तत्व शामिल करता है जो आकार के लिए रेखा गुणों को नियंत्रित करते हैं, जैसे पैटर्न, वजन, और रंग। |
| [getLineStyle()](#getLineStyle--) | StyleSheet तत्व जिससे यह शैली line formatting विरासत में लेती है। |
| [getMisc()](#getMisc--) | ऐसे तत्व शामिल हैं जो Shape तत्व की हेल्प फ़ाइल विषय और कॉपीराइट जानकारी निर्दिष्ट करते हैं। |
| [getName()](#getName--) | तत्व का नाम। |
| [getNameU()](#getNameU--) | तत्व का सार्वभौमिक नाम। |
| [getPageLayout()](#getPageLayout--) | Diagram शामिल करता है जो आकारों और कनेक्टरों के लिए पेज लेआउट सेटिंग्स को नियंत्रित करता है, जैसे पेज पर सभी आकारों के बीच की दूरी, पेज पर सभी कनेक्टरों के बीच की दूरी, और पेज पर सभी कनेक्टरों के लिए रूटिंग शैली। |
| [getParas()](#getParas--) | Para तत्वों का संग्रह शामिल करता है। |
| [getProtection()](#getProtection--) | लॉकिंग आकृति में अनजाने परिवर्तन को रोकने में मदद करती है, लेकिन अन्य परिस्थितियों में Microsoft Visio को मान रीसेट करने से नहीं रोकती। |
| [getRulerGrid()](#getRulerGrid--) | ऐसे तत्व शामिल करता है जो पृष्ठ के रूलर और ग्रिड की सेटिंग्स को निर्दिष्ट करते हैं। |
| [getStyleProp()](#getStyleProp--) | स्टाइल व्यवहार को नियंत्रित करने वाले तत्वों को शामिल करता है, जैसे कि क्या स्टाइल में टेक्स्ट, लाइन और फ़िल एट्रिब्यूट शामिल हैं। |
| [getTabsCollection()](#getTabsCollection--) | Tab तत्वों का संग्रह शामिल है। |
| [getTextBlock()](#getTextBlock--) | ऐसे तत्व शामिल हैं जो आकार के टेक्स्ट ब्लॉक में पाठ की संरेखण, मार्जिन और डिफ़ॉल्ट टैब स्टॉप स्थितियों को निर्दिष्ट करते हैं। |
| [getTextStyle()](#getTextStyle--) | StyleSheet तत्व जिससे यह शैली text formatting विरासत में लेती है। |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getFillStyle()](../../com.aspose.diagram/stylesheet\#getFillStyle--) |
| [setID(int value)](#setID-int-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getID()](../../com.aspose.diagram/stylesheet\#getID--) |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getLineStyle()](../../com.aspose.diagram/stylesheet\#getLineStyle--) |
| [setName(String value)](#setName-java.lang.String-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getName()](../../com.aspose.diagram/stylesheet\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getNameU()](../../com.aspose.diagram/stylesheet\#getNameU--) |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | इस गुण का विवरण देखने के लिए, कृपया देखें [getTextStyle()](../../com.aspose.diagram/stylesheet\#getTextStyle--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### StyleSheet() {#StyleSheet--}
```
public StyleSheet()
```


कंस्ट्रक्टर।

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
### getChars() {#getChars--}
```
public CharCollection getChars()
```


Char तत्वों का संग्रह शामिल करता है।

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


ConnectionABCD तत्वों का संग्रह शामिल करता है।

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


Connection तत्वों का संग्रह शामिल करता है।

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getEvent() {#getEvent--}
```
public Event getEvent()
```


ऐसे तत्व शामिल हैं जो आकार इवेंट्स को नियंत्रित करने वाले फ़ॉर्मूले निर्दिष्ट करते हैं।

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFill() {#getFill--}
```
public Fill getFill()
```


आकार और उसके ड्रॉप शैडो के वर्तमान फ़िल फ़ॉर्मेटिंग मानों को शामिल करता है, जिसमें पैटर्न, फ़ोरग्राउंड रंग, और बैकग्राउंड रंग शामिल हैं।

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


StyleSheet तत्व जिससे यह शैली fill formatting विरासत में लेती है।

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


Microsoft Visio दस्तावेज़ में उपयोग किए गए किसी अन्य प्रोग्राम से आए ऑब्जेक्ट की चौड़ाई और ऊँचाई निर्दिष्ट करने वाले तत्व शामिल हैं। साथ ही उन तत्वों को भी शामिल करता है जो ऑब्जेक्ट की छवि के उसके सीमाओं के भीतर ऑफ़सेट दूरी को निर्दिष्ट करते हैं।

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


Windows मेटाफाइल, बिटमैप, या OLE डेटा जैसे चित्र डेटा के MIME (Multipurpose Internet Mail Extensions) एन्कोडेड BLOB को शामिल करता है।

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


ऐसे तत्व शामिल हैं जो यह नियंत्रित करते हैं कि आप समूह में आकार कैसे जोड़ते हैं, समूह के सदस्यों को कैसे स्थानांतरित करते हैं, और समूहों का चयन कैसे करते हैं।

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


ऐसे तत्व शामिल हैं जो Shape तत्व की हेल्प फ़ाइल विषय और कॉपीराइट जानकारी निर्दिष्ट करते हैं।

**Returns:**
[Help](../../com.aspose.diagram/help)
### getID() {#getID--}
```
public int getID()
```


तत्व के पैरेंट तत्व के भीतर अद्वितीय ID।

**Returns:**
int
### getImage() {#getImage--}
```
public Image getImage()
```


एक बिटमैप के लिए गामा, चमक, कंट्रास्ट, ब्लर, शार्पन, डिनॉइज़, और ट्रांसपेरेंसी मानों को शामिल करता है।

**Returns:**
[Image](../../com.aspose.diagram/image)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


आकार प्लेसमेंट और कनेक्टर रूटिंग सेटिंग्स को नियंत्रित करने वाले तत्वों को शामिल करता है।

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


आकार के लिए रेखा गुणों को नियंत्रित करने वाले तत्व शामिल हैं, जैसे पैटर्न, वजन, और रंग। ये तत्व निर्धारित करते हैं कि क्या रेखा के अंत स्वरूपित हैं (उदाहरण के लिए, तीर के सिर के साथ), रेखा अंत स्वरूपों का आकार, रेखा पर लागू गोलाई वृत्त का त्रिज्या, और रेखा कैप शैली (गोल या वर्ग)।

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


StyleSheet तत्व जिससे यह शैली line formatting विरासत में लेती है।

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


ऐसे तत्व शामिल हैं जो Shape तत्व की हेल्प फ़ाइल विषय और कॉपीराइट जानकारी निर्दिष्ट करते हैं।

**Returns:**
[Misc](../../com.aspose.diagram/misc)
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
### getPageLayout() {#getPageLayout--}
```
public PageLayout getPageLayout()
```


Diagram शामिल करता है जो आकारों और कनेक्टरों के लिए पेज लेआउट सेटिंग्स को नियंत्रित करता है, जैसे पेज पर सभी आकारों के बीच की दूरी, पेज पर सभी कनेक्टरों के बीच की दूरी, और पेज पर सभी कनेक्टरों के लिए रूटिंग शैली।

**Returns:**
[PageLayout](../../com.aspose.diagram/pagelayout)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


Para तत्वों का संग्रह शामिल करता है।

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


लॉकिंग आकृति में अनजाने बदलावों को रोकने में मदद करती है, लेकिन यह माइक्रोसॉफ्ट विजियो को अन्य परिस्थितियों में मानों को रीसेट करने से नहीं रोकती। यह ShapeSheet विंडो में किए गए बदलावों से भी सुरक्षा नहीं देती।

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getRulerGrid() {#getRulerGrid--}
```
public RulerGrid getRulerGrid()
```


ऐसे तत्व शामिल करता है जो पृष्ठ के रूलर और ग्रिड की सेटिंग्स को निर्दिष्ट करते हैं।

**Returns:**
[RulerGrid](../../com.aspose.diagram/rulergrid)
### getStyleProp() {#getStyleProp--}
```
public StyleProp getStyleProp()
```


स्टाइल व्यवहार को नियंत्रित करने वाले तत्वों को शामिल करता है, जैसे कि क्या स्टाइल में टेक्स्ट, लाइन और फ़िल एट्रिब्यूट शामिल हैं।

**Returns:**
[StyleProp](../../com.aspose.diagram/styleprop)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


Tab तत्वों का संग्रह शामिल है।

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


ऐसे तत्व शामिल हैं जो आकार के टेक्स्ट ब्लॉक में पाठ की संरेखण, मार्जिन और डिफ़ॉल्ट टैब स्टॉप स्थितियों को निर्दिष्ट करते हैं।

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


StyleSheet तत्व जिससे यह शैली text formatting विरासत में लेती है।

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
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




### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getFillStyle()](../../com.aspose.diagram/stylesheet\#getFillStyle--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setID(int value) {#setID-int-}
```
public void setID(int value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getID()](../../com.aspose.diagram/stylesheet\#getID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getLineStyle()](../../com.aspose.diagram/stylesheet\#getLineStyle--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getName()](../../com.aspose.diagram/stylesheet\#getName--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getNameU()](../../com.aspose.diagram/stylesheet\#getNameU--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


इस गुण का विवरण देखने के लिए, कृपया देखें [getTextStyle()](../../com.aspose.diagram/stylesheet\#getTextStyle--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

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

