---
title: "क्लास PageLayout"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.PageLayout क्लास। उन सेल्स को शामिल करता है जो पेज लेआउट सेटिंग्स को नियंत्रित करते हैं, जैसे पेज पर सभी शैप्स के बीच की दूरी, पेज पर सभी कनेक्टर्स के बीच की दूरी, और पेज पर सभी कनेक्टर्स की रूटिंग शैली।"
type: docs
url: /hi/net/aspose.diagram/pagelayout/
---
## PageLayout class

आकारों और कनेक्टरों के पेज लेआउट सेटिंग्स को नियंत्रित करने वाले सेल्स शामिल करता है, जैसे पेज पर सभी आकारों के बीच की दूरी, पेज पर सभी कनेक्टरों के बीच की दूरी, और पेज पर सभी कनेक्टरों के लिए रूटिंग शैली।

```csharp
public class PageLayout
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [AvenueSizeX](../../aspose.diagram/pagelayout/avenuesizex/) { get; } | जब आप Microsoft Visio का उपयोग करके ड्राइंग पेज पर शैप्स को व्यवस्थित करते हैं, तो शैप्स के बीच की लंबवत दूरी निर्धारित करता है। |
| [AvenueSizeY](../../aspose.diagram/pagelayout/avenuesizey/) { get; } | जब आप Microsoft Visio का उपयोग करके ड्राइंग पेज पर शैप्स को व्यवस्थित करते हैं, तो शैप्स के बीच की लंबवत दूरी निर्धारित करता है। |
| [AvoidPageBreaks](../../aspose.diagram/pagelayout/avoidpagebreaks/) { get; } | जब उपयोगकर्ता Lay Out Shapes (Shape मेन्यू) चुनता है और शैप्स को लेआउट किया जाता है, तो शैप्स पेज पर कैसे रखे जाते हैं, यह निर्दिष्ट करता है। |
| [BlockSizeX](../../aspose.diagram/pagelayout/blocksizex/) { get; } | जब आप Microsoft Visio का उपयोग करके ड्राइंग पेज पर शैप्स को व्यवस्थित करते हैं, तो प्रत्येक शैप को फिट होना आवश्यक लंबवत ब्लॉक आकार, अर्थात् क्षेत्र निर्धारित करता है। |
| [BlockSizeY](../../aspose.diagram/pagelayout/blocksizey/) { get; } | जब आप Microsoft Visio का उपयोग करके ड्राइंग पेज पर शैप्स को व्यवस्थित करते हैं, तो शैप्स के बीच की क्षैतिज दूरी निर्धारित करता है। |
| [CtrlAsInput](../../aspose.diagram/pagelayout/ctrlasinput/) { get; } | कंट्रोल हैंडल्स द्वारा शैप्स का उपयोग करते समय कौन सा शैप पैरेंट है, यह निर्धारित करता है। यह तत्व ड्राइंग पेज पर सभी शैप्स के व्यवहार को सेट करता है। |
| [Del](../../aspose.diagram/pagelayout/del/) { get; set; } | एक फ़्लैग जो दर्शाता है कि तत्व स्थानीय रूप से हटाया गया है या नहीं। मान 1 दर्शाता है कि तत्व स्थानीय रूप से हटाया गया था। |
| [DynamicsOff](../../aspose.diagram/pagelayout/dynamicsoff/) { get; } | निर्दिष्ट करता है कि प्लेसेबल शैप्स और कनेक्टर्स ड्राइंग पेज पर अन्य शैप्स और कनेक्टर्स के आसपास गति और पुनः मार्ग बदलते हैं या नहीं। |
| [EnableGrid](../../aspose.diagram/pagelayout/enablegrid/) { get; } | जब उपयोगकर्ता Lay Out Shapes (Shape मेनू) चुनता है, तो Microsoft Visio आंतरिक पेज ग्रिड के आधार पर शैप्स को व्यवस्थित करता है या नहीं, यह निर्दिष्ट करता है। |
| [LineAdjustFrom](../../aspose.diagram/pagelayout/lineadjustfrom/) { get; } | यदि वे एक-दूसरे के ऊपर रूट होते हैं तो किन डायनेमिक कनेक्टर्स को अलग-अलग स्थान देना है, यह निर्दिष्ट करता है। |
| [LineAdjustTo](../../aspose.diagram/pagelayout/lineadjustto/) { get; } | यदि वे एक-दूसरे के ऊपर रूट होते हैं तो किन डायनेमिक कनेक्टर्स को एक-दूसरे के ऊपर संरेखित करना है, यह निर्दिष्ट करता है। |
| [LineJumpCode](../../aspose.diagram/pagelayout/linejumpcode/) { get; } | ड्राइंग पृष्ठ पर उन सभी कनेक्टर्स के लिए लाइन जंप शैली निर्दिष्ट करता है जिनकी स्थानीय लाइन जंप शैली नहीं है। |
| [LineJumpFactorX](../../aspose.diagram/pagelayout/linejumpfactorx/) { get; } | पेज पर डायनेमिक कनेक्टर्स के क्षैतिज खंडों में लाइन जंप्स के आकार को LineToLineX तत्व के मान के प्रतिशत के रूप में निर्दिष्ट करता है (जो ड्राइंग पेज पर सभी कनेक्टर्स के बीच क्षैतिज क्लियरेंस को निर्दिष्ट करता है)। इस तत्व का मान 0 से 10 के बीच होता है। |
| [LineJumpFactorY](../../aspose.diagram/pagelayout/linejumpfactory/) { get; } | पेज पर डायनेमिक कनेक्टर्स के लंबवत खंडों में लाइन जंप्स के आकार को LineToLineY तत्व के मान के प्रतिशत के रूप में निर्दिष्ट करता है (जो ड्राइंग पेज पर सभी कनेक्टर्स के बीच लंबवत क्लियरेंस को निर्दिष्ट करता है)। यह तत्व 0 से 10 के बीच का मान रख सकता है। |
| [LineJumpStyle](../../aspose.diagram/pagelayout/linejumpstyle/) { get; } | ड्रॉइंग पेज पर डायनामिक कनेक्टरों के क्षैतिज खंडों में लाइन जंप की दिशा निर्दिष्ट करता है, जिनके लिए आपने स्थानीय जंप दिशा लागू नहीं की है। |
| [LineRouteExt](../../aspose.diagram/pagelayout/linerouteext/) { get; } | एक पृष्ठ पर सभी कनेक्टर्स के लिए डिफ़ॉल्ट रूप निर्दिष्ट करता है। |
| [LineToLineX](../../aspose.diagram/pagelayout/linetolinex/) { get; } | ड्राइंग पेज पर डायनेमिक कनेक्टर्स के बीच न्यूनतम क्षैतिज क्लियरेंस निर्दिष्ट करता है। |
| [LineToLineY](../../aspose.diagram/pagelayout/linetoliney/) { get; } | ड्राइंग पेज पर डायनेमिक कनेक्टर्स के बीच न्यूनतम लंबवत क्लियरेंस निर्दिष्ट करता है। |
| [LineToNodeX](../../aspose.diagram/pagelayout/linetonodex/) { get; } | ड्राइंग पेज पर डायनेमिक कनेक्टर्स और शैप्स के बीच न्यूनतम लंबवत क्लियरेंस निर्दिष्ट करता है। |
| [LineToNodeY](../../aspose.diagram/pagelayout/linetonodey/) { get; } | Microsoft Visio का उपयोग करके ड्राइंग पेज पर शैप्स को व्यवस्थित करते समय प्रत्येक शैप को फिट होना चाहिए, उस क्षैतिज ब्लॉक आकार और क्षेत्र को निर्धारित करता है। |
| [PageLineJumpDirX](../../aspose.diagram/pagelayout/pagelinejumpdirx/) { get; } | ड्राइंग पेज पर वर्टिकल डायनामिक कनेक्टर्स पर लाइन जंप की दिशा निर्दिष्ट करता है, जिसके लिए आपने स्थानीय जंप दिशा लागू नहीं की है। |
| [PageLineJumpDirY](../../aspose.diagram/pagelayout/pagelinejumpdiry/) { get; } | ड्राइंग पेज पर डायनेमिक कनेक्टर्स और शैप्स के बीच न्यूनतम क्षैतिज क्लियरेंस निर्दिष्ट करता है। |
| [PageShapeSplit](../../aspose.diagram/pagelayout/pageshapesplit/) { get; } | पेज पर शैप्स को स्वचालित रूप से विभाजित किया जा सकता है या नहीं, यह दर्शाता है। |
| [PlaceDepth](../../aspose.diagram/pagelayout/placedepth/) { get; } | ड्राइंग पेज पर उपयोगकर्ता जब एक प्लेसएबल शैप को दूसरे प्लेसएबल शैप के पास खींचता है, तो प्लेसएबल शैप्स दूर हटते हैं या नहीं, यह निर्दिष्ट करता है। |
| [PlaceFlip](../../aspose.diagram/pagelayout/placeflip/) { get; } | Microsoft Visio में Lay Out Shapes कमांड का उपयोग करके शैप्स को लेआउट करने पर पेज पर प्लेसेबल शैप्स कैसे फ्लिप और/या रोटेट होते हैं, यह निर्दिष्ट करता है। निम्नलिखित हेक्साडेसिमल मान अनुमत हैं। |
| [PlaceStyle](../../aspose.diagram/pagelayout/placestyle/) { get; } | ड्राइंग पृष्ठ पर सभी गतिशील कनेक्टरों के लिए रूटिंग शैली और दिशा को निर्दिष्ट करता है जिनके पास स्थानीय रूटिंग शैली नहीं है। |
| [PlowCode](../../aspose.diagram/pagelayout/plowcode/) { get; } | डायनेमिक कनेक्टर्स को निर्धारित करता है जिनमें आप जंप जोड़ना चाहते हैं। |
| [ResizePage](../../aspose.diagram/pagelayout/resizepage/) { get; } | उपयोगकर्ता द्वारा Lay Out Shapes (Shapes मेनू) चुनने के बाद ड्राइंग को समेटने के लिए पेज को बड़ा करना है या नहीं, यह निर्दिष्ट करता है। |
| [RouteStyle](../../aspose.diagram/pagelayout/routestyle/) { get; } | स्वचालित रूप से लेआउट किए गए ड्राइंग के लिए, लेआउट बनाने से पहले ड्राइंग के विश्लेषण की विधि निर्दिष्ट करता है और लेआउट के प्रकार को निर्धारित करता है। |

### संबंधित देखें

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


