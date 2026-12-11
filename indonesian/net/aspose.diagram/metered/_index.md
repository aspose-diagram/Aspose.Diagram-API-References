---
title: "Kelas Metered"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Metered. Menyediakan metode untuk mengatur kunci metered"
type: docs
url: /id/net/aspose.diagram/metered/
---
## Metered class

Menyediakan metode untuk mengatur kunci terukur.

```csharp
public class Metered
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Metered](metered/)() | Menginisialisasi instance baru dari kelas ini. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | Mendapatkan nama produk |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | Mengatur kunci publik dan privat metered. Jika Anda membeli lisensi metered, saat memulai aplikasi, API ini harus dipanggil, biasanya, ini sudah cukup. Namun, jika selalu gagal mengunggah data konsumsi dan melebihi 24 jam, lisensi akan diatur ke status evaluasi; untuk menghindari hal tersebut, Anda harus secara teratur memeriksa status lisensi, jika berada dalam status evaluasi, panggil API ini lagi. |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | Mendapatkan kredit konsumsi |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | Mendapatkan ukuran file konsumsi |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | Memeriksa apakah metered berlisensi |

## Contoh

Dalam contoh ini, akan dilakukan percobaan untuk mengatur kunci publik dan privat metered

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

file jar komponen:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Lihat Juga

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


