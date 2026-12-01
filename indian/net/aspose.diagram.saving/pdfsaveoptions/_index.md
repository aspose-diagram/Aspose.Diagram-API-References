---
title: "क्लास PdfSaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.PdfSaveOptions क्लास। डायग्राम पृष्ठों को PDF में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है"
type: docs
url: /hi/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

डायग्राम पृष्ठों को PDF में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | इस क्लास का नया इंस्टेंस इनिशियलाइज़ करता है जिसका उपयोग दस्तावेज़ को [`Pdf`](../../aspose.diagram/savefileformat/) फ़ॉर्मेट में सहेजने के लिए किया जा सकता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | सेव किए जाने वाले शैप्स के क्षेत्र को प्राप्त करता है या सेट करता है। |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | [`PdfBookmarkEntry`](../pdfbookmarkentry/) ऑब्जेक्ट को प्राप्त करता है और सेट करता है। |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | जनरेटेड PDF दस्तावेज़ के लिए वांछित अनुरूपता स्तर। डिफ़ॉल्ट Pdf15 है। |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | डिजिटल सिग्नेचर विवरण को प्राप्त करता है या सेट करता है। यदि सेट नहीं किया गया, तो कोई साइनिंग नहीं की जाएगी। |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf मेटा फ़ाइल को रेंडर करने की सेटिंग। |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | एन्क्रिप्शन विवरण को प्राप्त करता है या सेट करता है। यदि सेट नहीं किया गया, तो कोई एन्क्रिप्शन नहीं किया जाएगा। |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | पेज को बढ़ाने की आवश्यकता है या नहीं, निर्दिष्ट करता है। |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | गाइड शैप्स को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | छिपे पेज को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | जनरेटेड इमेज़ की क्षैतिज रेज़ोल्यूशन को प्राप्त करता है या सेट करता है, डॉट्स प्रति इंच में। EMF फ़ॉर्मेट इमेज़ को छोड़कर इमेज़ जनरेट करने की विधि पर लागू होता है। |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | टिप्पणियों को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | इमेज़ के लिए JPEG संपीड़न की गुणवत्ता निर्दिष्ट करता है (यदि JPEG संपीड़न उपयोग किया जाता है)। डिफ़ॉल्ट 95 है। |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | PDF में रेंडर करने के लिए पृष्ठों की संख्या को प्राप्त करता है या सेट करता है। डिफ़ॉल्ट MaxValue है, जिसका अर्थ है कि डायग्राम के सभी पृष्ठ रेंडर किए जाएंगे। |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | रेंडर करने के लिए पहले पेज का 0-आधारित इंडेक्स प्राप्त करता है या सेट करता है। डिफ़ॉल्ट 0 है। |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | पृष्ठ सहेजने प्रक्रिया की प्रगति को नियंत्रित/संकेत करता है। |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | जेनरेटेड इमेजेज के लिए पेज साइज प्राप्त करता है या सेट करता है। यह [`PageSize`](../pagesize/) या null हो सकता है। |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | निर्दिष्ट करता है कि सभी पृष्ठ छवि में सहेजे जाएंगे या केवल अग्रभूमि। |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | यदि इस सहेजने विकल्प वस्तु का उपयोग किया जाता है तो रेंडर किए गए डायग्राम पृष्ठों को किस फ़ॉर्मेट में सहेजा जाएगा, यह निर्दिष्ट करता है। केवल [`PDF`](../../aspose.diagram/savefileformat/) हो सकता है। |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | रेंडर करने के लिए आकृतियों को प्राप्त करता है या सेट करता है। डिफ़ॉल्ट गणना 0 है। |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | पृष्ठ की सेटिंग के अनुसार डायग्राम को कई पृष्ठों में विभाजित करने को परिभाषित करता है। |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | छवियों को छोड़कर सभी कंटेंट स्ट्रीम्स के लिए उपयोग किए जाने वाले संपीड़न प्रकार को निर्दिष्ट करता है। डिफ़ॉल्ट Flate है। |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | उत्पन्न छवियों के लिए लंबवत रिज़ॉल्यूशन को डॉट्स प्रति इंच में प्राप्त या सेट करता है। Emf फ़ॉर्मेट छवि को छोड़कर छवि उत्पन्न करने की विधि पर लागू होता है। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


