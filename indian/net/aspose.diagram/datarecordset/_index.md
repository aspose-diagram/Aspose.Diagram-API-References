---
title: "क्लास DataRecordSet"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.DataRecordSet क्लास। Microsoft Visio में डेटाबेस से क्वेरी किए गए डेटा को संग्रहीत, रीफ़्रेश और उजागर करता है।"
type: docs
url: /hi/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Microsoft Visio में डेटाबेस से क्वेरी किए गए डेटा को संग्रहीत, स्वरूपित, रिफ्रेश और उजागर करता है।

```csharp
public class DataRecordSet
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [DataRecordSet](datarecordset/)() | कंस्ट्रक्टर। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | ADO रिकॉर्डसेट के लिए ADO क्लासिक XML स्कीमा के अनुरूप XML शामिल है और जो डेटा रिकॉर्डसेट में डेटा का वर्णन करता है। |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | पैरेंट DataRecordset तत्व में कॉलम की तुलना उपयोगकर्ता इंटरफ़ेस में किए गए अंतिम सफल स्वचालित लिंकिंग कार्रवाई के शैप डेटा आइटम से करने वाला नियम परिभाषित करता है। |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Visio द्वारा उत्पन्न एक चेकसम मान, जो डेटा-रिकॉर्डसेट गुणों पर आधारित है। इस गुण को 0 पर सेट करें; Visio रनटाइम पर इस मान की पुनर्गणना करता है। |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | डेटा स्रोत से डेटा क्वेरी करने के लिए उपयोग की जाने वाली कमांड स्ट्रिंग। |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | संबंधित DataConnection ऑब्जेक्ट के लिए कनेक्शन ID। XML डेटा स्रोतों के लिए यह मौजूद नहीं है। |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | डेटा रिकॉर्डसेट में सभी DataColumn तत्व शामिल हैं। |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | डेटा रिकॉर्डसेट ID, दस्तावेज़ के भीतर अद्वितीय। |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | डेटा रिकॉर्डसेट का डिस्प्ले (या "फ़्रेंडली") नाम। |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | अगला उपलब्ध Visio पंक्ति ID। |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | डेटा रिकॉर्डसेट पर लागू करने के विकल्प। संभावित मान नीचे दी गई तालिका में दिखाए गए एक या अधिक मानों के किसी भी संयोजन हो सकते हैं। |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | डेटा रिकॉर्डसेट में एक या अधिक प्राइमरी-की कॉलम की पहचान करता है। |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | डेटा रिकॉर्डसेट को रीफ़्रेश करने के बाद संघर्ष में पड़े आकार से जुड़ी पंक्ति को दर्शाता है। RowID - डेटा रिकॉर्डसेट को रीफ़्रेश करने के बाद संघर्ष में पड़े आकार से जुड़ी पंक्ति को दर्शाता है। ShapeID - संघर्ष में शामिल आकार का Shape ID। PageID - संघर्ष में शामिल आकार का Page ID। |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Visio कितनी बार (मिनटों में) डेटा रिकॉर्डसेट को स्वचालित रूप से रीफ़्रेश करता है। यह मान 1 या उससे अधिक होना चाहिए। |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | डेटा-समन्वयन उपयोगकर्ता इंटरफ़ेस को अक्षम किया जाना चाहिए या नहीं। सत्य (1) उपयोगकर्ता इंटरफ़ेस (UI) को अक्षम करने के लिए। असत्य (0) UI को सक्षम करने के लिए। |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | डेटा रिकॉर्डसेट को रीफ़्रेश करने पर डेटा से जुड़े आकारों में आकार डेटा आइटम पर उपयोगकर्ता द्वारा किए गए परिवर्तन को अधिलेखित किया जाना चाहिए या नहीं। |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | जब आकारों को कॉपी या कट किया जाता है तो आकार-डेटा लिंक को कैसे संभाला जाता है, यह परिभाषित करता है। लक्ष्य आकार में मौजूदा लिंक को बदलने के लिए 1। लक्ष्य आकार में मौजूदा लिंक को बनाए रखने के लिए 0। यदि यह गुण अनुपस्थित है, तो Visio उपयोगकर्ता से पूछता है कि कॉपी या कट पर लिंक बदलें या नहीं। |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | डेटा-रिकॉर्डसेट पंक्ति को एक आकार से मैप करता है। RowID - पंक्ति का Row ID, डेटा रिकॉर्डसेट के भीतर अद्वितीय। ShapeID - RowID द्वारा पहचानी गई डेटा-रिकॉर्डसेट पंक्ति में डेटा से जुड़े आकार का Shape ID। PageID - RowID द्वारा पहचानी गई डेटा-रिकॉर्डसेट पंक्ति में डेटा से जुड़े आकार का Page ID। |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | डेटा रिकॉर्डसेट में पंक्तियों के क्रम को प्राइमरी की के रूप में उपयोग करना है या नहीं। सत्य (1) यदि पंक्ति IDs क्रम द्वारा निर्धारित होती हैं। असत्य (0) यदि पंक्ति IDs डेटा रिकॉर्डसेट के प्राइमरी की कॉलम(स) के मानों द्वारा निर्धारित होती हैं। |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | डेटा रिकॉर्डसेट को अंतिम बार रिफ्रेश किए जाने की तिथि और समय। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | कनेक्टेड (गैर-XML-आधारित) DataRecordset से जुड़ी क्वेरी स्ट्रिंग को निष्पादित करता है और क्वेरी द्वारा लौटाए गए डेटा स्रोत से नई डेटा के साथ लिंक्ड शैप्स को अपडेट करता है। |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | कनेक्टेड (गैर-XML-आधारित) DataRecordset से जुड़ी क्वेरी स्ट्रिंग को निष्पादित करता है और क्वेरी द्वारा लौटाए गए डेटा स्रोत से नई डेटा के साथ लिंक्ड शैप्स को अपडेट करता है। |

### संबंधित देखें

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


