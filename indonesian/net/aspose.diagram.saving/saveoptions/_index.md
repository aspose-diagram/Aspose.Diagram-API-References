---
title: "Kelas SaveOptions"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Saving.SaveOptions. Ini adalah kelas dasar abstrak untuk kelas-kelas yang memungkinkan pengguna menentukan opsi tambahan saat menyimpan diagram ke dalam format tertentu"
type: docs
url: /id/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

Ini adalah kelas dasar abstrak untuk kelas yang memungkinkan pengguna menentukan opsi tambahan saat menyimpan diagram ke format tertentu.

```csharp
public abstract class SaveOptions
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Ketika karakter dalam diagram adalah unicode dan tidak diatur dengan nilai font yang benar atau font tidak terpasang secara lokal, mereka dapat muncul sebagai blok di pdf, gambar, atau XPS. Atur DefaultFont seperti MingLiu atau MS Gothic untuk menampilkan karakter tersebut. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Menentukan format di mana dokumen akan disimpan jika objek opsi penyimpanan ini digunakan. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Mendapatkan atau mengatur callback peringatan. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | Membuat objek opsi penyimpanan dari kelas yang sesuai untuk format penyimpanan yang ditentukan. |

## Catatan

Sebuah instance dari kelas SaveOptions atau kelas turunan apa pun diteruskan ke overload stream Save atau string Save agar pengguna dapat menentukan opsi khusus saat menyimpan dokumen.

### Lihat Juga

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


