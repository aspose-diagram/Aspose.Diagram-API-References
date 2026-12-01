---
title: "क्लास SVGSaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.SVGSaveOptions क्लास। डायग्राम पृष्ठों को SVG में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।"
type: docs
url: /hi/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

डायग्राम पृष्ठों को SVG में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | इस क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है जिसका उपयोग दस्तावेज़ को [`XPS`](../../aspose.diagram/savefileformat/) फ़ॉर्मेट में सहेजने के लिए किया जा सकता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | सेव किए जाने वाले शैप्स के क्षेत्र को प्राप्त करता है या सेट करता है। |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | उपयोगकर्ता द्वारा परिभाषित कस्टम पथ (URL) उत्पन्न svg फ़ाइल में छवि के लिए सहेजा जाता है। यदि उपयोगकर्ता द्वारा परिभाषित नहीं किया गया, तो वर्तमान डायरेक्टरी उपयोग की जाएगी। |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf मेटा फ़ाइल को रेंडर करने की सेटिंग। |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | पेज को बढ़ाने की आवश्यकता है या नहीं, निर्दिष्ट करता है। |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | निर्धारित करता है कि आयत तत्वों को rect टैग के रूप में निर्यात करना आवश्यक है या नहीं। |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | गाइड शैप्स को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | छिपे पेज को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | टिप्पणियों को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | निर्धारित करता है कि मैट्रिक्स में स्केल निर्यात करना आवश्यक है या नहीं। |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | निर्धारित करता है कि कस्टम लाइन पैटर्न सहेजा जाए या नहीं। |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | निर्धारित करता है कि छवि को अलग से सहेजा जाए या नहीं। |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | पृष्ठ को रेंडर करने के लिए 0-आधारित इंडेक्स प्राप्त करता है या सेट करता है। डिफ़ॉल्ट 0 है। |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | जेनरेटेड इमेजेज के लिए पेज साइज प्राप्त करता है या सेट करता है। यह [`PageSize`](../pagesize/) या null हो सकता है। |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | उत्पन्न छवियों की गुणवत्ता निर्धारित करने वाला मान प्राप्त करता है या सेट करता है, जो केवल पृष्ठों को `Jpeg` फ़ॉर्मेट में सहेजते समय लागू होता है। डिफ़ॉल्ट मान 100 है। |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | यदि इस सेव ऑप्शन ऑब्जेक्ट का उपयोग किया जाता है तो दस्तावेज़ किस फ़ॉर्मेट में सहेजा जाएगा, यह निर्दिष्ट करता है। |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | रेंडर करने के लिए आकृतियों को प्राप्त करता है या सेट करता है। डिफ़ॉल्ट गणना 0 है। |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | यदि यह प्रॉपर्टी true है, तो उत्पन्न svg व्यूपोर्ट में फिट हो जाएगा। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


