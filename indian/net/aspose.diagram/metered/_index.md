---
title: "क्लास Metered"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.Metered क्लास। मीटर कुंजी सेट करने के लिए मेथड प्रदान करती है"
type: docs
url: /hi/net/aspose.diagram/metered/
---
## Metered class

मीटरयुक्त कुंजी सेट करने के लिए विधियाँ प्रदान करता है।

```csharp
public class Metered
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Metered](metered/)() | इस क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | उत्पाद का नाम प्राप्त करता है |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | मीटर सार्वजनिक और निजी कुंजी सेट करता है। यदि आप मीटर लाइसेंस खरीदते हैं, तो एप्लिकेशन शुरू करने पर इस API को कॉल किया जाना चाहिए, सामान्यतः यह पर्याप्त है। हालांकि, यदि हमेशा कंजम्प्शन डेटा अपलोड करने में विफल रहता है और 24 घंटे से अधिक हो जाता है, तो लाइसेंस को इवैल्यूएशन स्टेटस में सेट कर दिया जाएगा, ऐसे मामले से बचने के लिए आपको नियमित रूप से लाइसेंस स्टेटस जांचना चाहिए, यदि यह इवैल्यूएशन स्टेटस है, तो इस API को फिर से कॉल करें। |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | कंजम्प्शन क्रेडिट प्राप्त करता है |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | कंजम्प्शन फ़ाइल आकार प्राप्त करता है |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | जाँचें कि मीटर लाइसेंस प्राप्त है या नहीं |

## उदाहरण

इस उदाहरण में, मीटर सार्वजनिक और निजी कुंजी सेट करने का प्रयास किया जाएगा

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

कम्पोनेंट जार फ़ाइल:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### संबंधित देखें

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


