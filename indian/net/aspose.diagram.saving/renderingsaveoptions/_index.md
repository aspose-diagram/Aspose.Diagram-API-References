---
title: "क्लास RenderingSaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.RenderingSaveOptions क्लास। यह एक एब्स्ट्रैक्ट बेस क्लास है उन क्लासों के लिए जो उपयोगकर्ता को एक डायग्राम को विशिष्ट फ़ॉर्मेट में सहेजते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देती हैं।"
type: docs
url: /hi/net/aspose.diagram.saving/renderingsaveoptions/
---
## RenderingSaveOptions class

यह एक सारभूत बेस क्लास है उन क्लासों के लिए जो उपयोगकर्ता को किसी विशिष्ट फ़ॉर्मेट में डायग्राम सहेजते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देती हैं।

```csharp
public abstract class RenderingSaveOptions : SaveOptions
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | सेव किए जाने वाले शैप्स के क्षेत्र को प्राप्त करता है या सेट करता है। |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf मेटा फ़ाइल को रेंडर करने की सेटिंग। |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | पेज को बढ़ाने की आवश्यकता है या नहीं, निर्दिष्ट करता है। |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | गाइड शैप्स को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | टिप्पणियों को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | जेनरेटेड इमेजेज के लिए पेज साइज प्राप्त करता है या सेट करता है। यह [`PageSize`](../pagesize/) या null हो सकता है। |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | यदि इस सेव ऑप्शन ऑब्जेक्ट का उपयोग किया जाता है तो दस्तावेज़ किस फ़ॉर्मेट में सहेजा जाएगा, यह निर्दिष्ट करता है। |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | रेंडर करने के लिए आकृतियों को प्राप्त करता है या सेट करता है। डिफ़ॉल्ट गणना 0 है। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


