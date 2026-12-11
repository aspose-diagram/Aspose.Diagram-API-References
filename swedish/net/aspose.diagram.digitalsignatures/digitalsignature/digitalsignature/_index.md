---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "DigitalSignature-konstruktor. Konstruktor för digitalSignature. Använder .Net-implementation"
type: docs
url: /sv/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

Konstruktor för digitalSignature. Använder .Net-implementation.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| certifikat | X509Certificate2 | Certifikatobjekt som användes för att signera dokumentet. |
| kommentarer | Sträng | Syftet med signaturen. |
| signTime | DateTime | Den UTC-tiden när dokumentet signerades. |

## Exempel

Följande exempel visar hur man skapar en digital signatur.

```csharp
[C#]
//Signatursamlingen innehåller en eller flera signaturer som behövs för att signera.
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//Certifikatet måste innehålla en privat nyckel, det kan konstrueras från certifikatfil eller Windows certifikatkollektion.
//123456 är lösenordet för certifikatet
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//sätt alla signaturer till arbetsboken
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

### Se även

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

Konstruktor för digitalSignature. Använder Bouncy Castle-implementation.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rawData | Byte[] | En byte-array som innehåller data från ett X.509-certifikat. |
| password | Sträng | Lösenordet som krävs för att komma åt X.509-certifikatdata. |
| kommentarer | Sträng | Syftet med signaturen. |
| signTime | DateTime | Den UTC-tiden när dokumentet signerades. |

### Se även

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


