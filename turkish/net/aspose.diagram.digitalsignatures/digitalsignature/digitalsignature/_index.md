---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "DigitalSignature kurucusu. digitalSignature'ın yapıcı metodu. .Net uygulamasını kullanır."
type: docs
url: /tr/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

digitalSignature yapıcısı. .Net uygulaması kullanır.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sertifika | X509Certificate2 | Belgeyi imzalamak için kullanılan sertifika nesnesi. |
| yorumlar | Dize | İmzanın amacı. |
| signTime | DateTime | Belgenin imzalandığı UTC zamanı. |

## Örnekler

Aşağıdaki örnek, dijital imza oluşturmanın nasıl yapılacağını gösterir.

```csharp
[C#]
//imza koleksiyonu, imzalamak için gereken bir veya daha fazla imza içerir.
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//Sertifikanın özel anahtar içermesi gerekir, sertifika dosyasından veya Windows sertifika koleksiyonundan oluşturulabilir.
//123456, sertifikanın şifresidir
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//tüm imzaları çalışma kitabına ayarla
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

### Ayrıca Bakınız

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

digitalSignature yapıcısı. Bouncy Castle uygulaması kullanır.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rawData | Byte[] | X.509 sertifikasından gelen verileri içeren bir bayt dizisi. |
| password | Dize | X.509 sertifika verilerine erişmek için gereken şifre. |
| yorumlar | Dize | İmzanın amacı. |
| signTime | DateTime | Belgenin imzalandığı UTC zamanı. |

### Ayrıca Bakınız

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


