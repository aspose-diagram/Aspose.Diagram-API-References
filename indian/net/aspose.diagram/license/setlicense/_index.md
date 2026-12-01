---
title: "License.SetLicense"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "License मेथड। घटक को लाइसेंस देता है"
type: docs
url: /hi/net/aspose.diagram/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

घटक को लाइसेंस करता है।

```csharp
public void SetLicense(string licenseName)
```

## टिप्पणियाँ

लाइसेंस को निम्नलिखित स्थानों में खोजने का प्रयास करता है:

1. स्पष्ट पथ।

2. घटक असेंबली का फ़ोल्डर।

3. क्लाइंट की कॉलिंग असेंबली का फ़ोल्डर।

4. एंट्री असेंबली का फ़ोल्डर।

5. क्लाइंट की कॉलिंग असेंबली में एम्बेडेड रिसोर्स।

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. स्पष्ट पथ।

2. क्लाइंट की कॉलिंग असेंबली में एम्बेडेड रिसोर्स।

2. घटक जार फ़ाइल का फ़ोल्डर।

## उदाहरण

इस उदाहरण में, एक प्रयास किया जाएगा कि MyLicense.lic नामक लाइसेंस फ़ाइल को उस फ़ोल्डर में खोजा जाए जिसमें घटक है, उस फ़ोल्डर में जिसमें कॉलिंग असेंबली है, एंट्री असेंबली के फ़ोल्डर में और फिर कॉलिंग असेंबली के एम्बेडेड रिसोर्सेज़ में।

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

कम्पोनेंट जार फ़ाइल:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

यह पूर्ण या छोटा फ़ाइल नाम या एम्बेडेड रिसोर्स का नाम हो सकता है। मूल्यांकन मोड में स्विच करने के लिए खाली स्ट्रिंग का उपयोग करें।

### संबंधित देखें

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)

---

## SetLicense(Stream) {#setlicense}

घटक को लाइसेंस करता है।

```csharp
public void SetLicense(Stream stream)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| स्ट्रीम | स्ट्रीम | एक स्ट्रीम जिसमें लाइसेंस शामिल है। |

## टिप्पणियाँ

स्ट्रीम से लाइसेंस लोड करने के लिए इस मेथड का उपयोग करें।

## उदाहरण

```csharp
[C#]

License license = new License();
license.SetLicense(myStream);


[Visual Basic]

Dim license as License = new License
license.SetLicense(myStream)

License license = new License();
license.setLicense(myStream);
```

### संबंधित देखें

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)


