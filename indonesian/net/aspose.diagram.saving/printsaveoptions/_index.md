---
title: "Kelas PrintSaveOptions"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Saving.PrintSaveOptions. Memungkinkan untuk menentukan opsi tambahan saat mencetak diagram."
type: docs
url: /id/net/aspose.diagram.saving/printsaveoptions/
---
## PrintSaveOptions class

Memungkinkan menentukan opsi tambahan saat mencetak diagram.

```csharp
public class PrintSaveOptions : RenderingSaveOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [PrintSaveOptions](printsaveoptions/)() | Menginisialisasi instance baru dari kelas ini |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Mendapatkan atau mengatur area bentuk yang akan disimpan. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Ketika karakter dalam diagram adalah unicode dan tidak diatur dengan nilai font yang benar atau font tidak terpasang secara lokal, mereka dapat muncul sebagai blok di pdf, gambar, atau XPS. Atur DefaultFont seperti MingLiu atau MS Gothic untuk menampilkan karakter tersebut. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Pengaturan untuk merender metafile Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Menentukan apakah memperbesar halaman. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Menentukan apakah perlu mengekspor bentuk panduan atau tidak. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Menentukan apakah perlu mengekspor komentar. |
| [PageCount](../../aspose.diagram.saving/printsaveoptions/pagecount/) { get; set; } | Mendapatkan atau mengatur jumlah halaman yang akan dirender saat menyimpan ke file multipage. Defaultnya adalah MaxValue yang berarti semua halaman diagram akan dicetak. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Mendapatkan atau mengatur ukuran halaman untuk gambar yang dihasilkan. Dapat berupa [`PageSize`](../pagesize/) atau null. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/printsaveoptions/saveforegroundpagesonly/) { get; set; } | Menentukan apakah semua halaman akan dicetak atau hanya latar depan. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Menentukan format di mana dokumen akan disimpan jika objek opsi penyimpanan ini digunakan. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Mendapatkan atau mengatur bentuk yang akan dirender. Jumlah default adalah 0. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Mendapatkan atau mengatur callback peringatan. |

### Lihat Juga

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


