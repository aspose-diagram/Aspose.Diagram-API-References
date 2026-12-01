---
title: "क्लास XAMLSaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.XAMLSaveOptions क्लास। डायग्राम पृष्ठों को XAML में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।"
type: docs
url: /hi/net/aspose.diagram.saving/xamlsaveoptions/
---
## XAMLSaveOptions class

डायग्राम पृष्ठों को XAML में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।

```csharp
public class XAMLSaveOptions : SaveOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [XAMLSaveOptions](xamlsaveoptions/)() | इस क्लास का नया उदाहरण प्रारंभ करता है जिसे दस्तावेज़ को [`XAML`](../../aspose.diagram/savefileformat/) फ़ॉर्मेट में सहेजने के लिए उपयोग किया जा सकता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| [PageCount](../../aspose.diagram.saving/xamlsaveoptions/pagecount/) { get; set; } | XAML में रेंडर करने के लिए पृष्ठों की संख्या प्राप्त करता है या सेट करता है। डिफ़ॉल्ट MaxValue है, जिसका अर्थ है कि डायग्राम के सभी पृष्ठ रेंडर किए जाएंगे। |
| [PageIndex](../../aspose.diagram.saving/xamlsaveoptions/pageindex/) { get; set; } | रेंडर करने के लिए पहले पेज का 0-आधारित इंडेक्स प्राप्त करता है या सेट करता है। डिफ़ॉल्ट 0 है। |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xamlsaveoptions/saveforegroundpagesonly/) { get; set; } | निर्दिष्ट करता है कि सभी पृष्ठ छवि में सहेजे जाएंगे या केवल अग्रभूमि। |
| override [SaveFormat](../../aspose.diagram.saving/xamlsaveoptions/saveformat/) { get; set; } | यदि इस सहेजने विकल्प वस्तु का उपयोग किया जाता है तो रेंडर किए गए डायग्राम पृष्ठों को किस फ़ॉर्मेट में सहेजा जाएगा, यह निर्दिष्ट करता है। केवल [`XAML`](../../aspose.diagram/savefileformat/) हो सकता है। |
| [StreamProvider](../../aspose.diagram.saving/xamlsaveoptions/streamprovider/) { get; set; } | ऑब्जेक्ट निर्यात के लिए IStreamProvider को प्राप्त करता है या सेट करता है। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


