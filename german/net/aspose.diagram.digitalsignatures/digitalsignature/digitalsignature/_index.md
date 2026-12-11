---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "DigitalSignature-Konstruktor. Konstruktor von digitalSignature. Verwendet .Net-Implementierung."
type: docs
url: /de/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

Konstruktor von digitalSignature. Verwendet .Net-Implementierung.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Zertifikat | X509Certificate2 | Zertifikatsobjekt, das zum Signieren des Dokuments verwendet wurde. |
| Kommentare | String | Der Zweck der Signatur. |
| signTime | DateTime | Die UTC-Zeit, zu der das Dokument signiert wurde. |

## Beispiele

Das folgende Beispiel zeigt, wie eine digitale Signatur erstellt wird.

```csharp
[C#]
//Die Signatursammlung enthält eine oder mehrere Signaturen, die zum Signieren benötigt werden.
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//Das Zertifikat muss einen privaten Schlüssel enthalten, es kann aus einer Zertifikatsdatei oder der Windows-Zertifikatsammlung erstellt werden.
//123456 ist das Passwort des Zertifikats.
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//Alle Signaturen im Arbeitsbuch setzen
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

### Siehe auch

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

Konstruktor von digitalSignature. Verwendet Bouncy Castle-Implementierung.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rawData | Byte[] | Ein Byte-Array, das Daten aus einem X.509-Zertifikat enthält. |
| password | String | Das Passwort, das zum Zugriff auf die X.509-Zertifikatsdaten erforderlich ist. |
| Kommentare | String | Der Zweck der Signatur. |
| signTime | DateTime | Die UTC-Zeit, zu der das Dokument signiert wurde. |

### Siehe auch

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


