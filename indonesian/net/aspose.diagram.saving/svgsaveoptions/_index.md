---
title: "Kelas SVGSaveOptions"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Saving.SVGSaveOptions. Memungkinkan untuk menentukan opsi tambahan saat merender halaman diagram ke SVG."
type: docs
url: /id/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

Memungkinkan menentukan opsi tambahan saat merender halaman diagram ke SVG.

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | Menginisialisasi sebuah instance baru dari kelas ini yang dapat digunakan untuk menyimpan dokumen dalam format [`XPS`](../../aspose.diagram/savefileformat/). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Mendapatkan atau mengatur area bentuk yang akan disimpan. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | Jalur khusus (URL) yang ditentukan pengguna disimpan dalam file SVG yang dihasilkan untuk gambar. Jika tidak ditentukan oleh pengguna, direktori saat ini akan digunakan. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Ketika karakter dalam diagram adalah unicode dan tidak diatur dengan nilai font yang benar atau font tidak terpasang secara lokal, mereka dapat muncul sebagai blok di pdf, gambar, atau XPS. Atur DefaultFont seperti MingLiu atau MS Gothic untuk menampilkan karakter tersebut. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Pengaturan untuk merender metafile Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Menentukan apakah memperbesar halaman. |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | Menentukan apakah perlu mengekspor elemen persegi panjang sebagai tag rect atau tidak. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Menentukan apakah perlu mengekspor bentuk panduan atau tidak. |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | Menentukan apakah perlu mengekspor halaman tersembunyi atau tidak. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Menentukan apakah perlu mengekspor komentar. |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | Menentukan apakah perlu mengekspor skala dalam matriks atau tidak. |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | Menentukan apakah menyimpan pola garis khusus. |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | Menentukan apakah menyimpan gambar secara terpisah. |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | Mendapatkan atau mengatur indeks berbasis 0 dari halaman yang akan dirender. Defaultnya adalah 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Mendapatkan atau mengatur ukuran halaman untuk gambar yang dihasilkan. Dapat berupa [`PageSize`](../pagesize/) atau null. |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | Mendapatkan atau mengatur nilai yang menentukan kualitas gambar yang dihasilkan, hanya diterapkan saat menyimpan halaman ke format `Jpeg`. Nilai defaultnya adalah 100. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Menentukan format di mana dokumen akan disimpan jika objek opsi penyimpanan ini digunakan. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Mendapatkan atau mengatur bentuk yang akan dirender. Jumlah default adalah 0. |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | Jika properti ini bernilai true, SVG yang dihasilkan akan menyesuaikan dengan viewport. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Mendapatkan atau mengatur callback peringatan. |

### Lihat Juga

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


