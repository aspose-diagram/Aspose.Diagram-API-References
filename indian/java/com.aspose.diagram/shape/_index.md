---
title: "आकार"
second_title: "Aspose.Diagram for Java API Reference"
description: "मास्टर पेज या समूह आकार तत्व में आकार को परिभाषित करने वाले तत्वों को शामिल करता है।"
type: docs
weight: 378
url: /hi/java/com.aspose.diagram/shape/
---

**Inheritance:**
java.lang.Object
```
public class Shape
```

ऐसे तत्व शामिल करता है जो मास्टर, पृष्ठ, या समूह आकार तत्व में आकार को परिभाषित करते हैं।
## कंस्ट्रक्टर्स

| कंस्ट्रक्टर | विवरण |
| --- | --- |
| [Shape()](#Shape--) | कंस्ट्रक्टर। |
## मेथड्स

| मेथड | विवरण |
| --- | --- |
| [bringForward()](#bringForward--) | आकार को z-क्रम में एक स्थिति आगे ले जाता है। |
| [bringToFront()](#bringToFront--) | आकार को z-क्रम के सामने ले आता है। |
| [centerDrawing()](#centerDrawing--) | पृष्ठ के विस्तार के सापेक्ष आकार को केंद्रित करें |
| [connectedShapes(int flag, String categoryFilter)](#connectedShapes-int-java.lang.String-) | एक एरे लौटाता है जिसमें उन आकारों के पहचानकर्ता (IDs) होते हैं जो इस आकार से जुड़े होते हैं। |
| [convertToGroup()](#convertToGroup--) | एक चयन या किसी अन्य एप्लिकेशन से वस्तु (एक लिंक्ड या एम्बेडेड वस्तु) को समूह में परिवर्तित करता है। |
| [copy(Shape source)](#copy-com.aspose.diagram.Shape-) |  |
| [dependsOnShapes()](#dependsOnShapes--) | एक एरे लौटाता है जिसमें उन आकारों के पहचानकर्ता होते हैं जो किसी आकार पर निर्भर होते हैं। |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActiveXControl()](#getActiveXControl--) | ActiveX नियंत्रण को प्राप्त करता है। |
| [getActs()](#getActs--) | Act तत्वों का एक संग्रह शामिल करता है। |
| [getAlign()](#getAlign--) | आकार की उस गाइड या गाइड पॉइंट के सापेक्ष संरेखण को दर्शाता है, जिससे आकार जुड़ा हुआ है। |
| [getChars()](#getChars--) | Char तत्वों का संग्रह शामिल करता है। |
| [getClass()](#getClass--) |  |
| [getClippingPath()](#getClippingPath--) | Clipping Path स्ट्रिंग मान को शामिल करता है। |
| [getConnectionABCDs()](#getConnectionABCDs--) | ConnectionABCD तत्वों का संग्रह शामिल करता है। |
| [getConnections()](#getConnections--) | Connection तत्वों का संग्रह शामिल करता है। |
| [getConnectorRule()](#getConnectorRule--) | एक connectorRule लौटाता है जिसमें आकार का ID और कनेक्शन शामिल होते हैं जो आकार से जुड़े होते हैं। |
| [getConnectorsType()](#getConnectorsType--) | कनेक्टर प्रकार प्राप्त करें |
| [getContainerProperties()](#getContainerProperties--) | आकार की ContainerProperties को शामिल करता है। |
| [getControlData()](#getControlData--) | नियंत्रण का डेटा प्राप्त करता है। |
| [getControls()](#getControls--) | Control तत्वों का संग्रह शामिल करता है। |
| [getData1()](#getData1--) | एक मनमाना स्ट्रिंग मान शामिल करता है जिसका उपयोग आकार के बारे में अतिरिक्त जानकारी प्रदान करने के लिए किया जाता है। |
| [getData2()](#getData2--) | एक मनमाना स्ट्रिंग मान शामिल करता है जिसका उपयोग आकार के बारे में अतिरिक्त जानकारी प्रदान करने के लिए किया जाता है। |
| [getData3()](#getData3--) | एक मनमाना स्ट्रिंग मान शामिल करता है जिसका उपयोग आकार के बारे में अतिरिक्त जानकारी प्रदान करने के लिए किया जाता है। |
| [getDel()](#getDel--) | एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। |
| [getDiagram()](#getDiagram--) | Visio वस्तुओं की पदानुक्रम का मूल तत्व। |
| [getDisplayText()](#getDisplayText--) | इंटरफ़ेस पर प्रदर्शित पाठ प्राप्त करें |
| [getEvent()](#getEvent--) | ऐसे तत्व शामिल हैं जो आकार इवेंट्स को नियंत्रित करने वाले फ़ॉर्मूले निर्दिष्ट करते हैं। |
| [getFields()](#getFields--) | Field तत्वों का संग्रह शामिल करता है। |
| [getFill()](#getFill--) | आकार और उसके ड्रॉप शैडो के वर्तमान फ़िल फ़ॉर्मेटिंग मानों को शामिल करता है, जिसमें पैटर्न, फ़ोरग्राउंड रंग, और बैकग्राउंड रंग शामिल हैं। |
| [getFillStyle()](#getFillStyle--) | StyleSheet जिससे यह आकार fill फ़ॉर्मेटिंग विरासत में लेता है। |
| [getForeign()](#getForeign--) | Microsoft Visio दस्तावेज़ में उपयोग किए गए किसी अन्य प्रोग्राम के ऑब्जेक्ट की चौड़ाई और ऊँचाई निर्दिष्ट करने वाले तत्व शामिल करता है। |
| [getForeignData()](#getForeignData--) | Windows मेटाफाइल, बिटमैप, या OLE डेटा जैसे चित्र डेटा के MIME (Multipurpose Internet Mail Extensions) एन्कोडेड BLOB को शामिल करता है। |
| [getGeoms()](#getGeoms--) | Geom तत्वों का संग्रह शामिल करता है। |
| [getGroup()](#getGroup--) | ऐसे तत्व शामिल हैं जो यह नियंत्रित करते हैं कि आप समूह में आकार कैसे जोड़ते हैं, समूह के सदस्यों को कैसे स्थानांतरित करते हैं, और समूहों का चयन कैसे करते हैं। |
| [getHelp()](#getHelp--) | ऐसे तत्व शामिल हैं जो Shape तत्व की हेल्प फ़ाइल विषय और कॉपीराइट जानकारी निर्दिष्ट करते हैं। |
| [getHyperlinks()](#getHyperlinks--) | Hyperlink तत्वों का एक संग्रह शामिल करता है। |
| [getID()](#getID--) | तत्व के पैरेंट तत्व के भीतर अद्वितीय ID। |
| [getImage()](#getImage--) | एक बिटमैप के लिए गामा, चमक, कंट्रास्ट, ब्लर, शार्पन, डिनॉइज़, और ट्रांसपेरेंसी मानों को शामिल करता है। |
| [getInheritActs()](#getInheritActs--) | मास्टर आकार द्वारा विरासत में मिले आकार के लिए क्रियाएँ शामिल करता है। |
| [getInheritChars()](#getInheritChars--) | मास्टर आकार द्वारा विरासत में मिले आकार के लिए char मान शामिल करता है। |
| [getInheritConnections()](#getInheritConnections--) | मास्टर आकार द्वारा विरासत में मिले आकार के लिए कनेक्शन शामिल करता है। |
| [getInheritControls()](#getInheritControls--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए नियंत्रण शामिल हैं। |
| [getInheritEvent()](#getInheritEvent--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए इवेंट शामिल है। |
| [getInheritFields()](#getInheritFields--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए फ़ील्ड शामिल हैं। |
| [getInheritFill()](#getInheritFill--) | पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए भराव फ़ॉर्मेटिंग मान शामिल हैं। |
| [getInheritGeoms()](#getInheritGeoms--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए जियोम्स मान शामिल हैं। |
| [getInheritGroup()](#getInheritGroup--) |  |
| [getInheritHelp()](#getInheritHelp--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए सहायता शामिल है। |
| [getInheritHyperlinks()](#getInheritHyperlinks--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए हाइपरलिंक शामिल हैं। |
| [getInheritLayerMem()](#getInheritLayerMem--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए लेयरमेम शामिल है। |
| [getInheritLayout()](#getInheritLayout--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए लेआउट शामिल है। |
| [getInheritLine()](#getInheritLine--) | पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए लाइन फ़ॉर्मेटिंग मान शामिल हैं। |
| [getInheritMisc()](#getInheritMisc--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए विविध शामिल हैं। |
| [getInheritParas()](#getInheritParas--) | पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए पैराग्राफ शामिल हैं। |
| [getInheritProps()](#getInheritProps--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए प्रॉप्स शामिल हैं। |
| [getInheritProtection()](#getInheritProtection--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए सुरक्षा शामिल है। |
| [getInheritScratchs()](#getInheritScratchs--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए स्क्रैचेस शामिल हैं। |
| [getInheritTabs()](#getInheritTabs--) | पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए टैब्स शामिल हैं। |
| [getInheritTextBlock()](#getInheritTextBlock--) | पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए टेक्स्टब्लॉक मान शामिल हैं। |
| [getInheritTextXForm()](#getInheritTextXForm--) | पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए टेक्स्टएक्सफ़ॉर्म मान शामिल हैं। |
| [getInheritUsers()](#getInheritUsers--) | मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए उपयोगकर्ता शामिल हैं। |
| [getInheritXForm()](#getInheritXForm--) |  |
| [getInheritXForm1D()](#getInheritXForm1D--) |  |
| [getLayerMem()](#getLayerMem--) | LayerMember तत्व को शामिल करता है, जो प्रत्येक लेयर को निर्दिष्ट करता है जिससे आकार असाइन किया गया है। |
| [getLayout()](#getLayout--) | आकार प्लेसमेंट और कनेक्टर रूटिंग सेटिंग्स को नियंत्रित करने वाले तत्वों को शामिल करता है। |
| [getLine()](#getLine--) | ऐसे तत्व शामिल करता है जो आकार के लिए रेखा गुणों को नियंत्रित करते हैं, जैसे पैटर्न, वजन, और रंग। |
| [getLineStyle()](#getLineStyle--) | स्टाइलशीट जिससे यह आकार लाइन फ़ॉर्मेटिंग विरासत में लेता है |
| [getMaster()](#getMaster--) | मास्टर जिससे आकार अपना डेटा विरासत में लेता है। |
| [getMasterShape()](#getMasterShape--) | यह गुण केवल उन आकारों में मौजूद हो सकता है जो समूह आकार के सदस्य हैं, और समूह एक मास्टर का उदाहरण है। |
| [getMisc()](#getMisc--) | ऐसे तत्व शामिल हैं जो Shape तत्व की हेल्प फ़ाइल विषय और कॉपीराइट जानकारी निर्दिष्ट करते हैं। |
| [getName()](#getName--) | तत्व का नाम। |
| [getNameU()](#getNameU--) | तत्व का सार्वभौमिक नाम। |
| [getOneD()](#getOneD--) | निर्धारित करता है कि आकार एक-आयामी (1-D) वस्तु के रूप में व्यवहार करता है या नहीं। |
| [getPage()](#getPage--) | Visio वस्तुओं की पदानुक्रम का मूल तत्व। |
| [getParas()](#getParas--) | Para तत्वों का संग्रह शामिल करता है। |
| [getParentShape()](#getParentShape--) | आकार का पैरेंट। |
| [getProps()](#getProps--) | Prop तत्वों का एक संग्रह शामिल करता है। |
| [getProtection()](#getProtection--) | लॉकिंग आकृति में अनजाने परिवर्तन को रोकने में मदद करती है, लेकिन अन्य परिस्थितियों में Microsoft Visio को मान रीसेट करने से नहीं रोकती। |
| [getPureText()](#getPureText--) | टेक्स्ट स्ट्रिंग प्राप्त करें |
| [getRelationFlag(Shape shape)](#getRelationFlag-com.aspose.diagram.Shape-) | RelationFlag को लौटाता है जो एक आकार और दूसरे आकार के बीच संबंध को दर्शाता है। |
| [getRelationShapeCollection()](#getRelationShapeCollection--) | RelationShapeCollection को लौटाता है जो एक आकार के संबंधी आकारों का प्रतिनिधित्व करता है। |
| [getRootShape()](#getRootShape--) | यदि यह आकार एक मास्टर इंस्टेंस का हिस्सा है तो इंस्टेंस का शीर्ष-स्तर आकार लौटाता है। |
| [getScratchs()](#getScratchs--) | Scratch तत्वों का एक संग्रह शामिल करता है। |
| [getShapes()](#getShapes--) | Shape तत्वों का एक संग्रह शामिल करता है। |
| [getSmartTagDefs()](#getSmartTagDefs--) | SmartTagDef तत्वों का एक संग्रह शामिल करता है। |
| [getTabsCollection()](#getTabsCollection--) | Tab तत्वों का संग्रह शामिल है। |
| [getText()](#getText--) | एक आकार का पाठ शामिल है। |
| [getTextBlock()](#getTextBlock--) | ऐसे तत्व शामिल हैं जो आकार के टेक्स्ट ब्लॉक में पाठ की संरेखण, मार्जिन और डिफ़ॉल्ट टैब स्टॉप स्थितियों को निर्दिष्ट करते हैं। |
| [getTextStyle()](#getTextStyle--) | StyleSheet जिससे यह आकार पाठ स्वरूपण विरासत में लेता है। |
| [getTextXForm()](#getTextXForm--) | ऐसे तत्व शामिल हैं जो आकार के टेक्स्ट ब्लॉक के स्थान जानकारी को निर्दिष्ट करते हैं। |
| [getThreeDFormat()](#getThreeDFormat--) | ThreeDFormat प्राप्त करता है। |
| [getTwoD()](#getTwoD--) | निर्धारित करता है कि क्या आकार दो‑आयामी (2‑D) वस्तु के रूप में व्यवहार करता है। |
| [getType()](#getType--) | एक आकार का प्रकार। |
| [getUniqueID()](#getUniqueID--) | एक GUID (वैश्विक रूप से अद्वितीय पहचानकर्ता) जो आकार को सौंपा गया है। |
| [getUsers()](#getUsers--) | User तत्वों का एक संग्रह शामिल करता है। |
| [getXForm()](#getXForm--) | एक आकार के बारे में सामान्य स्थिति जानकारी निर्दिष्ट करने वाले तत्वों को शामिल करता है। |
| [getXForm1D()](#getXForm1D--) | 1-डायमेंशन आकार के प्रारंभ बिंदु और अंत बिंदु के x और y निर्देशांक शामिल करता है। |
| [getZOrderIndex()](#getZOrderIndex--) | गाइड आकार को छोड़कर z‑order में एक आकार का सूचकांक लौटाता है। |
| [gluedShapes(int flag, String categoryFilter, Shape otherShape)](#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-) | एक एरे लौटाता है जिसमें उन आकारों के पहचानकर्ता होते हैं जो किसी आकार से चिपके होते हैं। |
| [hasThemeColor()](#hasThemeColor--) | जाँचता है कि क्या आकार में थीम रंग है। |
| [hashCode()](#hashCode--) |  |
| [isConnected(Shape shape)](#isConnected-com.aspose.diagram.Shape-) | संकेत करता है कि क्या ये दो आकार जुड़े हुए हैं। |
| [isContain(Shape shape)](#isContain-com.aspose.diagram.Shape-) | संकेत करता है कि क्या यह आकार किसी अन्य आकार को समाहित करता है। |
| [isGlued(Shape shape)](#isGlued-com.aspose.diagram.Shape-) | संकेत करता है कि क्या ये दो आकार चिपके हुए हैं। |
| [isInGroup()](#isInGroup--) | संकेत करता है कि क्या यह आकार समूह आकार में है। |
| [isIntersect(Shape shape)](#isIntersect-com.aspose.diagram.Shape-) | संकेत करता है कि क्या यह आकार किसी अन्य आकार को प्रतिच्छेद करता है। |
| [move(double dX, double dY)](#move-double-double-) | वर्तमान स्थिति से dX और dY इंच की दूरी पर आकार को स्थानांतरित करता है। |
| [moveTo(double newPinX, double newPinY)](#moveTo-double-double-) | पृष्ठ पर नई निरपेक्ष स्थिति पर आकार को स्थानांतरित करता है। |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshData()](#refreshData--) |  |
| [refreshData(CalculateOptions options)](#refreshData-com.aspose.diagram.CalculateOptions-) | आकार के पाठ या अन्य को बदलते समय xform, कनेक्शन और geom सहित आकार की स्थिति को रीफ़्रेश करता है। |
| [replaceText(String text, String replaceText)](#replaceText-java.lang.String-java.lang.String-) | एक आकार की पाठ स्ट्रिंग को बदलें। |
| [sendBackward()](#sendBackward--) | z‑order में आकार को एक स्थिति पीछे ले जाता है। |
| [sendToBack()](#sendToBack--) | z‑order के पीछे आकार को ले जाता है। |
| [setAngle(double angle)](#setAngle-double-) | आकार का नया कोण सेट करता है। |
| [setClippingPath(String value)](#setClippingPath-java.lang.String-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) |
| [setConnectorJumpValue(int code, int style)](#setConnectorJumpValue-int-int-) | कनेक्टर के लिए जंप कोड मान और जंप शैली मान सेट करें |
| [setConnectorsType(int type)](#setConnectorsType-int-) | कनेक्टर प्रकार सेट करें |
| [setContainerProperties(ContainerProperties value)](#setContainerProperties-com.aspose.diagram.ContainerProperties-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--) |
| [setData1(String value)](#setData1-java.lang.String-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getData1()](../../com.aspose.diagram/shape\#getData1--) |
| [setData2(String value)](#setData2-java.lang.String-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getData2()](../../com.aspose.diagram/shape\#getData2--) |
| [setData3(String value)](#setData3-java.lang.String-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getData3()](../../com.aspose.diagram/shape\#getData3--) |
| [setDel(int value)](#setDel-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/shape\#getDel--) |
| [setDiagram(Diagram value)](#setDiagram-com.aspose.diagram.Diagram-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--) |
| [setEvent(Event value)](#setEvent-com.aspose.diagram.Event-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getEvent()](../../com.aspose.diagram/shape\#getEvent--) |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--) |
| [setHeight(double height)](#setHeight-double-) | आकार की नई ऊँचाई सेट करता है। |
| [setID(long value)](#setID-long-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getID()](../../com.aspose.diagram/shape\#getID--) |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--) |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getMaster()](../../com.aspose.diagram/shape\#getMaster--) |
| [setMasterShape(Shape value)](#setMasterShape-com.aspose.diagram.Shape-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--) |
| [setName(String value)](#setName-java.lang.String-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getName()](../../com.aspose.diagram/shape\#getName--) |
| [setNameU(String value)](#setNameU-java.lang.String-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getNameU()](../../com.aspose.diagram/shape\#getNameU--) |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getPage()](../../com.aspose.diagram/shape\#getPage--) |
| [setParentShape(Shape value)](#setParentShape-com.aspose.diagram.Shape-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--) |
| [setPresetTheme(int value)](#setPresetTheme-int-) | इस आकार पर एक प्रीसेट थीम लागू करें |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | इस आकार पर एक प्रीसेट थीम वैरिएंट क्विकस्टाइल लागू करें |
| [setPresetThemeStyleMatrics(int styleIndex, int colorIndex)](#setPresetThemeStyleMatrics-int-int-) | इस आकार पर एक प्रीसेट थीम वैरिएंट क्विकस्टाइल लागू करें, जैसे आकार शैली ड्रॉपडाउन सूची में थीम स्टाइल विकल्प |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | इस आकार पर एक प्रीसेट थीम वैरिएंट लागू करें |
| [setProps(PropCollection value)](#setProps-com.aspose.diagram.PropCollection-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getProps()](../../com.aspose.diagram/shape\#getProps--) |
| [setText(Text value)](#setText-com.aspose.diagram.Text-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getText()](../../com.aspose.diagram/shape\#getText--) |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--) |
| [setTwoD(boolean value)](#setTwoD-boolean-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--) |
| [setType(int value)](#setType-int-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getType()](../../com.aspose.diagram/shape\#getType--) |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--) |
| [setWidth(double width)](#setWidth-double-) | शैप की नई चौड़ाई सेट करता है। |
| [setXForm(XForm value)](#setXForm-com.aspose.diagram.XForm-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getXForm()](../../com.aspose.diagram/shape\#getXForm--) |
| [setXForm1D(XForm1D value)](#setXForm1D-com.aspose.diagram.XForm1D-) | इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--) |
| [toHTML(InputStream stream, HTMLSaveOptions options)](#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-) | निर्दिष्ट फ़ॉर्मेट में शैप HTML बनाता है और इसे स्ट्रीम में सहेजता है। |
| [toHTML(OutputStream stream, HTMLSaveOptions options)](#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-) | निर्दिष्ट फ़ॉर्मेट में शैप HTML बनाता है और इसे स्ट्रीम में सहेजता है। |
| [toHTML(String fileName, HTMLSaveOptions options)](#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-) | HTML बनाता है और इसे फ़ाइल में सहेजता है। |
| [toImage(InputStream stream, ImageSaveOptions options)](#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-) | निर्दिष्ट फ़ॉर्मेट में शैप इमेज बनाता है और इसे स्ट्रीम में सहेजता है। |
| [toImage(OutputStream stream, ImageSaveOptions options)](#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-) | निर्दिष्ट फ़ॉर्मेट में शैप इमेज बनाता है और इसे स्ट्रीम में सहेजता है। |
| [toImage(String imageFile, ImageSaveOptions options)](#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-) | शैप इमेज बनाता है और इसे फ़ाइल में सहेजता है। |
| [toPdf(InputStream stream)](#toPdf-java.io.InputStream-) | शैप PDF बनाता है और इसे स्ट्रीम में सहेजता है। |
| [toPdf(OutputStream stream)](#toPdf-java.io.OutputStream-) | शैप PDF बनाता है और इसे स्ट्रीम में सहेजता है। |
| [toPdf(String fileName)](#toPdf-java.lang.String-) | शैप को PDF फ़ाइल में सहेजता है। |
| [toString()](#toString--) |  |
| [toSvg(String fileName, SVGSaveOptions options)](#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-) | शैप को SVG फ़ाइल में सहेजता है। |
| [ungroup()](#ungroup--) | शैप को अनग्रुप करें |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Shape() {#Shape--}
```
public Shape()
```


कंस्ट्रक्टर।

### bringForward() {#bringForward--}
```
public void bringForward()
```


आकार को z-क्रम में एक स्थिति आगे ले जाता है।

### bringToFront() {#bringToFront--}
```
public void bringToFront()
```


आकार को z-क्रम के सामने ले आता है।

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


पृष्ठ के विस्तार के सापेक्ष आकार को केंद्रित करें

### connectedShapes(int flag, String categoryFilter) {#connectedShapes-int-java.lang.String-}
```
public long[] connectedShapes(int flag, String categoryFilter)
```


एक एरे लौटाता है जिसमें उन आकारों के पहचानकर्ता (IDs) होते हैं जो इस आकार से जुड़े होते हैं।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| flag | int | कनेक्टरों की दिशा के आधार पर लौटाए गए शैप IDs की एरे को फ़िल्टर करता है। संभावित मानों के लिए Remarks देखें Aspose.Diagram.ConnectedShapesFlags। |
| categoryFilter | java.lang.String | निर्दिष्ट categoryString से मेल खाने वाले शैप IDs तक सीमित करके लौटाए गए शैप IDs की एरे को फ़िल्टर करता है। |

**Returns:**
long[] - IDs एरे।
### convertToGroup() {#convertToGroup--}
```
public void convertToGroup()
```


एक चयन या किसी अन्य एप्लिकेशन से वस्तु (एक लिंक्ड या एम्बेडेड वस्तु) को समूह में परिवर्तित करता है।

### copy(Shape source) {#copy-com.aspose.diagram.Shape-}
```
public void copy(Shape source)
```




**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| source | [Shape](../../com.aspose.diagram/shape) | स्रोत शैप |

### dependsOnShapes() {#dependsOnShapes--}
```
public long[] dependsOnShapes()
```


एक एरे लौटाता है जिसमें उन आकारों के पहचानकर्ता होते हैं जो किसी आकार पर निर्भर होते हैं।

**Returns:**
long[] - IDs एरे।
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
### getActiveXControl() {#getActiveXControl--}
```
public ActiveXControl getActiveXControl()
```


ActiveX नियंत्रण को प्राप्त करता है।

**Returns:**
[ActiveXControl](../../com.aspose.diagram/activexcontrol)
### getActs() {#getActs--}
```
public ActCollection getActs()
```


Act तत्वों का एक संग्रह शामिल करता है।

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getAlign() {#getAlign--}
```
public Align getAlign()
```


एक आकार की संरेखण को उस गाइड या गाइड बिंदु के सापेक्ष दर्शाता है जिससे आकार चिपका हुआ है। Align तत्व केवल उन आकारों के लिए दिखाई देता है जो गाइड या गाइड बिंदुओं से चिपके होते हैं।

**Returns:**
[Align](../../com.aspose.diagram/align)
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
### getClippingPath() {#getClippingPath--}
```
public String getClippingPath()
```


Clipping Path स्ट्रिंग मान को शामिल करता है।

**Returns:**
java.lang.String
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
### getConnectorRule() {#getConnectorRule--}
```
public ConnectorRule getConnectorRule()
```


एक connectorRule लौटाता है जिसमें आकार का ID और कनेक्शन शामिल होते हैं जो आकार से जुड़े होते हैं।

**Returns:**
[ConnectorRule](../../com.aspose.diagram/connectorrule) - ConnectorRule.
### getConnectorsType() {#getConnectorsType--}
```
public int getConnectorsType()
```


कनेक्टर प्रकार प्राप्त करें

**Returns:**
int
### getContainerProperties() {#getContainerProperties--}
```
public ContainerProperties getContainerProperties()
```


आकार की ContainerProperties को शामिल करता है।

**Returns:**
[ContainerProperties](../../com.aspose.diagram/containerproperties)
### getControlData() {#getControlData--}
```
public byte[] getControlData()
```


नियंत्रण का डेटा प्राप्त करता है।

**Returns:**
byte[]
### getControls() {#getControls--}
```
public ControlCollection getControls()
```


Control तत्वों का संग्रह शामिल करता है।

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getData1() {#getData1--}
```
public String getData1()
```


एक मनमाना स्ट्रिंग मान शामिल करता है जिसका उपयोग आकार के बारे में अतिरिक्त जानकारी प्रदान करने के लिए किया जाता है।

**Returns:**
java.lang.String
### getData2() {#getData2--}
```
public String getData2()
```


एक मनमाना स्ट्रिंग मान शामिल करता है जिसका उपयोग आकार के बारे में अतिरिक्त जानकारी प्रदान करने के लिए किया जाता है।

**Returns:**
java.lang.String
### getData3() {#getData3--}
```
public String getData3()
```


एक मनमाना स्ट्रिंग मान शामिल करता है जिसका उपयोग आकार के बारे में अतिरिक्त जानकारी प्रदान करने के लिए किया जाता है।

**Returns:**
java.lang.String
### getDel() {#getDel--}
```
public int getDel()
```


एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। मान 1 दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है।

**Returns:**
int
### getDiagram() {#getDiagram--}
```
public Diagram getDiagram()
```


Visio वस्तुओं की पदानुक्रम का मूल तत्व।

**Returns:**
[Diagram](../../com.aspose.diagram/diagram)
### getDisplayText() {#getDisplayText--}
```
public String getDisplayText()
```


इंटरफ़ेस पर प्रदर्शित पाठ प्राप्त करें

**Returns:**
java.lang.String
### getEvent() {#getEvent--}
```
public Event getEvent()
```


ऐसे तत्व शामिल हैं जो आकार इवेंट्स को नियंत्रित करने वाले फ़ॉर्मूले निर्दिष्ट करते हैं।

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFields() {#getFields--}
```
public FieldCollection getFields()
```


Field तत्वों का संग्रह शामिल करता है।

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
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


StyleSheet जिससे यह आकार fill फ़ॉर्मेटिंग विरासत में लेता है।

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
### getGeoms() {#getGeoms--}
```
public GeomCollection getGeoms()
```


Geom तत्वों का संग्रह शामिल करता है।

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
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
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


Hyperlink तत्वों का एक संग्रह शामिल करता है।

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getID() {#getID--}
```
public long getID()
```


तत्व के पैरेंट तत्व के भीतर अद्वितीय ID।

**Returns:**
long
### getImage() {#getImage--}
```
public Image getImage()
```


एक बिटमैप के लिए गामा, चमक, कंट्रास्ट, ब्लर, शार्पन, डिनॉइज़, और ट्रांसपेरेंसी मानों को शामिल करता है।

**Returns:**
[Image](../../com.aspose.diagram/image)
### getInheritActs() {#getInheritActs--}
```
public ActCollection getInheritActs()
```


मास्टर आकार द्वारा विरासत में मिले आकार के लिए क्रियाएँ शामिल करता है।

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getInheritChars() {#getInheritChars--}
```
public CharCollection getInheritChars()
```


मास्टर आकार द्वारा विरासत में मिले आकार के लिए char मान शामिल करता है।

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getInheritConnections() {#getInheritConnections--}
```
public ConnectionCollection getInheritConnections()
```


मास्टर आकार द्वारा विरासत में मिले आकार के लिए कनेक्शन शामिल करता है।

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getInheritControls() {#getInheritControls--}
```
public ControlCollection getInheritControls()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए नियंत्रण शामिल हैं।

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getInheritEvent() {#getInheritEvent--}
```
public Event getInheritEvent()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए इवेंट शामिल है।

**Returns:**
[Event](../../com.aspose.diagram/event)
### getInheritFields() {#getInheritFields--}
```
public FieldCollection getInheritFields()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए फ़ील्ड शामिल हैं।

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getInheritFill() {#getInheritFill--}
```
public Fill getInheritFill()
```


पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए भराव फ़ॉर्मेटिंग मान शामिल हैं।

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getInheritGeoms() {#getInheritGeoms--}
```
public GeomCollection getInheritGeoms()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए जियोम्स मान शामिल हैं।

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getInheritGroup() {#getInheritGroup--}
```
public Group getInheritGroup()
```




**Returns:**
[Group](../../com.aspose.diagram/group)
### getInheritHelp() {#getInheritHelp--}
```
public Help getInheritHelp()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए सहायता शामिल है।

**Returns:**
[Help](../../com.aspose.diagram/help)
### getInheritHyperlinks() {#getInheritHyperlinks--}
```
public HyperlinkCollection getInheritHyperlinks()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए हाइपरलिंक शामिल हैं।

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getInheritLayerMem() {#getInheritLayerMem--}
```
public LayerMem getInheritLayerMem()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए लेयरमेम शामिल है।

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getInheritLayout() {#getInheritLayout--}
```
public Layout getInheritLayout()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए लेआउट शामिल है।

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getInheritLine() {#getInheritLine--}
```
public Line getInheritLine()
```


पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए लाइन फ़ॉर्मेटिंग मान शामिल हैं।

**Returns:**
[Line](../../com.aspose.diagram/line)
### getInheritMisc() {#getInheritMisc--}
```
public Misc getInheritMisc()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए विविध शामिल हैं।

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getInheritParas() {#getInheritParas--}
```
public ParaCollection getInheritParas()
```


पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए पैराग्राफ शामिल हैं।

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getInheritProps() {#getInheritProps--}
```
public PropCollection getInheritProps()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए प्रॉप्स शामिल हैं।

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getInheritProtection() {#getInheritProtection--}
```
public Protection getInheritProtection()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए सुरक्षा शामिल है।

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getInheritScratchs() {#getInheritScratchs--}
```
public ScratchCollection getInheritScratchs()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए स्क्रैचेस शामिल हैं।

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getInheritTabs() {#getInheritTabs--}
```
public TabsCollection getInheritTabs()
```


पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए टैब्स शामिल हैं।

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getInheritTextBlock() {#getInheritTextBlock--}
```
public TextBlock getInheritTextBlock()
```


पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए टेक्स्टब्लॉक मान शामिल हैं।

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getInheritTextXForm() {#getInheritTextXForm--}
```
public TextXForm getInheritTextXForm()
```


पैरेंट स्टाइल और मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए टेक्स्टएक्सफ़ॉर्म मान शामिल हैं।

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getInheritUsers() {#getInheritUsers--}
```
public UserCollection getInheritUsers()
```


मास्टर आकार द्वारा विरासत में प्राप्त आकार के लिए उपयोगकर्ता शामिल हैं।

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getInheritXForm() {#getInheritXForm--}
```
public XForm getInheritXForm()
```




**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getInheritXForm1D() {#getInheritXForm1D--}
```
public XForm1D getInheritXForm1D()
```




**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getLayerMem() {#getLayerMem--}
```
public LayerMem getLayerMem()
```


LayerMember तत्व को शामिल करता है, जो प्रत्येक लेयर को निर्दिष्ट करता है जिससे आकार असाइन किया गया है।

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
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


स्टाइलशीट जिससे यह आकार लाइन फ़ॉर्मेटिंग विरासत में लेता है

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMaster() {#getMaster--}
```
public Master getMaster()
```


मास्टर जिससे आकार अपना डेटा विरासत में लेता है।

**Returns:**
[Master](../../com.aspose.diagram/master)
### getMasterShape() {#getMasterShape--}
```
public Shape getMasterShape()
```


यह एट्रिब्यूट केवल उन शैप्स में मौजूद हो सकता है जो समूह शैप के सदस्य हैं, और समूह एक मास्टर का इंस्टेंस है। यह एट्रिब्यूट एक ID रखता है जो मास्टर में संबंधित सब-शैप को संदर्भित करता है।

**Returns:**
[Shape](../../com.aspose.diagram/shape)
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
### getOneD() {#getOneD--}
```
public boolean getOneD()
```


निर्धारित करता है कि शैप एक-आयामी (1-D) वस्तु के रूप में व्यवहार करता है या नहीं। केवल-पढ़ने योग्य।

**Returns:**
boolean
### getPage() {#getPage--}
```
public Page getPage()
```


Visio वस्तुओं की पदानुक्रम का मूल तत्व।

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


Para तत्वों का संग्रह शामिल करता है।

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getParentShape() {#getParentShape--}
```
public Shape getParentShape()
```


आकार का पैरेंट।

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getProps() {#getProps--}
```
public PropCollection getProps()
```


Prop तत्वों का एक संग्रह शामिल करता है।

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


लॉकिंग आकृति में अनजाने बदलावों को रोकने में मदद करती है, लेकिन यह माइक्रोसॉफ्ट विजियो को अन्य परिस्थितियों में मानों को रीसेट करने से नहीं रोकती। यह ShapeSheet विंडो में किए गए बदलावों से भी सुरक्षा नहीं देती।

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getPureText() {#getPureText--}
```
public String getPureText()
```


टेक्स्ट स्ट्रिंग प्राप्त करें

**Returns:**
java.lang.String
### getRelationFlag(Shape shape) {#getRelationFlag-com.aspose.diagram.Shape-}
```
public int getRelationFlag(Shape shape)
```


RelationFlag को लौटाता है जो एक आकार और दूसरे आकार के बीच संबंध को दर्शाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | आकार |

**Returns:**
int
### getRelationShapeCollection() {#getRelationShapeCollection--}
```
public RelationShapeCollection getRelationShapeCollection()
```


RelationShapeCollection को लौटाता है जो एक आकार के संबंधी आकारों का प्रतिनिधित्व करता है।

**Returns:**
[RelationShapeCollection](../../com.aspose.diagram/relationshapecollection)
### getRootShape() {#getRootShape--}
```
public Shape getRootShape()
```


यदि यह शैप एक मास्टर इंस्टेंस का हिस्सा है तो इंस्टेंस की शीर्ष-स्तर शैप लौटाता है। केवल-पढ़ने योग्य।

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


Scratch तत्वों का एक संग्रह शामिल करता है।

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Shape तत्वों का एक संग्रह शामिल करता है।

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmartTagDefs() {#getSmartTagDefs--}
```
public SmartTagDefCollection getSmartTagDefs()
```


SmartTagDef तत्वों का एक संग्रह शामिल करता है।

**Returns:**
[SmartTagDefCollection](../../com.aspose.diagram/smarttagdefcollection)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


Tab तत्वों का संग्रह शामिल है।

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getText() {#getText--}
```
public Text getText()
```


एक आकार का पाठ शामिल है।

**Returns:**
[Text](../../com.aspose.diagram/text)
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


StyleSheet जिससे यह आकार पाठ स्वरूपण विरासत में लेता है।

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getTextXForm() {#getTextXForm--}
```
public TextXForm getTextXForm()
```


ऐसे तत्व शामिल हैं जो आकार के टेक्स्ट ब्लॉक के स्थान जानकारी को निर्दिष्ट करते हैं।

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getThreeDFormat() {#getThreeDFormat--}
```
public ThreeDFormat getThreeDFormat()
```


ThreeDFormat प्राप्त करता है।

**Returns:**
[ThreeDFormat](../../com.aspose.diagram/threedformat)
### getTwoD() {#getTwoD--}
```
public boolean getTwoD()
```


निर्धारित करता है कि क्या आकार दो‑आयामी (2‑D) वस्तु के रूप में व्यवहार करता है।

**Returns:**
boolean
### getType() {#getType--}
```
public int getType()
```


शैप का प्रकार। यह निम्नलिखित मानों में से एक हो सकता है: Group, Shape, Guide, या Foreign।

**Returns:**
int
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


एक GUID (वैश्विक रूप से अद्वितीय पहचानकर्ता) जो आकार को सौंपा गया है।

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


User तत्वों का एक संग्रह शामिल करता है।

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getXForm() {#getXForm--}
```
public XForm getXForm()
```


एक आकार के बारे में सामान्य स्थिति जानकारी निर्दिष्ट करने वाले तत्वों को शामिल करता है।

**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getXForm1D() {#getXForm1D--}
```
public XForm1D getXForm1D()
```


एक 1-D आकार के प्रारंभ बिंदु और अंत बिंदु के x- और y-निर्देशांक शामिल करता है। यह तत्व केवल 1-D आकारों के लिए दिखाई देता है।

**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getZOrderIndex() {#getZOrderIndex--}
```
public int getZOrderIndex()
```


गाइड आकार को छोड़कर z‑order में एक आकार का सूचकांक लौटाता है।

**Returns:**
int
### gluedShapes(int flag, String categoryFilter, Shape otherShape) {#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-}
```
public long[] gluedShapes(int flag, String categoryFilter, Shape otherShape)
```


एक एरे लौटाता है जिसमें उन आकारों के पहचानकर्ता होते हैं जो किसी आकार से चिपके होते हैं।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| flag | int | आकारों के कनेक्शन बिंदुओं की आयामिकता और दिशा-निर्देश, जिन्हें लौटाना है। संभावित मानों के लिए Remarks देखेंAspose.Diagram.GluedShapesFlags. |
| categoryFilter | java.lang.String | निर्दिष्ट categoryString से मेल खाने वाले शैप IDs तक सीमित करके लौटाए गए शैप IDs की एरे को फ़िल्टर करता है। |
| otherShape | [Shape](../../com.aspose.diagram/shape) | वैकल्पिक: अतिरिक्त आकार जिससे लौटाए गए आकारों को भी चिपकाया जाना चाहिए, यह [Shape](../../com.aspose.diagram/shape) या null हो सकता है। |

**Returns:**
long[] - IDs एरे।
### hasThemeColor() {#hasThemeColor--}
```
public boolean hasThemeColor()
```


जाँचता है कि क्या आकार में थीम रंग है।

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isConnected(Shape shape) {#isConnected-com.aspose.diagram.Shape-}
```
public boolean isConnected(Shape shape)
```


संकेत करता है कि क्या ये दो आकार जुड़े हुए हैं।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | आकार |

**Returns:**
boolean
### isContain(Shape shape) {#isContain-com.aspose.diagram.Shape-}
```
public boolean isContain(Shape shape)
```


संकेत करता है कि क्या यह आकार किसी अन्य आकार को समाहित करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### isGlued(Shape shape) {#isGlued-com.aspose.diagram.Shape-}
```
public boolean isGlued(Shape shape)
```


संकेत करता है कि क्या ये दो आकार चिपके हुए हैं।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | आकार |

**Returns:**
boolean
### isInGroup() {#isInGroup--}
```
public boolean isInGroup()
```


संकेत करता है कि क्या यह आकार समूह आकार में है।

**Returns:**
boolean
### isIntersect(Shape shape) {#isIntersect-com.aspose.diagram.Shape-}
```
public boolean isIntersect(Shape shape)
```


संकेत करता है कि क्या यह आकार किसी अन्य आकार को प्रतिच्छेद करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### move(double dX, double dY) {#move-double-double-}
```
public void move(double dX, double dY)
```


वर्तमान स्थिति से dX और dY इंच की दूरी पर आकार को स्थानांतरित करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| dX | double | X ऑफसेट double. |
| dY | double | Y ऑफसेट double. |

### moveTo(double newPinX, double newPinY) {#moveTo-double-double-}
```
public void moveTo(double newPinX, double newPinY)
```


पृष्ठ पर नई निरपेक्ष स्थिति पर आकार को स्थानांतरित करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| newPinX | double | आकार के पिन (घुमाव का केंद्र) का नया x-निर्देशांक, जो उसके पैरेंट के मूल बिंदु के सापेक्ष है।double. |
| newPinY | double | आकार के पिन (घुमाव का केंद्र) का नया y-निर्देशांक, जो उसके पैरेंट के मूल बिंदु के सापेक्ष है।double. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### refreshData() {#refreshData--}
```
public void refreshData()
```




### refreshData(CalculateOptions options) {#refreshData-com.aspose.diagram.CalculateOptions-}
```
public void refreshData(CalculateOptions options)
```


आकार के टेक्स्ट या अन्य चीज़ों को बदलते समय xform, कनेक्शन और geom सहित आकार की स्थिति को रीफ़्रेश करता है। हम आकार का डेटा जैसे आकार का टेक्स्ट इकट्ठा करेंगे और फिर आकार की स्थिति की गणना करेंगे। यह मेथड केवल आकार के डेटा को रीफ़्रेश करने के लिए उपयोग किया जाता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| options | [CalculateOptions](../../com.aspose.diagram/calculateoptions) |  |

### replaceText(String text, String replaceText) {#replaceText-java.lang.String-java.lang.String-}
```
public void replaceText(String text, String replaceText)
```


एक आकार की पाठ स्ट्रिंग को बदलें।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| टेक्स्ट | java.lang.String |  |
| replaceText | java.lang.String |  |

### sendBackward() {#sendBackward--}
```
public void sendBackward()
```


z‑order में आकार को एक स्थिति पीछे ले जाता है।

### sendToBack() {#sendToBack--}
```
public void sendToBack()
```


z‑order के पीछे आकार को ले जाता है।

### setAngle(double angle) {#setAngle-double-}
```
public void setAngle(double angle)
```


आकार का नया कोण सेट करता है। कोण की इकाई रेडियन है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| कोण | double | नया कोण जिसकी इकाई रेडियन है, डिग्री नहीं।double. |

### setClippingPath(String value) {#setClippingPath-java.lang.String-}
```
public void setClippingPath(String value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setConnectorJumpValue(int code, int style) {#setConnectorJumpValue-int-int-}
```
public void setConnectorJumpValue(int code, int style)
```


कनेक्टर के लिए जंप कोड मान और जंप शैली मान सेट करें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| कोड | int | जम्प कोड वैल्यू |
| स्टाइल | int | जम्प कोड स्टाइल |

### setConnectorsType(int type) {#setConnectorsType-int-}
```
public void setConnectorsType(int type)
```


कनेक्टर प्रकार सेट करें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| प्रकार | int | कनेक्टर्स प्रकार वैल्यू |

### setContainerProperties(ContainerProperties value) {#setContainerProperties-com.aspose.diagram.ContainerProperties-}
```
public void setContainerProperties(ContainerProperties value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [ContainerProperties](../../com.aspose.diagram/containerproperties) |  |

### setData1(String value) {#setData1-java.lang.String-}
```
public void setData1(String value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getData1()](../../com.aspose.diagram/shape\#getData1--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setData2(String value) {#setData2-java.lang.String-}
```
public void setData2(String value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getData2()](../../com.aspose.diagram/shape\#getData2--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setData3(String value) {#setData3-java.lang.String-}
```
public void setData3(String value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getData3()](../../com.aspose.diagram/shape\#getData3--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getDel()](../../com.aspose.diagram/shape\#getDel--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setDiagram(Diagram value) {#setDiagram-com.aspose.diagram.Diagram-}
```
public void setDiagram(Diagram value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getDiagram()](../../com.aspose.diagram/shape\#getDiagram--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Diagram](../../com.aspose.diagram/diagram) |  |

### setEvent(Event value) {#setEvent-com.aspose.diagram.Event-}
```
public void setEvent(Event value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getEvent()](../../com.aspose.diagram/shape\#getEvent--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Event](../../com.aspose.diagram/event) |  |

### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setHeight(double height) {#setHeight-double-}
```
public void setHeight(double height)
```


आकार की नई ऊँचाई सेट करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| ऊँचाई | double | नई ऊँचाई double. |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getID()](../../com.aspose.diagram/shape\#getID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | long |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getMaster()](../../com.aspose.diagram/shape\#getMaster--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setMasterShape(Shape value) {#setMasterShape-com.aspose.diagram.Shape-}
```
public void setMasterShape(Shape value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getName()](../../com.aspose.diagram/shape\#getName--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getNameU()](../../com.aspose.diagram/shape\#getNameU--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getPage()](../../com.aspose.diagram/shape\#getPage--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentShape(Shape value) {#setParentShape-com.aspose.diagram.Shape-}
```
public void setParentShape(Shape value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getParentShape()](../../com.aspose.diagram/shape\#getParentShape--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


इस आकार पर एक प्रीसेट थीम लागू करें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


इस आकार पर एक प्रीसेट थीम वैरिएंट क्विकस्टाइल लागू करें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setPresetThemeStyleMatrics(int styleIndex, int colorIndex) {#setPresetThemeStyleMatrics-int-int-}
```
public void setPresetThemeStyleMatrics(int styleIndex, int colorIndex)
```


इस आकार पर एक प्रीसेट थीम वैरिएंट क्विकस्टाइल लागू करें, जैसे आकार शैली ड्रॉपडाउन सूची में थीम स्टाइल विकल्प

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| styleIndex | int | स्टाइल मैट्रिक्स की पंक्ति |
| colorIndex | int | स्टाइल मैट्रिक्स का स्तंभ |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


इस आकार पर एक प्रीसेट थीम वैरिएंट लागू करें

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setProps(PropCollection value) {#setProps-com.aspose.diagram.PropCollection-}
```
public void setProps(PropCollection value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getProps()](../../com.aspose.diagram/shape\#getProps--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [PropCollection](../../com.aspose.diagram/propcollection) |  |

### setText(Text value) {#setText-com.aspose.diagram.Text-}
```
public void setText(Text value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getText()](../../com.aspose.diagram/shape\#getText--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [Text](../../com.aspose.diagram/text) |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setTwoD(boolean value) {#setTwoD-boolean-}
```
public void setTwoD(boolean value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getTwoD()](../../com.aspose.diagram/shape\#getTwoD--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | boolean |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getType()](../../com.aspose.diagram/shape\#getType--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | int |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| मान | java.util.UUID |  |

### setWidth(double width) {#setWidth-double-}
```
public void setWidth(double width)
```


शैप की नई चौड़ाई सेट करता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| चौड़ाई | double | नई चौड़ाई डबल। |

### setXForm(XForm value) {#setXForm-com.aspose.diagram.XForm-}
```
public void setXForm(XForm value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getXForm()](../../com.aspose.diagram/shape\#getXForm--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [XForm](../../com.aspose.diagram/xform) |  |

### setXForm1D(XForm1D value) {#setXForm1D-com.aspose.diagram.XForm1D-}
```
public void setXForm1D(XForm1D value)
```


इस प्रॉपर्टी के विवरण के लिए, कृपया देखें [getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--)

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| value | [XForm1D](../../com.aspose.diagram/xform1d) |  |

### toHTML(InputStream stream, HTMLSaveOptions options) {#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(InputStream stream, HTMLSaveOptions options)
```


निर्दिष्ट फ़ॉर्मेट में शैप HTML बनाता है और इसे स्ट्रीम में सहेजता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| stream | java.io.InputStream | आउटपुट स्ट्रीम। |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | अतिरिक्त HTML निर्माण विकल्प |

### toHTML(OutputStream stream, HTMLSaveOptions options) {#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(OutputStream stream, HTMLSaveOptions options)
```


निर्दिष्ट फ़ॉर्मेट में शैप HTML बनाता है और इसे स्ट्रीम में सहेजता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| stream | java.io.OutputStream | आउटपुट स्ट्रीम। |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | अतिरिक्त HTML निर्माण विकल्प |

### toHTML(String fileName, HTMLSaveOptions options) {#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(String fileName, HTMLSaveOptions options)
```


HTML बनाता है और इसे फ़ाइल में सहेजता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| fileName | java.lang.String | पूर्ण पथ के साथ फ़ाइल नाम। |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | HTML सहेजने के विकल्प |

### toImage(InputStream stream, ImageSaveOptions options) {#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(InputStream stream, ImageSaveOptions options)
```


निर्दिष्ट फ़ॉर्मेट में शैप इमेज बनाता है और इसे स्ट्रीम में सहेजता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| stream | java.io.InputStream | आउटपुट स्ट्रीम। |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | अतिरिक्त छवि निर्माण विकल्प |

### toImage(OutputStream stream, ImageSaveOptions options) {#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(OutputStream stream, ImageSaveOptions options)
```


निर्दिष्ट फ़ॉर्मेट में शैप इमेज बनाता है और इसे स्ट्रीम में सहेजता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| stream | java.io.OutputStream | आउटपुट स्ट्रीम। |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | अतिरिक्त छवि निर्माण विकल्प |

### toImage(String imageFile, ImageSaveOptions options) {#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(String imageFile, ImageSaveOptions options)
```


आकार छवि बनाता है और इसे फ़ाइल में सहेजता है। फ़ाइल नाम का एक्सटेंशन छवि के फ़ॉर्मेट को निर्धारित करता है।

छवि का फ़ॉर्मेट फ़ाइल नाम के एक्सटेंशन का उपयोग करके निर्दिष्ट किया जाता है। उदाहरण के लिए, यदि आप "myfile.png" निर्दिष्ट करते हैं, तो छवि PNG फ़ॉर्मेट में सहेजी जाएगी। निम्नलिखित फ़ाइल एक्सटेंशन मान्य हैं: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| imageFile | java.lang.String | पूर्ण पथ के साथ छवि फ़ाइल नाम। |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | अतिरिक्त छवि निर्माण विकल्प |

### toPdf(InputStream stream) {#toPdf-java.io.InputStream-}
```
public void toPdf(InputStream stream)
```


शैप PDF बनाता है और इसे स्ट्रीम में सहेजता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| stream | java.io.InputStream | आउटपुट स्ट्रीम। |

### toPdf(OutputStream stream) {#toPdf-java.io.OutputStream-}
```
public void toPdf(OutputStream stream)
```


शैप PDF बनाता है और इसे स्ट्रीम में सहेजता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| stream | java.io.OutputStream | आउटपुट स्ट्रीम। |

### toPdf(String fileName) {#toPdf-java.lang.String-}
```
public void toPdf(String fileName)
```


शैप को PDF फ़ाइल में सहेजता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| fileName | java.lang.String | पूर्ण पथ के साथ PDF फ़ाइल नाम |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toSvg(String fileName, SVGSaveOptions options) {#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-}
```
public void toSvg(String fileName, SVGSaveOptions options)
```


शैप को SVG फ़ाइल में सहेजता है।

**Parameters:**
| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| fileName | java.lang.String | पूर्ण पथ के साथ SVG फ़ाइल नाम |
| options | [SVGSaveOptions](../../com.aspose.diagram/svgsaveoptions) | SVG सहेजने के विकल्प |

### ungroup() {#ungroup--}
```
public void ungroup()
```


शैप को अनग्रुप करें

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

