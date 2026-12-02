---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "DigitalSignature-constructeur. Constructor van digitalSignature. Maakt gebruik van .Net-implementatie."
type: docs
url: /nl/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

Constructor van digitalSignature. Gebruikt .Net-implementatie.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| certificaat | X509Certificate2 | Certificaatobject dat werd gebruikt om het document te ondertekenen. |
| opmerkingen | String | Het doel van de handtekening. |
| signTime | DateTime | De UTC-tijd waarop het document werd ondertekend. |

## Voorbeelden

Het volgende voorbeeld laat zien hoe een digitale handtekening te maken.

```csharp
[C#]
//handtekeningverzameling bevat één of meer handtekeningen die nodig zijn om te ondertekenen
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//Het certificaat moet een privésleutel bevatten; het kan worden geconstrueerd vanuit een certificaatbestand of de Windows-certificaatcollectie.
//123456 is wachtwoord van het certificaat
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//stel alle handtekeningen in op het werkboek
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

### Zie ook

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

Constructor van digitalSignature. Gebruikt Bouncy Castle-implementatie.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rawData | Byte[] | Een byte-array die gegevens van een X.509-certificaat bevat. |
| password | String | Het wachtwoord dat nodig is om toegang te krijgen tot de X.509-certificaatgegevens. |
| opmerkingen | String | Het doel van de handtekening. |
| signTime | DateTime | De UTC-tijd waarop het document werd ondertekend. |

### Zie ook

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


