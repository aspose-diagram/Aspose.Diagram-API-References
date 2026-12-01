---
title: "क्लास HTMLSaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.HTMLSaveOptions क्लास। डायग्राम पेजों को HTML में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है"
type: docs
url: /hi/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

डायग्राम पृष्ठों को HTML में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | इस क्लास का नया इंस्टेंस इनिशियलाइज़ करता है जिसका उपयोग दस्तावेज़ को [`HTML`](../../aspose.diagram/savefileformat/) फ़ॉर्मेट में सहेजने के लिए किया जा सकता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | सेव किए जाने वाले शैप्स के क्षेत्र को प्राप्त करता है या सेट करता है। |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf मेटा फ़ाइल को रेंडर करने की सेटिंग। |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | पेज को बढ़ाने की आवश्यकता है या नहीं, निर्दिष्ट करता है। |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | गाइड शैप्स को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | छिपे पेज को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | टिप्पणियों को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | HTML में रेंडर करने के पेजों की संख्या को प्राप्त करता है या सेट करता है। डिफ़ॉल्ट MaxValue है, जिसका मतलब है कि डायग्राम के सभी पेज रेंडर किए जाएंगे। |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | रेंडर करने के लिए पहले पेज का 0-आधारित इंडेक्स प्राप्त करता है या सेट करता है। डिफ़ॉल्ट 0 है। |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | जेनरेटेड इमेजेज के लिए पेज साइज प्राप्त करता है या सेट करता है। यह [`PageSize`](../pagesize/) या null हो सकता है। |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | जेनरेटेड HTML की रिज़ॉल्यूशन को प्राप्त करता है या सेट करता है, डॉट्स प्रति इंच में। |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | HTML को सिंगल फ़ाइल के रूप में सहेजने का संकेत देता है। डिफ़ॉल्ट मान false है। |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | निर्दिष्ट करता है कि सभी पृष्ठ छवि में सहेजे जाएंगे या केवल अग्रभूमि। |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | निर्दिष्ट करता है कि यदि इस सहेजने विकल्प वस्तु का उपयोग किया जाता है तो रेंडर किए गए आरेख पृष्ठ किस स्वरूप में सहेजे जाएंगे। केवल [`HTML`](../../aspose.diagram/savefileformat/) हो सकता है। |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | परिभाषित करता है कि शीर्षक को निर्यात करने की आवश्यकता है या नहीं। |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | निर्दिष्ट करता है कि टूलबार सहेजा जाए या नहीं। डिफ़ॉल्ट मान true है। |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | रेंडर करने के लिए आकृतियों को प्राप्त करता है या सेट करता है। डिफ़ॉल्ट गणना 0 है। |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | ऑब्जेक्ट निर्यात के लिए IStreamProvider को प्राप्त करता है या सेट करता है। |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | HTML में रेंडर करने के लिए आरेख का शीर्षक प्राप्त करता है या सेट करता है। यदि Title null है तो Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) को शीर्षक के रूप में उपयोग किया जाएगा। यदि Diagram.DocumentProperties.Title null या खाली है तो Diagram की फ़ाइलनाम को शीर्षक के रूप में उपयोग किया जाएगा। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


