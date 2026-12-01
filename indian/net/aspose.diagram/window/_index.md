---
title: "Class Window"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Window class. Microsoft Visio इंस्टेंस में एक खुली विंडो का प्रतिनिधित्व करता है। यह तत्व Visio द्वारा DatadiagramML फ़ाइल को प्रारंभिक रूप से खोलते समय एप्लिकेशन कार्यक्षेत्र में उपयोगकर्ता इंटरफ़ेस विंडो को सटीक रूप से पुनः बनाने के लिए आवश्यक जानकारी रखता है।"
type: docs
url: /hi/net/aspose.diagram/window/
---
## Window class

Microsoft Visio इंस्टेंस में एक खुली विंडो को दर्शाता है। यह तत्व वह जानकारी शामिल करता है जो Visio द्वारा DatadiagramML फ़ाइल को प्रारंभिक रूप से खोलते समय एप्लिकेशन कार्यक्षेत्र में उपयोगकर्ता इंटरफ़ेस विंडो को सटीक रूप से पुनः निर्मित करने के लिए आवश्यक होती है।

```csharp
public class Window
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Window](window/)() | कंस्ट्रक्टर। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | कंटेनर का ID: पेज, शीट, या मास्टर। केवल तभी प्रासंगिक और आवश्यक है जब ContainerType निर्दिष्ट किया गया हो। |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | निम्नलिखित मानों में से एक हो सकता है: Document, Page, या Master। केवल तब प्रासंगिक जब WindowType को Drawing या Sheet के रूप में निर्दिष्ट किया गया हो। |
| [Document](../../aspose.diagram/window/document/) { get; set; } | इस विंडो में प्रदर्शित दस्तावेज़ का फ़ाइल पथ। यह विशेषता उन विंडो के लिए प्रासंगिक है जिनका WindowType Stencil के रूप में निर्दिष्ट है। |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | निर्दिष्ट करता है कि क्या दस्तावेज़ या विंडो के लिए डायनामिक ग्रिड सुविधा सक्षम है। |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | दस्तावेज़ में गोंद सक्षम होने पर उन वस्तुओं को निर्दिष्ट करता है जिनसे आकार गोंद होते हैं। |
| [ID](../../aspose.diagram/window/id/) { get; set; } | इस तत्व के पैरेंट तत्व के भीतर तत्व की अद्वितीय आईडी। |
| [Master](../../aspose.diagram/window/master/) { get; set; } | यदि यह विंडो एक मास्टर प्रदर्शित कर रही है तो मास्टर ID। |
| [Page](../../aspose.diagram/window/page/) { get; set; } | यदि यह विंडो एक पेज प्रदर्शित कर रही है तो पेज ID। केवल तब प्रासंगिक जब WindowType Drawing के रूप में और ContainerType Page के रूप में निर्दिष्ट हो। |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | उस विंडो का ID जिसमें यह स्टेंसिल विंडो सम्मिलित है। केवल तब प्रासंगिक जब WindowType Stencil के रूप में निर्दिष्ट हो। |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | यदि यह स्टेंसिल दस्तावेज़ स्टेंसिल नहीं है तो केवल-पढ़ने योग्य फ़्लैग। |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | कंटेनर में शीट का ID। केवल तब प्रासंगिक जब कंटेनर को शीट के रूप में निर्दिष्ट किया गया हो। |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | निर्दिष्ट करता है कि क्या कनेक्शन पॉइंट्स एक विंडो में दिखाए जाते हैं। |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | निर्दिष्ट करता है कि क्या ग्रिड ड्रॉइंग विंडो में दिखाया जाता है। |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | निर्दिष्ट करता है कि क्या गाइड्स ड्रॉइंग विंडो में दिखाए जाते हैं। |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | निर्दिष्ट करता है कि क्या पेज ब्रेक्स एक विंडो में दिखाए जाते हैं। |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | निर्दिष्ट करता है कि क्या रूलर्स ड्रॉइंग विंडो में दिखाए जाते हैं। |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | SnapAngle तत्वों का एक संग्रह शामिल करता है। |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | निर्दिष्ट करता है कि सक्रिय विंडो के लिए कोई विशिष्ट स्नैप एक्सटेंशन सेटिंग सक्षम है या अक्षम। मान निम्न तालिका में मानों का योग हो सकता है। |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | निर्दिष्ट करता है कि जब स्नैप सक्रिय हो तो आकार किन वस्तुओं से स्नैप होते हैं। मान नीचे दी गई तालिका के मानों का योग हो सकता है। |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | निर्दिष्ट करता है कि विंडो किस मर्ज्ड स्टेंसिल विंडोज़ समूह का सदस्य है। यह विशेषता केवल उन Window तत्वों के लिए प्रासंगिक है जिनका WindowType विशेषता Stencil है, और केवल तब जब स्टेंसिल विंडो स्टेंसिल विंडोज़ के मर्ज्ड समूह का हिस्सा हो। सभी स्टेंसिल विंडोज़ जो एक ही मर्ज्ड समूह का हिस्सा हैं, उनका StencilGroup तत्व मान समान होता है। |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | एक पूर्णांक शामिल करता है जो विंडो में समूह के भीतर स्टेंसिल की सापेक्ष स्थिति निर्दिष्ट करता है। |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | ड्रॉइंग विंडो के पेज टैब कंट्रोल की चौड़ाई निर्दिष्ट करता है (ड्रॉइंग विंडो की कुल चौड़ाई के अनुपात में)। |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | वैकल्पिक डबल। |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | वैकल्पिक डबल। |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | वैकल्पिक डबल। |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | विंडो आयत की ऊँचाई। |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | विंडो आयत का बायाँ निर्देशांक। |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | यह विशेषता नीचे दिए गए मानों का योग हो सकती है। |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | विंडो आयत का शीर्ष निर्देशांक। |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | एक एन्यूमरेटेड मान जो निम्नलिखित में से हो सकता है: Drawing, Sheet, Stencil, या Icon। WindowType='Stencil' वाला एक Window तत्व अपने पैरेंट ड्रॉइंग विंडो (WindowType='Drawing') के बाद और किसी भी अन्य ड्रॉइंग विंडो तत्वों से पहले प्रकट होना चाहिए। |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | विंडो आयत की चौड़ाई। |

### संबंधित देखें

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


