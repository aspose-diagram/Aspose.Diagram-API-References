---
title: "क्लास DiagramSaveOptions"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Saving.DiagramSaveOptions क्लास। Visio VDXVSX फ़ॉर्मेट में डायग्राम सहेजते समय अतिरिक्त विकल्प निर्दिष्ट करने के लिए उपयोग किया जा सकता है।"
type: docs
url: /hi/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

Visio (VDX\VSX) फ़ॉर्मेट में डायग्राम सहेजते समय अतिरिक्त विकल्प निर्दिष्ट करने के लिए उपयोग किया जा सकता है।

```csharp
public class DiagramSaveOptions : SaveOptions
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | इस क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है जो VDX फ़ॉर्मेट में डायग्राम सहेजने के लिए उपयोग की जा सकती है। |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | इस क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है जो VDX या VSX फ़ॉर्मेट में डायग्राम सहेजने के लिए उपयोग की जा सकती है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | परिभाषित करता है कि ड्राइंग सामग्री को फिट करने के लिए पृष्ठ को बड़ा करना आवश्यक है या नहीं। |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | जब डायग्राम में अक्षर यूनिकोड होते हैं और सही फ़ॉन्ट वैल्यू सेट नहीं की गई होती या फ़ॉन्ट स्थानीय रूप से इंस्टॉल नहीं है, तो वे PDF, इमेज या XPS में ब्लॉक के रूप में दिख सकते हैं। इन अक्षरों को दिखाने के लिए DefaultFont को जैसे MingLiu या MS Gothic सेट करें। |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | यदि इस सेव ऑप्शन्स ऑब्जेक्ट का उपयोग किया जाता है तो रेंडर किए गए डायग्राम को किस फ़ॉर्मेट में सहेजा जाएगा, यह निर्दिष्ट करता है। यह [`VDX`](../../aspose.diagram/savefileformat/) या [`VSX`](../../aspose.diagram/savefileformat/) हो सकता है। |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | चेतावनी कॉलबैक को प्राप्त करता है या सेट करता है। |

## टिप्पणियाँ

वर्तमान में केवल SaveFormat प्रॉपर्टी प्रदान करता है, लेकिन भविष्य में अन्य विकल्प जोड़े जाएंगे।

### संबंधित देखें

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


