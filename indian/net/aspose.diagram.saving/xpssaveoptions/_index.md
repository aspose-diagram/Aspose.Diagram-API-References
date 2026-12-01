---
title: "क्लास XPSSaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.XPSSaveOptions क्लास। XPS में डायग्राम पृष्ठों को रेंडर करने के समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है"
type: docs
url: /hi/net/aspose.diagram.saving/xpssaveoptions/
---
## XPSSaveOptions class

डायग्राम पृष्ठों को XPS में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।

```csharp
public class XPSSaveOptions : SaveOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [XPSSaveOptions](xpssaveoptions/)() | इस क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है जिसका उपयोग दस्तावेज़ को [`XPS`](../../aspose.diagram/savefileformat/) फ़ॉर्मेट में सहेजने के लिए किया जा सकता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| [ExportHiddenPage](../../aspose.diagram.saving/xpssaveoptions/exporthiddenpage/) { get; set; } | छिपे पेज को एक्सपोर्ट करने की आवश्यकता है या नहीं, परिभाषित करता है। |
| [PageCount](../../aspose.diagram.saving/xpssaveoptions/pagecount/) { get; set; } | XPS में रेंडर करने के लिए पृष्ठों की संख्या प्राप्त करता है या सेट करता है। डिफ़ॉल्ट MaxValue है, जिसका अर्थ है कि डायग्राम के सभी पृष्ठ रेंडर किए जाएंगे। |
| [PageIndex](../../aspose.diagram.saving/xpssaveoptions/pageindex/) { get; set; } | रेंडर करने के लिए पहले पेज का 0-आधारित इंडेक्स प्राप्त करता है या सेट करता है। डिफ़ॉल्ट 0 है। |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xpssaveoptions/saveforegroundpagesonly/) { get; set; } | निर्दिष्ट करता है कि सभी पृष्ठ छवि में सहेजे जाएंगे या केवल अग्रभूमि। |
| override [SaveFormat](../../aspose.diagram.saving/xpssaveoptions/saveformat/) { get; set; } | यदि इस सेव ऑप्शन ऑब्जेक्ट का उपयोग किया जाता है तो रेंडर किए गए डायग्राम पृष्ठों को किस फ़ॉर्मेट में सहेजा जाएगा, यह निर्दिष्ट करता है। केवल [`XPS`](../../aspose.diagram/savefileformat/) हो सकता है। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


