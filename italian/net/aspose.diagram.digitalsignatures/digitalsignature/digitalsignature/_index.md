---
title: "DigitalSignature.DigitalSignature"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Costruttore DigitalSignature. Costruttore di digitalSignature. Utilizza l'implementazione .Net"
type: docs
url: /it/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

Costruttore di digitalSignature. Utilizza l'implementazione .Net.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| certificato | X509Certificate2 | Oggetto certificato utilizzato per firmare il documento. |
| commenti | String | Lo scopo della firma. |
| signTime | DateTime | L'ora UTC in cui il documento è stato firmato. |

## Esempi

Il seguente esempio mostra come creare una firma digitale.

```csharp
[C#]
//La raccolta di firme contiene una o più firme necessarie per la firma.
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//Il certificato deve contenere la chiave privata, può essere costruito dal file del certificato o dalla raccolta di certificati di Windows.
//123456 è la password del certificato
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//imposta tutte le firme nella cartella di lavoro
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

### Vedi anche

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

Costruttore di digitalSignature. Utilizza l'implementazione Bouncy Castle.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rawData | Byte[] | Un array di byte contenente dati da un certificato X.509. |
| password | String | La password necessaria per accedere ai dati del certificato X.509. |
| commenti | String | Lo scopo della firma. |
| signTime | DateTime | L'ora UTC in cui il documento è stato firmato. |

### Vedi anche

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


