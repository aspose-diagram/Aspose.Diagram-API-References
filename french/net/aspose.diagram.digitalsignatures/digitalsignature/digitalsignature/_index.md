---
title: "DigitalSignature.DigitalSignature"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Constructeur DigitalSignature. Constructeur de digitalSignature. Utilise l'implémentation .Net"
type: docs
url: /fr/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

Constructeur de digitalSignature. Utilise l'implémentation .Net.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| certificat | X509Certificate2 | Objet certificat utilisé pour signer le document. |
| commentaires | Chaîne | Le but de la signature. |
| signTime | DateTime | L'heure UTC lorsque le document a été signé. |

## Exemples

L'exemple suivant montre comment créer une signature numérique.

```csharp
[C#]
//La collection de signatures contient une ou plusieurs signatures nécessaires pour signer.
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//Le certificat doit contenir une clé privée, il peut être construit à partir d'un fichier de certificat ou de la collection de certificats Windows.
//123456 est le mot de passe du certificat
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//appliquer toutes les signatures au classeur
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

### Voir aussi

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

Constructeur de digitalSignature. Utilise l'implémentation Bouncy Castle.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| rawData | Byte[] | Un tableau d'octets contenant les données d'un certificat X.509. |
| password | Chaîne | Le mot de passe requis pour accéder aux données du certificat X.509. |
| commentaires | Chaîne | Le but de la signature. |
| signTime | DateTime | L'heure UTC lorsque le document a été signé. |

### Voir aussi

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


