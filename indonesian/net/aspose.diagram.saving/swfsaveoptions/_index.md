---
title: "Kelas SWFSaveOptions"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Saving.SWFSaveOptions. Memungkinkan menentukan opsi tambahan saat merender halaman diagram ke SWF."
type: docs
url: /id/net/aspose.diagram.saving/swfsaveoptions/
---
## SWFSaveOptions class

Memungkinkan menentukan opsi tambahan saat merender halaman diagram ke SWF.

```csharp
public class SWFSaveOptions : SaveOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [SWFSaveOptions](swfsaveoptions/)() | Menginisialisasi sebuah instance baru dari kelas ini yang dapat digunakan untuk menyimpan dokumen dalam format [`XPS`](../../aspose.diagram/savefileformat/). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Ketika karakter dalam diagram adalah unicode dan tidak diatur dengan nilai font yang benar atau font tidak terpasang secara lokal, mereka dapat muncul sebagai blok di pdf, gambar, atau XPS. Atur DefaultFont seperti MingLiu atau MS Gothic untuk menampilkan karakter tersebut. |
| [PageCount](../../aspose.diagram.saving/swfsaveoptions/pagecount/) { get; set; } | Mendapatkan atau mengatur jumlah halaman yang akan dirender dalam XPS. Nilai default adalah MaxValue yang berarti semua halaman diagram akan dirender. |
| [PageIndex](../../aspose.diagram.saving/swfsaveoptions/pageindex/) { get; set; } | Mendapatkan atau mengatur indeks berbasis 0 dari halaman pertama yang akan dirender. Nilai default adalah 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/swfsaveoptions/saveforegroundpagesonly/) { get; set; } | Menentukan apakah semua halaman akan disimpan dalam gambar atau hanya latar depan. |
| override [SaveFormat](../../aspose.diagram.saving/swfsaveoptions/saveformat/) { get; set; } | Menentukan format di mana halaman diagram yang dirender akan disimpan jika objek opsi penyimpanan ini digunakan. Hanya dapat berupa [`XPS`](../../aspose.diagram/savefileformat/). |
| [ViewerIncluded](../../aspose.diagram.saving/swfsaveoptions/viewerincluded/) { get; set; } | Menentukan apakah dokumen SWF yang dihasilkan harus menyertakan penampil dokumen terintegrasi atau tidak. Nilai default adalah `true`. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Mendapatkan atau mengatur callback peringatan. |

### Lihat Juga

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


