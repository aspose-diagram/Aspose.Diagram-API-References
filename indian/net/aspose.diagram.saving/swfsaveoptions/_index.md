---
title: "क्लास SWFSaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.SWFSaveOptions क्लास। SWF में डायग्राम पृष्ठों को रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।"
type: docs
url: /hi/net/aspose.diagram.saving/swfsaveoptions/
---
## SWFSaveOptions class

डायग्राम पृष्ठों को SWF में रेंडर करते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देता है।

```csharp
public class SWFSaveOptions : SaveOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [SWFSaveOptions](swfsaveoptions/)() | इस क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है जिसका उपयोग दस्तावेज़ को [`XPS`](../../aspose.diagram/savefileformat/) फ़ॉर्मेट में सहेजने के लिए किया जा सकता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| [PageCount](../../aspose.diagram.saving/swfsaveoptions/pagecount/) { get; set; } | XPS में रेंडर करने के लिए पृष्ठों की संख्या प्राप्त करता है या सेट करता है। डिफ़ॉल्ट MaxValue है, जिसका अर्थ है कि डायग्राम के सभी पृष्ठ रेंडर किए जाएंगे। |
| [PageIndex](../../aspose.diagram.saving/swfsaveoptions/pageindex/) { get; set; } | रेंडर करने के लिए पहले पेज का 0-आधारित इंडेक्स प्राप्त करता है या सेट करता है। डिफ़ॉल्ट 0 है। |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/swfsaveoptions/saveforegroundpagesonly/) { get; set; } | निर्दिष्ट करता है कि सभी पृष्ठ छवि में सहेजे जाएंगे या केवल अग्रभूमि। |
| override [SaveFormat](../../aspose.diagram.saving/swfsaveoptions/saveformat/) { get; set; } | यदि इस सेव ऑप्शन ऑब्जेक्ट का उपयोग किया जाता है तो रेंडर किए गए डायग्राम पृष्ठों को किस फ़ॉर्मेट में सहेजा जाएगा, यह निर्दिष्ट करता है। केवल [`XPS`](../../aspose.diagram/savefileformat/) हो सकता है। |
| [ViewerIncluded](../../aspose.diagram.saving/swfsaveoptions/viewerincluded/) { get; set; } | निर्दिष्ट करता है कि उत्पन्न SWF दस्तावेज़ में एकीकृत दस्तावेज़ व्यूअर शामिल होना चाहिए या नहीं। डिफ़ॉल्ट मान `true` है। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


