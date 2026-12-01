---
title: "DigitalSignature.DigitalSignature"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Konstruktor DigitalSignature. Konstruktor dari digitalSignature. Menggunakan implementasi .Net"
type: docs
url: /id/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

Konstruktor digitalSignature. Menggunakan implementasi .Net.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parameter | Type | Deskripsi |
| --- | --- | --- |
| sertifikat | X509Certificate2 | Objek sertifikat yang digunakan untuk menandatangani dokumen. |
| komentar | String | Tujuan penandatanganan. |
| signTime | DateTime | Waktu UTC saat dokumen ditandatangani. |

## Contoh

Contoh berikut menunjukkan cara membuat tanda tangan digital.

```csharp
[C#]
//Koleksi tanda tangan berisi satu atau lebih tanda tangan yang diperlukan untuk menandatangani.
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//Sertifikat harus berisi kunci pribadi, dapat dibuat dari file sertifikat atau koleksi sertifikat Windows.
//123456 adalah kata sandi sertifikat.
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//tetapkan semua tanda tangan ke workbook.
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

### Lihat Juga

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

Konstruktor digitalSignature. Menggunakan implementasi Bouncy Castle.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parameter | Type | Deskripsi |
| --- | --- | --- |
| rawData | Byte[] | Array byte yang berisi data dari sertifikat X.509. |
| password | String | Kata sandi yang diperlukan untuk mengakses data sertifikat X.509. |
| komentar | String | Tujuan penandatanganan. |
| signTime | DateTime | Waktu UTC saat dokumen ditandatangani. |

### Lihat Juga

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


