---
title: "क्लास ImageSaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.ImageSaveOptions क्लास। डायग्राम पृष्ठों को छवियों में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।"
type: docs
url: /hi/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

डायग्राम पृष्ठों को छवियों में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | इस क्लास का नया उदाहरण प्रारंभ करता है जिसका उपयोग रेंडर की गई छवियों को [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) या [`Jpeg`](../../aspose.diagram/savefileformat/) फ़ॉर्मेट में सहेजने के लिए किया जा सकता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | सेव किए जाने वाले शैप्स के क्षेत्र को प्राप्त करता है या सेट करता है। |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | संयोजन के दौरान उपयोग किए जाने वाले गुणवत्ता स्तर को निर्दिष्ट करता है। |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | यह पैरामीटर स्केल के समान है, लेकिन उत्पन्न छवि आकार को प्रभावित नहीं करता। |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf मेटा फ़ाइल को रेंडर करने की सेटिंग। |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | पेज को बढ़ाने की आवश्यकता है या नहीं, निर्दिष्ट करता है। |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | गाइड शैप्स को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | छिपे पेज को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | उत्पन्न छवियों की चमक को प्राप्त या सेट करता है। |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | उत्पन्न छवियों के रंग मोड को प्राप्त या सेट करता है। |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | उत्पन्न छवियों के कंट्रास्ट को प्राप्त या सेट करता है। |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | छवियों को स्केल या घुमाते समय उपयोग किए जाने वाले एल्गोरिद्म को निर्दिष्ट करता है। |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | टिप्पणियों को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | उत्पन्न JPEG छवियों की गुणवत्ता निर्धारित करने वाले मान को प्राप्त या सेट करता है। |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | मल्टीपेज TIFF फ़ाइल में सहेजते समय रेंडर करने के लिए पृष्ठों की संख्या को प्राप्त या सेट करता है। डिफ़ॉल्ट MaxValue है, जिसका अर्थ है कि डायग्राम के सभी पृष्ठ रेंडर किए जाएंगे। |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | रेंडर करने के लिए पहले पेज का 0-आधारित इंडेक्स प्राप्त करता है या सेट करता है। डिफ़ॉल्ट 0 है। |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | जेनरेटेड इमेजेज के लिए पेज साइज प्राप्त करता है या सेट करता है। यह [`PageSize`](../pagesize/) या null हो सकता है। |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | रेंडरिंग के दौरान पिक्सेल कैसे ऑफ़सेट होते हैं, इसे निर्दिष्ट करने वाला मान प्राप्त या सेट करता है। |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | उत्पन्न छवियों के रिज़ॉल्यूशन को डॉट्स प्रति इंच में प्राप्त या सेट करता है। |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | सहेजने का क्षेत्र PDF के समान है या नहीं, यह निर्दिष्ट करता है। |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | निर्दिष्ट करता है कि सभी पृष्ठ छवि में सहेजे जाएंगे या केवल अग्रभूमि। |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | यदि इस सहेजने विकल्प वस्तु का उपयोग किया जाता है तो रेंडर किए गए डायग्राम पृष्ठों को किस फ़ॉर्मेट में सहेजा जाएगा, यह निर्दिष्ट करता है। यह [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) या [`Jpeg`](../../aspose.diagram/savefileformat/) हो सकता है। |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | उत्पन्न छवियों के ज़ूम फ़ैक्टर को प्राप्त या सेट करता है। |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | रेंडर करने के लिए आकृतियों को प्राप्त करता है या सेट करता है। डिफ़ॉल्ट गणना 0 है। |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | निर्दिष्ट करता है कि रेखाओं और वक्रों तथा भरे हुए क्षेत्रों के किनारों पर स्मूदिंग (एंटीएलियासिंग) लागू की गई है या नहीं। |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | TIFF फ़ॉर्मेट में उत्पन्न छवियों को सहेजते समय लागू करने के लिए संपीड़न प्रकार को प्राप्त या सेट करता है। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


