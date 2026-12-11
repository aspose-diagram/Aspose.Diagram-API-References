---
title: "क्लास SaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.SaveOptions क्लास। यह एक एब्स्ट्रैक्ट बेस क्लास है जो उन क्लासों के लिए है जो उपयोगकर्ता को किसी विशेष फ़ॉर्मेट में डायग्राम सहेजते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देती है।"
type: docs
url: /hi/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

यह एक सारभूत बेस क्लास है उन क्लासों के लिए जो उपयोगकर्ता को किसी विशिष्ट फ़ॉर्मेट में डायग्राम सहेजते समय अतिरिक्त विकल्प निर्दिष्ट करने की अनुमति देती हैं।

```csharp
public abstract class SaveOptions
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | यदि इस सेव ऑप्शन ऑब्जेक्ट का उपयोग किया जाता है तो दस्तावेज़ किस फ़ॉर्मेट में सहेजा जाएगा, यह निर्दिष्ट करता है। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | निर्दिष्ट सेव फ़ॉर्मेट के लिए उपयुक्त क्लास का एक सेव ऑप्शन ऑब्जेक्ट बनाता है। |

## टिप्पणियाँ

SaveOptions क्लास या किसी भी व्युत्पन्न क्लास का एक उदाहरण स्ट्रीम Save या string Save ओवरलोड्स को पास किया जाता है ताकि उपयोगकर्ता दस्तावेज़ सहेजते समय कस्टम विकल्प परिभाषित कर सके।

### संबंधित देखें

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


