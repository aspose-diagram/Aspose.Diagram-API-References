---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram .NET के लिए API Reference"
description: "DigitalSignature कंस्ट्रक्टर। digitalSignature का कंस्ट्रक्टर। .Net कार्यान्वयन का उपयोग करता है"
type: docs
url: /hi/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

digitalSignature का कंस्ट्रक्टर। .Net इम्प्लीमेंटेशन का उपयोग करता है।

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| प्रमाणपत्र | X509Certificate2 | दस्तावेज़ पर हस्ताक्षर करने के लिए उपयोग किया गया प्रमाणपत्र ऑब्जेक्ट। |
| टिप्पणियाँ | स्ट्रिंग | सिग्नेचर का उद्देश्य। |
| signTime | DateTime | दस्तावेज़ पर हस्ताक्षर किए जाने का यूटीसी समय। |

## उदाहरण

निम्नलिखित उदाहरण दिखाता है कि डिजिटल हस्ताक्षर कैसे बनाएं।

```csharp
[C#]
//हस्ताक्षर संग्रह में एक या अधिक हस्ताक्षर होते हैं जो आवश्यक हैं।
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//प्रमाणपत्र में निजी कुंजी होनी चाहिए, इसे प्रमाणपत्र फ़ाइल या विंडोज़ प्रमाणपत्र संग्रह से बनाया जा सकता है।
//123456 प्रमाणपत्र का पासवर्ड है।
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//सभी हस्ताक्षर को वर्कबुक में सेट करें।
wb.SetDigitalSignature(dsc);
wb.Save(@"newfile.xlsx");


[Visual Basic]
'signature collection contains one or more signature needed to sign
Dim dsc As DigitalSignatureCollection = New DigitalSignatureCollection()
'The cert must contain private key, it can be contructed from cert file or windows certificate collection.
Dim cert As X509Certificate2 = New X509Certificate2("mykey2.pfx", "123456")
'create a signature with certificate, sign purpose and sign time
Dim ds As DigitalSignature = New DigitalSignature(cert, "test for sign", DateTime.Now)
dsc.Add(ds)
Dim wb As Workbook = New Workbook()
'set all signatures to workbook
wb.SetDigitalSignature(dsc)
wb.Save("newfile.xlsx")
```

### संबंधित देखें

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

digitalSignature का कंस्ट्रक्टर। Bouncy Castle इम्प्लीमेंटेशन का उपयोग करता है।

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| rawData | Byte[] | एक बाइट एरे जिसमें X.509 प्रमाणपत्र का डेटा होता है। |
| पासवर्ड | स्ट्रिंग | X.509 प्रमाणपत्र डेटा तक पहुँचने के लिए आवश्यक पासवर्ड। |
| टिप्पणियाँ | स्ट्रिंग | सिग्नेचर का उद्देश्य। |
| signTime | DateTime | दस्तावेज़ पर हस्ताक्षर किए जाने का यूटीसी समय। |

### संबंधित देखें

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


