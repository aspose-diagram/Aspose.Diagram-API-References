---
title: "क्लास Protection"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Protection class. लॉकिंग आकृति में अनजाने परिवर्तन को रोकने में मदद करती है, लेकिन अन्य परिस्थितियों में माइक्रोसॉफ्ट विजियो को मान रीसेट करने से नहीं रोकती। यह ShapeSheet विंडो में किए गए परिवर्तनों से भी सुरक्षा नहीं देती।"
type: docs
url: /hi/net/aspose.diagram/protection/
---
## Protection class

लॉकिंग शैप में अनजाने बदलावों को रोकने में मदद करती है, लेकिन अन्य परिस्थितियों में Microsoft Visio को मान रीसेट करने से नहीं रोकती। यह ShapeSheet विंडो में किए गए बदलावों से भी सुरक्षा नहीं देती।

```csharp
public class Protection
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [Del](../../aspose.diagram/protection/del/) { get; set; } | एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। मान 1 दर्शाता है कि तत्व स्थानीय रूप से हटाया गया था। |
| [LockAspect](../../aspose.diagram/protection/lockaspect/) { get; } | निर्दिष्ट करता है कि क्या आकृति का अनुपात लॉक है। यदि लॉक है, तो आकृति केवल अनुपातिक रूप से आकार बदला जा सकता है; इसे एकल आयाम में आकार नहीं दिया जा सकता। |
| [LockBegin](../../aspose.diagram/protection/lockbegin/) { get; } | निर्दिष्ट करता है कि क्या 1‑डी आकृति का प्रारंभ बिंदु किसी विशिष्ट स्थान पर लॉक है। |
| [LockCalcWH](../../aspose.diagram/protection/lockcalcwh/) { get; } | निर्दिष्ट करता है कि क्या आकृति का चयन आयत लॉक है ताकि जब कोई शिखर संपादित किया जाए या Geom तत्व में तत्व प्रकार बदला जाए तो इसे पुनः गणना न किया जा सके। |
| [LockCrop](../../aspose.diagram/protection/lockcrop/) { get; } | निर्दिष्ट करता है कि क्या विदेशी वस्तु को माइक्रोसॉफ्ट विजियो में Crop टूल से क्रॉप करने से रोकने के लिए लॉक किया गया है। |
| [LockCustProp](../../aspose.diagram/protection/lockcustprop/) { get; } | निर्धारित करता है कि क्या उपयोगकर्ता उपयोगकर्ता इंटरफ़ेस (UI) में Define Custom Properties संवाद बॉक्स का उपयोग करके कस्टम प्रॉपर्टीज़ को जोड़, हट या संशोधित कर सकता है। |
| [LockDelete](../../aspose.diagram/protection/lockdelete/) { get; } | निर्दिष्ट करता है कि क्या आकृति को हटाने से रोकने के लिए लॉक किया गया है। |
| [LockEnd](../../aspose.diagram/protection/lockend/) { get; } | निर्दिष्ट करता है कि 1‑डी आकार का अंत बिंदु किसी विशिष्ट स्थान पर लॉक है या नहीं। |
| [LockFormat](../../aspose.diagram/protection/lockformat/) { get; } | निर्दिष्ट करता है कि आकार का फ़ॉर्मेटिंग लॉक है जिससे इसे बदला नहीं जा सकता। विशेष रूप से, यह तत्व टेक्स्ट, लाइन और फ़िल फ़ॉर्मेटिंग को बदलने या यह बदलने से बचाता है कि आकार किस Style तत्व से विरासत में लेता है। |
| [LockFromGroupFormat](../../aspose.diagram/protection/lockfromgroupformat/) { get; } | Visio उपयोगकर्ता इंटरफ़ेस में पैरेंट समूह आकार पर लागू होने वाले फ़ॉर्मेटिंग परिवर्तनों को ब्लॉक करने की अनुमति देता है, जो अन्यथा व्यक्तिगत समूह आकारों तक पहुँचते। |
| [LockGroup](../../aspose.diagram/protection/lockgroup/) { get; } | निर्दिष्ट करता है कि समूह लॉक है जिससे इसे अनग्रुप नहीं किया जा सकता। |
| [LockHeight](../../aspose.diagram/protection/lockheight/) { get; } | निर्दिष्ट करता है कि आकार की ऊँचाई लॉक है या नहीं। यदि लॉक है, तो आकार को पुनः आकार देने पर उसकी ऊँचाई अपरिवर्तित रहती है। |
| [LockMoveX](../../aspose.diagram/protection/lockmovex/) { get; } | निर्दिष्ट करता है कि आकार की क्षैतिज स्थिति लॉक है जिससे इसे क्षैतिज रूप से नहीं हिलाया जा सकता। |
| [LockMoveY](../../aspose.diagram/protection/lockmovey/) { get; } | निर्दिष्ट करता है कि आकार की लंबवत स्थिति लॉक है जिससे इसे लंबवत रूप से नहीं हिलाया जा सकता। |
| [LockRotate](../../aspose.diagram/protection/lockrotate/) { get; } | निर्दिष्ट करता है कि आकार को Microsoft Visio में Rotation टूल या Rotate Left/Rotate Right कमांड से घुमाने से रोकने के लिए लॉक किया गया है या नहीं। |
| [LockSelect](../../aspose.diagram/protection/lockselect/) { get; } | निर्दिष्ट करता है कि क्या आकृति का चयन आयत लॉक है ताकि जब कोई शिखर संपादित किया जाए या Geom तत्व में तत्व प्रकार बदला जाए तो इसे पुनः गणना न किया जा सके। |
| [LockTextEdit](../../aspose.diagram/protection/locktextedit/) { get; } | निर्दिष्ट करता है कि आकार के टेक्स्ट को लॉक किया गया है जिससे इसे संपादित नहीं किया जा सकता। हालांकि, टेक्स्ट को अभी भी स्टाइल लागू करके, टेक्स्ट डायलॉग बॉक्स के फ़ॉन्ट टैब में Style विकल्पों का उपयोग करके फ़ॉर्मेट किया जा सकता है। |
| [LockThemeColors](../../aspose.diagram/protection/lockthemecolors/) { get; } | उपयोगकर्ताओं को आकार पर थीम रंग लागू करने से रोकता है। |
| [LockThemeEffects](../../aspose.diagram/protection/lockthemeeffects/) { get; } | उपयोगकर्ताओं को आकार पर थीम इफ़ेक्ट लागू करने से रोकता है। |
| [LockVtxEdit](../../aspose.diagram/protection/lockvtxedit/) { get; } | निर्दिष्ट करता है कि आकार के शीर्ष बिंदु लॉक हैं जिससे उन्हें टूलबार के किसी भी टूल से संपादित नहीं किया जा सकता। |
| [LockWidth](../../aspose.diagram/protection/lockwidth/) { get; } | निर्दिष्ट करता है कि आकार की चौड़ाई लॉक है जिससे आकार को पुनः आकार देने पर यह अपरिवर्तित रहती है। |

### संबंधित देखें

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


