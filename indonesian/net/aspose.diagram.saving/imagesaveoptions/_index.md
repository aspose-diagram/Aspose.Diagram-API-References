---
title: "Kelas ImageSaveOptions"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Saving.ImageSaveOptions. Memungkinkan untuk menentukan opsi tambahan saat merender halaman diagram menjadi gambar"
type: docs
url: /id/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

Memungkinkan menentukan opsi tambahan saat merender halaman diagram ke gambar.

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | Menginisialisasi instance baru dari kelas ini yang dapat digunakan untuk menyimpan gambar yang dirender dalam format [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) atau [`Jpeg`](../../aspose.diagram/savefileformat/). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Mendapatkan atau mengatur area bentuk yang akan disimpan. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | Menentukan tingkat kualitas yang digunakan selama komposit. |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | Parameter ini mirip dengan skala, tetapi tidak memengaruhi ukuran gambar yang dihasilkan. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Ketika karakter dalam diagram adalah unicode dan tidak diatur dengan nilai font yang benar atau font tidak terpasang secara lokal, mereka dapat muncul sebagai blok di pdf, gambar, atau XPS. Atur DefaultFont seperti MingLiu atau MS Gothic untuk menampilkan karakter tersebut. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Pengaturan untuk merender metafile Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Menentukan apakah memperbesar halaman. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Menentukan apakah perlu mengekspor bentuk panduan atau tidak. |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | Menentukan apakah perlu mengekspor halaman tersembunyi atau tidak. |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | Mendapatkan atau mengatur kecerahan untuk gambar yang dihasilkan. |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | Mendapatkan atau mengatur mode warna untuk gambar yang dihasilkan. |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | Mendapatkan atau mengatur kontras untuk gambar yang dihasilkan. |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | Menentukan algoritma yang digunakan ketika gambar diubah skala atau diputar. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Menentukan apakah perlu mengekspor komentar. |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | Mendapatkan atau mengatur nilai yang menentukan kualitas gambar JPEG yang dihasilkan. |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | Mendapatkan atau mengatur jumlah halaman yang akan dirender saat menyimpan ke file TIFF multipage. Defaultnya adalah MaxValue yang berarti semua halaman diagram akan dirender. |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | Mendapatkan atau mengatur indeks berbasis 0 dari halaman pertama yang akan dirender. Nilai default adalah 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Mendapatkan atau mengatur ukuran halaman untuk gambar yang dihasilkan. Dapat berupa [`PageSize`](../pagesize/) atau null. |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | Mendapatkan atau mengatur nilai yang menentukan bagaimana piksel di-offset selama proses rendering. |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | Mendapatkan atau mengatur resolusi untuk gambar yang dihasilkan, dalam dot per inci. |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | Menentukan apakah area penyimpanan sama dengan pdf. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | Menentukan apakah semua halaman akan disimpan dalam gambar atau hanya latar depan. |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | Menentukan format di mana halaman diagram yang dirender akan disimpan jika objek opsi penyimpanan ini digunakan. Dapat berupa [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) atau [`Jpeg`](../../aspose.diagram/savefileformat/). |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | Mendapatkan atau mengatur faktor zoom untuk gambar yang dihasilkan. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Mendapatkan atau mengatur bentuk yang akan dirender. Jumlah default adalah 0. |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | Menentukan apakah smoothing (antialiasing) diterapkan pada garis dan kurva serta tepi area yang terisi. |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | Mendapatkan atau mengatur jenis kompresi yang diterapkan saat menyimpan gambar yang dihasilkan ke format TIFF. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Mendapatkan atau mengatur callback peringatan. |

### Lihat Juga

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


