---
title: "Shape.ToImage"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Shape मेथड। आकार की छवि बनाता है और उसे फ़ाइल में सहेजता है। फ़ाइल नाम का एक्सटेंशन छवि के फ़ॉर्मेट को निर्धारित करता है"
type: docs
url: /hi/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

आकार की छवि बनाता है और इसे फ़ाइल में सहेजता है। फ़ाइल नाम का एक्सटेंशन छवि के फ़ॉर्मेट को निर्धारित करता है।

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| imageFile | स्ट्रिंग | पूर्ण पथ के साथ इमेज फ़ाइल नाम। |
| विकल्प | ImageSaveOptions | अतिरिक्त इमेज निर्माण विकल्प |

## टिप्पणियाँ

इमेज का फ़ॉर्मेट फ़ाइल नाम के एक्सटेंशन का उपयोग करके निर्दिष्ट किया जाता है। उदाहरण के लिए, यदि आप "myfile.png" निर्दिष्ट करते हैं, तो इमेज PNG फ़ॉर्मेट में सहेजी जाएगी। निम्नलिखित फ़ाइल एक्सटेंशन मान्य हैं: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

### संबंधित देखें

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

आकार की छवि बनाता है और इसे निर्दिष्ट फ़ॉर्मेट में एक स्ट्रीम में सहेजता है।

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| स्ट्रीम | स्ट्रीम | आउटपुट स्ट्रीम। |
| विकल्प | ImageSaveOptions | अतिरिक्त इमेज निर्माण विकल्प |

### संबंधित देखें

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


