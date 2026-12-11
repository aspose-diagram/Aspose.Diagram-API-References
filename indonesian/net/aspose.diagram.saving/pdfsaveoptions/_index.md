---
title: "Kelas PdfSaveOptions"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Saving.PdfSaveOptions. Memungkinkan menentukan opsi tambahan saat merender halaman diagram ke PDF"
type: docs
url: /id/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

Memungkinkan menentukan opsi tambahan saat merender halaman diagram ke PDF.

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | Menginisialisasi sebuah instance baru dari kelas ini yang dapat digunakan untuk menyimpan dokumen dalam format [`Pdf`](../../aspose.diagram/savefileformat/). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Mendapatkan atau mengatur area bentuk yang akan disimpan. |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | Mendapatkan dan mengatur objek [`PdfBookmarkEntry`](../pdfbookmarkentry/). |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | Tingkat kepatuhan yang diinginkan untuk dokumen PDF yang dihasilkan. Default adalah Pdf15. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Ketika karakter dalam diagram adalah unicode dan tidak diatur dengan nilai font yang benar atau font tidak terpasang secara lokal, mereka dapat muncul sebagai blok di pdf, gambar, atau XPS. Atur DefaultFont seperti MingLiu atau MS Gothic untuk menampilkan karakter tersebut. |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | Mendapatkan atau mengatur detail tanda tangan digital. Jika tidak diatur, maka tidak ada penandatanganan yang akan dilakukan. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Pengaturan untuk merender metafile Emf. |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | Mendapatkan atau mengatur detail enkripsi. Jika tidak diatur, maka tidak ada enkripsi yang akan dilakukan. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Menentukan apakah memperbesar halaman. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Menentukan apakah perlu mengekspor bentuk panduan atau tidak. |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | Menentukan apakah perlu mengekspor halaman tersembunyi atau tidak. |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | Mendapatkan atau mengatur resolusi horizontal untuk gambar yang dihasilkan, dalam titik per inci. Menerapkan metode pembuatan gambar kecuali gambar format Emf. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Menentukan apakah perlu mengekspor komentar. |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | Menentukan kualitas kompresi JPEG untuk gambar (jika kompresi JPEG digunakan). Default adalah 95. |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | Mendapatkan atau mengatur jumlah halaman yang akan dirender dalam PDF. Default adalah MaxValue yang berarti semua halaman diagram akan dirender. |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | Mendapatkan atau mengatur indeks berbasis 0 dari halaman pertama yang akan dirender. Nilai default adalah 0. |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | Mengontrol/menunjukkan kemajuan proses penyimpanan halaman. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Mendapatkan atau mengatur ukuran halaman untuk gambar yang dihasilkan. Dapat berupa [`PageSize`](../pagesize/) atau null. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | Menentukan apakah semua halaman akan disimpan dalam gambar atau hanya latar depan. |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | Menentukan format di mana halaman diagram yang dirender akan disimpan jika objek opsi penyimpanan ini digunakan. Hanya dapat berupa [`PDF`](../../aspose.diagram/savefileformat/). |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Mendapatkan atau mengatur bentuk yang akan dirender. Jumlah default adalah 0. |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | Menentukan apakah diagram dibagi menjadi beberapa halaman sesuai dengan pengaturan halaman. |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | Menentukan jenis kompresi yang akan digunakan untuk semua aliran konten kecuali gambar. Defaultnya adalah Flate. |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | Mendapatkan atau mengatur resolusi vertikal untuk gambar yang dihasilkan, dalam dot per inci. Berlaku untuk metode pembuatan gambar kecuali gambar berformat Emf. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Mendapatkan atau mengatur callback peringatan. |

### Lihat Juga

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


