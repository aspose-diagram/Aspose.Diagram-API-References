---
title: "विविध"
second_title: "Aspose.Diagram for Java API Reference"
description: "आकारों और समूहों के विभिन्न तत्वों को शामिल करता है, जैसे कि चयन हाइलाइटिंग और दृश्यता को नियंत्रित करने वाले तत्व।"
type: docs
weight: 265
url: /hi/java/com.aspose.diagram/misc/
---

**Inheritance:**
java.lang.Object
```
public class Misc
```

आकारों और समूहों के विभिन्न तत्वों को शामिल करता है, जैसे चयन हाइलाइटिंग और दृश्यता को नियंत्रित करने वाले तत्व।
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBegTrigger()](#getBegTrigger--) | Microsoft Visio द्वारा उत्पन्न एक ट्रिगर फ़ॉर्मूला शामिल करता है जो निर्धारित करता है कि 1-D आकार के प्रारंभ बिंदु को दूसरे आकार से कनेक्शन बनाए रखने के लिए स्थानांतरित किया जाए या नहीं। |
| [getCalendar()](#getCalendar--) | कस्टम प्रॉपर्टीज़, टेक्स्ट फ़ील्ड्स, और एलिमेंट फ़ॉर्मूले के लिए उपयोग किए जाने वाले कैलेंडर को निर्धारित करता है। |
| [getClass()](#getClass--) |  |
| [getComment()](#getComment--) | एक आकार के लिए टिप्पणी पाठ को स्ट्रिंग स्वरूप में रखता है। |
| [getDel()](#getDel--) | एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। |
| [getDropOnPageScale()](#getDropOnPageScale--) | निर्धारित करता है कि जब आकार को ड्राइंग पेज पर ड्रॉप किया जाता है तो वह किस प्रतिशत तक स्केल किया जाता है। |
| [getDynFeedback()](#getDynFeedback--) | जब उपयोगकर्ता कनेक्टर को ड्रैग करते हैं तो उन्हें प्रदान किए जाने वाले दृश्य प्रतिक्रिया के प्रकार को निर्दिष्ट करता है। |
| [getEndTrigger()](#getEndTrigger--) | Microsoft Visio द्वारा उत्पन्न एक ट्रिगर फ़ॉर्मूला शामिल करता है। |
| [getGlueType()](#getGlueType--) | जब किसी आकार से कनेक्ट किया जाता है तो डायनामिक (आकार-से-आकार) ग्लू की अनुमति है या नहीं, इसे निर्दिष्ट करता है। |
| [getHideText()](#getHideText--) | आकार के लिए टेक्स्ट को छुपाता है। |
| [getLangID()](#getLangID--) | सेल फ़ॉर्मूला, पाठ, कस्टम प्रॉपर्टी या टिप्पणी जिस भाषा में दर्ज की गई थी, उसका लोकेल आईडी (LCID) दर्शाता है। |
| [getLocalizeMerge()](#getLocalizeMerge--) | निर्धारित करता है कि जब आकारों को दस्तावेज़ों के बीच कॉपी किया जाता है तो वे स्थानीयकृत हैं (उनका LangIDelement रीसेट है) या नहीं। |
| [getNoAlignBox()](#getNoAlignBox--) | जब आकार चयनित हो तो चयन आयत प्रदर्शित की जाए या नहीं, इसे निर्दिष्ट करता है। |
| [getNoCtlHandles()](#getNoCtlHandles--) | जब आकार चयनित हो तो नियंत्रण हैंडल प्रदर्शित किए जाएँ या नहीं, इसे निर्दिष्ट करता है। |
| [getNoLiveDynamics()](#getNoLiveDynamics--) | निर्दिष्ट करता है कि उपयोगकर्ता द्वारा आकार को हेरफेर करने पर वह डायनामिक रूप से आकार बदलता या घुमता है या नहीं। |
| [getNoObjHandles()](#getNoObjHandles--) | जब आकार चयनित हो तो चयन हैंडल प्रदर्शित किए जाएँ या नहीं, इसे निर्दिष्ट करता है। |
| [getNonPrinting()](#getNonPrinting--) | निर्दिष्ट करता है कि चयनित आकार को प्रिंट किया जा सकता है या नहीं। |
| [getObjType()](#getObjType--) | जब आप Microsoft Visio का उपयोग करके ड्राइंग पेज पर आकार व्यवस्थित करते हैं, तो यह निर्दिष्ट करता है कि वस्तुएँ आरेखों में रखी जा सकती हैं या मार्गित की जा सकती हैं। |
| [getShapeKeywords()](#getShapeKeywords--) | कस्टम मास्टर आकारों को सौंपे गए खोज कुंजीशब्दों को शामिल करता है। |
| [getUpdateAlignBox()](#getUpdateAlignBox--) | निर्दिष्ट करता है कि नियंत्रण हैंडल को स्थानांतरित करने पर आकार के चयन आयत को पुनः गणना किया जाए या नहीं। |
| [getWalkPreference()](#getWalkPreference--) | निर्दिष्ट करता है कि 1-डायमेंशन आकार का अंत बिंदु गतिशील गोंद का उपयोग करके, जब आकार को अस्पष्ट स्थिति में ले जाया जाता है, तो वह क्षैतिज या लंबवत कनेक्शन बिंदु पर जाता है या नहीं। |
| [hashCode()](#hashCode--) |  |
| [isDropSource()](#isDropSource--) | निर्दिष्ट करता है कि आकार को समूह पर ड्रॉप करके समूह में जोड़ा जा सकता है या नहीं। |
| [isReplaceLockShapeData()](#isReplaceLockShapeData--) | इंगित करता है कि मास्टर आकार में निर्दिष्ट कोशिकाओं के मान, आकार प्रतिस्थापन संचालन के दौरान प्रतिस्थापित हो रहे आकार के मानों (स्थानीय मानों सहित) को अधिलेखित करते हैं या नहीं। |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | इस गुण के विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/misc\#getDel--) |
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
### getBegTrigger() {#getBegTrigger--}
```
public DoubleValue getBegTrigger()
```


Microsoft Visio द्वारा उत्पन्न एक ट्रिगर फ़ॉर्मूला शामिल करता है जो निर्धारित करता है कि 1-D आकार के प्रारंभ बिंदु को दूसरे आकार से कनेक्शन बनाए रखने के लिए स्थानांतरित किया जाए या नहीं।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getCalendar() {#getCalendar--}
```
public Calendar getCalendar()
```


कस्टम प्रॉपर्टीज़, टेक्स्ट फ़ील्ड्स, और एलिमेंट फ़ॉर्मूले के लिए उपयोग किए जाने वाले कैलेंडर को निर्धारित करता है।

**Returns:**
[Calendar](../../com.aspose.diagram/calendar)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getComment() {#getComment--}
```
public Str2Value getComment()
```


एक आकार के लिए टिप्पणी पाठ को स्ट्रिंग स्वरूप में रखता है।

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getDel() {#getDel--}
```
public int getDel()
```


एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। मान 1 दर्शाता है कि तत्व स्थानीय रूप से हटाया गया था।

**Returns:**
int
### getDropOnPageScale() {#getDropOnPageScale--}
```
public DoubleValue getDropOnPageScale()
```


निर्धारित करता है कि जब आकार को ड्राइंग पेज पर ड्रॉप किया जाता है तो वह किस प्रतिशत तक स्केल किया जाता है।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDynFeedback() {#getDynFeedback--}
```
public DynFeedback getDynFeedback()
```


जब उपयोगकर्ता कनेक्टर को ड्रैग करते हैं तो उन्हें प्रदान किए जाने वाले दृश्य प्रतिक्रिया के प्रकार को निर्दिष्ट करता है।

**Returns:**
[DynFeedback](../../com.aspose.diagram/dynfeedback)
### getEndTrigger() {#getEndTrigger--}
```
public DoubleValue getEndTrigger()
```


Microsoft Visio द्वारा उत्पन्न एक ट्रिगर सूत्र को शामिल करता है। यह ट्रिगर सूत्र निर्धारित करता है कि 1-D आकार के अंत बिंदु को दूसरे आकार से कनेक्शन बनाए रखने के लिए स्थानांतरित किया जाए या नहीं।

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getGlueType() {#getGlueType--}
```
public GlueType getGlueType()
```


जब किसी आकार से कनेक्ट किया जाता है तो डायनामिक (आकार-से-आकार) ग्लू की अनुमति है या नहीं, इसे निर्दिष्ट करता है।

**Returns:**
[GlueType](../../com.aspose.diagram/gluetype)
### getHideText() {#getHideText--}
```
public BoolValue getHideText()
```


एक आकार के लिए पाठ को छिपाता है। आप पाठ देख सकते हैं, गुण संपादित कर सकते हैं, और टेक्स्ट ब्लॉक में पाठ पर शैलियों को लागू कर सकते हैं, हालांकि परिवर्तन तब तक दिखाई नहीं देंगे जब तक आप HideText तत्व को 0 नहीं निर्धारित करते।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLangID() {#getLangID--}
```
public IntValue getLangID()
```


सेल फ़ॉर्मूला, पाठ, कस्टम प्रॉपर्टी या टिप्पणी जिस भाषा में दर्ज की गई थी, उसका लोकेल आईडी (LCID) दर्शाता है।

**Returns:**
[IntValue](../../com.aspose.diagram/intvalue)
### getLocalizeMerge() {#getLocalizeMerge--}
```
public BoolValue getLocalizeMerge()
```


निर्धारित करता है कि जब आकारों को दस्तावेज़ों के बीच कॉपी किया जाता है तो वे स्थानीयकृत हैं (उनका LangIDelement रीसेट है) या नहीं।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoAlignBox() {#getNoAlignBox--}
```
public BoolValue getNoAlignBox()
```


जब आकार चयनित हो तो चयन आयत प्रदर्शित की जाए या नहीं, इसे निर्दिष्ट करता है।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoCtlHandles() {#getNoCtlHandles--}
```
public BoolValue getNoCtlHandles()
```


जब आकार चयनित हो तो नियंत्रण हैंडल प्रदर्शित किए जाएँ या नहीं, इसे निर्दिष्ट करता है।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoLiveDynamics() {#getNoLiveDynamics--}
```
public BoolValue getNoLiveDynamics()
```


निर्दिष्ट करता है कि उपयोगकर्ता द्वारा आकार को हेरफेर करने पर वह डायनामिक रूप से आकार बदलता या घुमता है या नहीं।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNoObjHandles() {#getNoObjHandles--}
```
public BoolValue getNoObjHandles()
```


जब आकार चयनित हो तो चयन हैंडल प्रदर्शित किए जाएँ या नहीं, इसे निर्दिष्ट करता है।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getNonPrinting() {#getNonPrinting--}
```
public BoolValue getNonPrinting()
```


निर्दिष्ट करता है कि चयनित आकार को प्रिंट किया जा सकता है या नहीं।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getObjType() {#getObjType--}
```
public ObjType getObjType()
```


जब आप Microsoft Visio का उपयोग करके ड्राइंग पेज पर आकार व्यवस्थित करते हैं, तो यह निर्दिष्ट करता है कि वस्तुएँ आरेखों में रखी जा सकती हैं या मार्गित की जा सकती हैं।

**Returns:**
[ObjType](../../com.aspose.diagram/objtype)
### getShapeKeywords() {#getShapeKeywords--}
```
public Str2Value getShapeKeywords()
```


कस्टम मास्टर आकारों को सौंपे गए खोज कुंजीशब्दों को शामिल करता है।

**Returns:**
[Str2Value](../../com.aspose.diagram/str2value)
### getUpdateAlignBox() {#getUpdateAlignBox--}
```
public BoolValue getUpdateAlignBox()
```


निर्दिष्ट करता है कि नियंत्रण हैंडल को स्थानांतरित करने पर आकार के चयन आयत को पुनः गणना किया जाए या नहीं।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getWalkPreference() {#getWalkPreference--}
```
public WalkPreference getWalkPreference()
```


निर्दिष्ट करता है कि 1-डायमेंशन आकार का अंत बिंदु गतिशील गोंद का उपयोग करके, जब आकार को अस्पष्ट स्थिति में ले जाया जाता है, तो वह क्षैतिज या लंबवत कनेक्शन बिंदु पर जाता है या नहीं।

**Returns:**
[WalkPreference](../../com.aspose.diagram/walkpreference)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDropSource() {#isDropSource--}
```
public BoolValue isDropSource()
```


निर्दिष्ट करता है कि आकार को समूह पर ड्रॉप करके समूह में जोड़ा जा सकता है या नहीं।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### isReplaceLockShapeData() {#isReplaceLockShapeData--}
```
public BoolValue isReplaceLockShapeData()
```


इंगित करता है कि मास्टर आकार में निर्दिष्ट कोशिकाओं के मान, आकार प्रतिस्थापन संचालन के दौरान प्रतिस्थापित हो रहे आकार के मानों (स्थानीय मानों सहित) को अधिलेखित करते हैं या नहीं।

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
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


इस गुण के विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/misc\#getDel--)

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

