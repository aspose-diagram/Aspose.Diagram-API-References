---
title: "Class License"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "Aspose.Diagram.License class. घटक को लाइसेंस करने के लिए विधियाँ प्रदान करता है।"
type: docs
url: /hi/net/aspose.diagram/license/
---
## License class

घटक को लाइसेंस करने के लिए मेथड प्रदान करता है।

```csharp
public class License
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [License](license/)() | इस क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [SetLicense](../../aspose.diagram/license/setlicense/#setlicense)(Stream) | घटक को लाइसेंस करता है। |
| [SetLicense](../../aspose.diagram/license/setlicense/#setlicense_1)(string) | घटक को लाइसेंस करता है। |

## उदाहरण

इस उदाहरण में, एक प्रयास किया जाएगा कि MyLicense.lic नामक लाइसेंस फ़ाइल को उस फ़ोल्डर में खोजा जाए जिसमें घटक है, उस फ़ोल्डर में जिसमें कॉलिंग असेंबली है, एंट्री असेंबली के फ़ोल्डर में और फिर कॉलिंग असेंबली के एम्बेडेड रिसोर्सेज़ में।

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

कम्पोनेंट जार फ़ाइल:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### संबंधित देखें

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


