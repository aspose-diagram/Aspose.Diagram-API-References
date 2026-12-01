---
title: "क्लास डायग्राम"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Diagram क्लास। Visio ऑब्जेक्ट्स पदानुक्रम का मूल तत्व"
type: docs
url: /hi/net/aspose.diagram/diagram/
---
## Diagram class

Visio वस्तुओं की पदानुक्रम का मूल तत्व।

```csharp
public class Diagram : IDisposable
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Diagram](diagram/#constructor)() | डिफ़ॉल्ट कंस्ट्रक्टर। |
| [Diagram](diagram/#constructor_1)(Stream) | पब्लिक क्लास कन्स्ट्रक्टर, स्ट्रीम से डायग्राम लोड करता है। |
| [Diagram](diagram/#constructor_4)(string) | पब्लिक क्लास कन्स्ट्रक्टर, फ़ाइल से डायग्राम लोड करता है। |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | पब्लिक क्लास कन्स्ट्रक्टर, पूर्वनिर्धारित फ़ॉर्मेट का उपयोग करके स्ट्रीम से डायग्राम लोड करता है। |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | पब्लिक क्लास कन्स्ट्रक्टर, पूर्वनिर्धारित लोड फ़ाइल विकल्पों का उपयोग करके स्ट्रीम से डायग्राम लोड करता है। |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | पब्लिक क्लास कन्स्ट्रक्टर, पूर्वनिर्धारित फ़ॉर्मेट का उपयोग करके फ़ाइल से डायग्राम लोड करता है। |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | पब्लिक क्लास कन्स्ट्रक्टर, पूर्वनिर्धारित लोड फ़ाइल विकल्पों का उपयोग करके फ़ाइल से डायग्राम लोड करता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | सक्रिय पेज को निर्दिष्ट करता है |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | दस्तावेज़ बनाने के लिए उपयोग किए गए Visio इंस्टेंस का बिल्ड नंबर। |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | दस्तावेज़ की रंग तालिका को सम्मिलित करता है। प्रत्येक दस्तावेज़ में एक ही रंग तालिका होती है, जिसमें 24 मानक रंग सूचीबद्ध होते हैं जो आकार, टेक्स्ट, और लेयर्स जैसे ऑब्जेक्ट्स पर लागू किए जा सकते हैं। |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | दस्तावेज़ के लिए DataConnection तत्वों को शामिल करता है। |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | एक Document ऑब्जेक्ट से जुड़े DataRecordset ऑब्जेक्ट्स का संग्रह। |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | Microsoft Office 2010 भाषा प्राथमिकताओं में उपयोगकर्ता द्वारा निर्दिष्ट उपयोगकर्ता इंटरफ़ेस भाषा का अद्वितीय ID। |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | दस्तावेज़ के शीर्षक, लेखक आदि जैसे दस्तावेज़ गुण तत्व शामिल हैं। |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | दस्तावेज़ सेटिंग्स निर्दिष्ट करने वाले तत्व शामिल हैं। |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | दस्तावेज़ की ShapeSheet संरचना निर्दिष्ट करता है। |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | दस्तावेज़ के लिए MIME (Multipurpose Internet Mail Extensions) एन्कोडेड MAPI ई-मेल रूटिंग स्लिप को शामिल करता है। |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | उस प्रत्येक इवेंट के लिए EventItem तत्व को शामिल करता है, जिससे ऑब्जेक्ट को प्रतिक्रिया देनी चाहिए। |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | फ़ॉन्ट्स फ़ोल्डर पथ को दर्शाता है |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | फ़ॉन्ट तत्वों का संग्रह शामिल करता है |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | दस्तावेज़ के हेडर और फुटर के एलिमेंट्स को शामिल करता है। |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | इंटरप्ट मॉनिटर को प्राप्त और सेट करता है। |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | दर्शाता है कि दस्तावेज़ Visio के बाहर संशोधित किया गया है या नहीं। यदि मौजूद है, तो Visio फ़ाइल की सामग्री को पूरी तरह से परीक्षण करेगा। Visio के बाहर आप द्वारा बनाई गई फ़ाइलों के लिए इसे छोड़ दें। |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | मास्टर ऑब्जेक्ट्स का संग्रह। |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | ड्राइंग में मीट्रिक इकाइयों का उपयोग करना है या नहीं। मीट्रिक इकाइयों के लिए इस विशेषता को True (1) सेट करें; अंग्रेज़ी इकाइयों के लिए इसे False (0) सेट करें। |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | पेज ऑब्जेक्ट्स का संग्रह। |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | रिबन यूज़र इंटरफ़ेस को कस्टमाइज़ करने के लिए दस्तावेज़ को पास किया गया Ribbon XML स्ट्रिंग। |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | XML मान। |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | दर्शाता है कि दस्तावेज़ Visio के बाहर संशोधित किया गया है या नहीं। यदि मौजूद है, तो Visio फ़ाइल की सामग्री को पूरी तरह से परीक्षण करेगा। Visio के बाहर आप द्वारा बनाई गई फ़ाइलों के लिए इसे छोड़ दें। |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | संग्रह StyleSheet ऑब्जेक्ट्स। |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | डॉक्यूमेंट को पास किया जाने वाला Ribbon XML स्ट्रिंग जो क्विक एक्सेस टूलबार या रिबन को कस्टमाइज़ करता है। |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | दस्तावेज़ के लिए डायग्राम वैलिडेशन संबंधी जानकारी संग्रहीत करता है। |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | VbaProject प्राप्त करता है[`VbaProject`](./vbaproject/). |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | MIME (Multipurpose Internet Mail Extensions) एन्कोडेड फ़ॉर्मेट में Microsoft Visual Basic for Applications प्रोजेक्ट डेटा को शामिल करता है। |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Visio इंस्टेंस का संस्करण संख्या। Microsoft Visio 2010 = 14। |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | डॉक्यूमेंट के लिए Window तत्वों को शामिल करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | स्रोत डायग्राम से मास्टर को डायग्राम में जोड़ता है मास्टर के Name या NameU द्वारा। |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | टेम्पलेट स्ट्रीम से मास्टर को डायग्राम में जोड़ता है मास्टर के ID द्वारा। |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | टेम्पलेट स्ट्रीम से मास्टर को डायग्राम में जोड़ता है मास्टर के Name या NameU द्वारा। |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | टेम्पलेट फ़ाइल से मास्टर को डायग्राम में जोड़ता है मास्टर के ID द्वारा। |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | टेम्पलेट फ़ाइल से मास्टर को डायग्राम में जोड़ता है मास्टर के Name या NameU द्वारा। |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | मास्टर द्वारा निर्मित आकार को विशिष्ट पृष्ठ पर जोड़ता है। |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | परिभाषित PinX और PinY के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | परिभाषित PinX, PinY, चौड़ाई और ऊँचाई के साथ पृष्ठ पर मास्टर द्वारा निर्मित आकार जोड़ता है। |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | एक अन्य Diagram ऑब्जेक्ट को मिलाता है। |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | स्रोत Diagram से Theme कॉपी करता है। |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | डिफ़ॉल्ट फ़ॉन्ट्स फ़ोल्डर पथ प्राप्त करें |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | अप्रयुक्त Styles प्राप्त करें |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | यह दर्शाता है कि इस डायग्राम में छिपी जानकारी है या नहीं। |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | डायग्राम के सभी पृष्ठों के लिए शैप्स को व्यवस्थित करता है और/या कनेक्टर्स को पुनः मार्गित करता है। |
| [Print](../../aspose.diagram/diagram/print/#print)() | पूरे डॉक्यूमेंट को डिफ़ॉल्ट प्रिंटर पर प्रिंट करता है। |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | पूरे डॉक्यूमेंट को डिफ़ॉल्ट प्रिंटर पर प्रिंट करता है। |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | निर्दिष्ट प्रिंटर पर पूरे डॉक्यूमेंट को प्रिंट करें, मानक (कोई यूज़र इंटरफ़ेस नहीं) प्रिंट कंट्रोलर का उपयोग करके। |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | निर्दिष्ट प्रिंटर सेटिंग्स के अनुसार डॉक्यूमेंट को प्रिंट करता है, मानक (कोई यूज़र इंटरफ़ेस नहीं) प्रिंट कंट्रोलर और डॉक्यूमेंट नाम का उपयोग करके। |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | निर्दिष्ट प्रिंटर पर पूरे डॉक्यूमेंट को प्रिंट करें, मानक (कोई यूज़र इंटरफ़ेस नहीं) प्रिंट कंट्रोलर का उपयोग करके। |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | डॉक्यूमेंट को प्रिंट करता है, मानक (कोई यूज़र इंटरफ़ेस नहीं) प्रिंट कंट्रोलर और डॉक्यूमेंट नाम का उपयोग करके। |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | निर्दिष्ट प्रिंटर सेटिंग्स के अनुसार डॉक्यूमेंट को प्रिंट करता है, मानक (कोई यूज़र इंटरफ़ेस नहीं) प्रिंट कंट्रोलर और डॉक्यूमेंट नाम का उपयोग करके। |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | डॉक्यूमेंट को प्रिंट करता है, मानक (कोई यूज़र इंटरफ़ेस नहीं) प्रिंट कंट्रोलर और डॉक्यूमेंट नाम का उपयोग करके। |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | Diagram में सभी DataRecordSet के लिए Refresh मेथड को कॉल करता है। |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | अप्रयुक्त जानकारी हटाएँ |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | इस डायग्राम से VBA/मैक्रो को हटाता है। |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | डायग्राम डेटा को स्ट्रीम में सहेजता है। |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | निर्दिष्ट सहेजने विकल्पों का उपयोग करके आरेख को स्ट्रीम में सहेजता है। |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | आरेख डेटा को फ़ाइल में सहेजता है। |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | निर्दिष्ट सहेजने विकल्पों का उपयोग करके दस्तावेज़ को फ़ाइल में सहेजता है। |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | vsd स्ट्रीम से आरेख को vdw स्ट्रीम फ़ॉर्मेट में निर्यात करता है। अभी लागू नहीं किया गया है। |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | vsd स्ट्रीम से आरेख को *.vdw फ़ाइल फ़ॉर्मेट में निर्यात करता है। अभी लागू नहीं किया गया है। |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | vsd फ़ाइल से आरेख को vdw स्ट्रीम फ़ॉर्मेट में निर्यात करता है। अभी लागू नहीं किया गया है। |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | vsd से आरेख को vdw फ़ॉर्मेट में निर्यात करता है। अभी लागू नहीं किया गया है। |

### संबंधित देखें

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


