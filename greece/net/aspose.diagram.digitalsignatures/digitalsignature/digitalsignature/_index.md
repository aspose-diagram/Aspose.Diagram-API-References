---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram for .NET Αναφορά API"
description: "DigitalSignature constructor. Κατασκευαστής του digitalSignature. Χρησιμοποιεί υλοποίηση .Net"
type: docs
url: /el/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

Κατασκευαστής του digitalSignature. Χρησιμοποιεί υλοποίηση .Net.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| πιστοποιητικό | X509Certificate2 | Αντικείμενο πιστοποιητικού που χρησιμοποιήθηκε για την υπογραφή του εγγράφου. |
| σχόλια | String | Ο σκοπός της υπογραφής. |
| signTime | DateTime | Η ώρα UTC όταν υπογράφηκε το έγγραφο. |

## Παραδείγματα

Το παρακάτω παράδειγμα δείχνει πώς να δημιουργήσετε ψηφιακή υπογραφή.

```csharp
[C#]
//Η συλλογή υπογραφών περιέχει μία ή περισσότερες υπογραφές που απαιτούνται για την υπογραφή.
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//Το πιστοποιητικό πρέπει να περιέχει ιδιωτικό κλειδί, μπορεί να δημιουργηθεί από αρχείο πιστοποιητικού ή από τη συλλογή πιστοποιητικών των Windows.
//Το 123456 είναι ο κωδικός πρόσβασης του πιστοποιητικού.
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//Ορίστε όλες τις υπογραφές στο βιβλίο εργασίας.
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

### Δείτε επίσης

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

Κατασκευαστής του digitalSignature. Χρησιμοποιεί υλοποίηση Bouncy Castle.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| rawData | Byte[] | Ένας πίνακας byte που περιέχει δεδομένα από ένα πιστοποιητικό X.509. |
| password | String | Ο κωδικός πρόσβασης που απαιτείται για την πρόσβαση στα δεδομένα του πιστοποιητικού X.509. |
| σχόλια | String | Ο σκοπός της υπογραφής. |
| signTime | DateTime | Η ώρα UTC όταν υπογράφηκε το έγγραφο. |

### Δείτε επίσης

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


