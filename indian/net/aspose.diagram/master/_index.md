---
title: "क्लास Master"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Master क्लास। उन तत्वों को शामिल करता है जो दस्तावेज़ के लिए एक मास्टर को परिभाषित करते हैं। एक मास्टर स्टेंसिल पर एक आकार है जिसे आप ड्रॉइंग बनाने के लिए बार‑बार उपयोग करते हैं। जब आप स्टेंसिल से किसी आकार को ड्रॉइंग पेज पर खींचते हैं तो वह आकार उस मास्टर का एक इंस्टेंस बन जाता है और मास्टर की एक स्थानीय प्रति दस्तावेज़ में शामिल हो जाती है।"
type: docs
url: /hi/net/aspose.diagram/master/
---
## Master class

दस्तावेज़ के लिए मास्टर को परिभाषित करने वाले तत्व शामिल करता है। मास्टर एक स्टेंसिल पर वह आकार है जिसे आप बार‑बार ड्रॉइंग बनाने के लिए उपयोग करते हैं। जब आप स्टेंसिल से किसी आकार को ड्रॉइंग पेज पर ड्रैग करते हैं, तो वह आकार उस मास्टर का एक उदाहरण बन जाता है, और मास्टर की एक स्थानीय प्रति दस्तावेज़ में शामिल हो जाती है।

```csharp
public class Master : IDisposable
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Master](master/)() | कंस्ट्रक्टर। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [AlignName](../../aspose.diagram/master/alignname/) { get; set; } | निर्दिष्ट करता है कि स्टेंसिल विंडो में मास्टर का टेक्स्ट बाएँ, दाएँ या केंद्र में संरेखित है या नहीं। |
| [BaseID](../../aspose.diagram/master/baseid/) { get; set; } | एक GUID (वैश्विक रूप से अद्वितीय पहचानकर्ता) जो विभिन्न दस्तावेज़ों में मास्टर की पहचान करता है। |
| [Connects](../../aspose.diagram/master/connects/) { get; } | ड्रॉइंग में दो आकारों के बीच प्रत्येक कनेक्शन के लिए एक Connect तत्व शामिल करता है। |
| [Hidden](../../aspose.diagram/master/hidden/) { get; set; } | निर्दिष्ट करता है कि उपयोगकर्ता इंटरफ़ेस में मास्टर छिपा हुआ है या नहीं। |
| [Icon](../../aspose.diagram/master/icon/) { get; set; } | दस्तावेज़ में Master या MasterShortcut तत्व के लिए MIME (Multipurpose Internet Mail Extensions) एन्कोडेड बाइनरी आइकन (.ico फ़ॉर्मेट में) निर्दिष्ट करता है। |
| [IconSize](../../aspose.diagram/master/iconsize/) { get; set; } | तत्व के आइकन का आकार। |
| [IconUpdate](../../aspose.diagram/master/iconupdate/) { get; set; } | निर्दिष्ट करता है कि आइकन स्वयं मास्टर से स्वचालित रूप से उत्पन्न होता है या नहीं। |
| [ID](../../aspose.diagram/master/id/) { get; set; } | इस तत्व के पैरेंट तत्व के भीतर तत्व की अद्वितीय आईडी। |
| [MatchByName](../../aspose.diagram/master/matchbyname/) { get; set; } | MatchByName विशेषता निर्धारित करती है कि Microsoft Visio कैसे तय करता है कि जब ड्रॉइंग पेज पर मास्टर का एक इंस्टेंस ड्रॉप किया जाता है तो क्या दस्तावेज़ में वह मास्टर पहले से मौजूद है। यह अनुमति देता है कि दस्तावेज़ मास्टर में किए गए परिवर्तन नए मास्टर इंस्टेंस पर लागू हों, भले ही इंस्टेंस एक स्वतंत्र स्टेंसिल फ़ाइल से खींचे गए हों। |
| [Name](../../aspose.diagram/master/name/) { get; set; } | तत्व का नाम। |
| [NameU](../../aspose.diagram/master/nameu/) { get; set; } | तत्व का सार्वभौमिक नाम। |
| [PageSheet](../../aspose.diagram/master/pagesheet/) { get; } | पेज या मास्टर एलिमेंट के लिए पेज शीट को परिभाषित करने वाले तत्व शामिल करता है। |
| [PatternFlags](../../aspose.diagram/master/patternflags/) { get; set; } | PatternFlags विशेषता निर्धारित करती है कि क्या मास्टर एक कस्टम पैटर्न के रूप में व्यवहार करता है। |
| [Prompt](../../aspose.diagram/master/prompt/) { get; set; } | तत्व के लिए स्टेटस बार और टूलटिप प्रॉम्प्ट। |
| [Shapes](../../aspose.diagram/master/shapes/) { get; } | Shape ऑब्जेक्ट्स का संग्रह। |
| [UniqueID](../../aspose.diagram/master/uniqueid/) { get; set; } | एक GUID जो दस्तावेज़ के भीतर मास्टर की पहचान करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Clone](../../aspose.diagram/master/clone/)() | इस उदाहरण की गहरी प्रतिलिपि बनाता है। |
| [Dispose](../../aspose.diagram/master/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |

### संबंधित देखें

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


