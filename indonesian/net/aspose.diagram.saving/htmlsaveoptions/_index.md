---
title: "Kelas HTMLSaveOptions"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Aspose.Diagram.Saving.HTMLSaveOptions kelas. Memungkinkan untuk menentukan opsi tambahan saat merender halaman diagram ke HTML"
type: docs
url: /id/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

Memungkinkan menentukan opsi tambahan saat merender halaman diagram ke HTML.

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | Menginisialisasi instance baru dari kelas ini yang dapat digunakan untuk menyimpan dokumen dalam format [`HTML`](../../aspose.diagram/savefileformat/). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Mendapatkan atau mengatur area bentuk yang akan disimpan. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Ketika karakter dalam diagram adalah unicode dan tidak diatur dengan nilai font yang benar atau font tidak terpasang secara lokal, mereka dapat muncul sebagai blok di pdf, gambar, atau XPS. Atur DefaultFont seperti MingLiu atau MS Gothic untuk menampilkan karakter tersebut. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Pengaturan untuk merender metafile Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Menentukan apakah memperbesar halaman. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Menentukan apakah perlu mengekspor bentuk panduan atau tidak. |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | Menentukan apakah perlu mengekspor halaman tersembunyi atau tidak. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Menentukan apakah perlu mengekspor komentar. |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | Mendapatkan atau mengatur jumlah halaman yang akan dirender dalam HTML. Nilai default adalah MaxValue yang berarti semua halaman diagram akan dirender. |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | Mendapatkan atau mengatur indeks berbasis 0 dari halaman pertama yang akan dirender. Nilai default adalah 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Mendapatkan atau mengatur ukuran halaman untuk gambar yang dihasilkan. Dapat berupa [`PageSize`](../pagesize/) atau null. |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | Mendapatkan atau mengatur resolusi untuk html yang dihasilkan, dalam dot per inci. |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | Menunjukkan apakah menyimpan html sebagai satu file. Nilai default adalah false. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | Menentukan apakah semua halaman akan disimpan dalam gambar atau hanya latar depan. |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | Menentukan format di mana halaman diagram yang dirender akan disimpan jika objek opsi penyimpanan ini digunakan. Hanya dapat berupa [`HTML`](../../aspose.diagram/savefileformat/). |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | Menentukan apakah perlu mengekspor judul atau tidak. |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | Menentukan apakah menyimpan toolbar. Nilai default adalah true. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Mendapatkan atau mengatur bentuk yang akan dirender. Jumlah default adalah 0. |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | Mendapatkan atau mengatur IStreamProvider untuk mengekspor objek. |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | Mendapatkan atau mengatur judul diagram yang akan dirender dalam HTML. Jika Title bernilai null Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) akan digunakan sebagai Title. Jika Diagram.DocumentProperties.Title bernilai null atau kosong nama file Diagram akan digunakan sebagai Title. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Mendapatkan atau mengatur callback peringatan. |

### Lihat Juga

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


