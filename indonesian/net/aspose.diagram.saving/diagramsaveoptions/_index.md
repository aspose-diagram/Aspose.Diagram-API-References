---
title: "Kelas DiagramSaveOptions"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Saving.DiagramSaveOptions. Dapat digunakan untuk menentukan opsi tambahan saat menyimpan diagram ke format Visio VDXVSX."
type: docs
url: /id/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

Dapat digunakan untuk menentukan opsi tambahan saat menyimpan diagram ke format Visio (VDX\VSX).

```csharp
public class DiagramSaveOptions : SaveOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | Menginisialisasi instance baru dari kelas ini yang dapat digunakan untuk menyimpan diagram dalam format VDX. |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | Menginisialisasi instance baru dari kelas ini yang dapat digunakan untuk menyimpan diagram dalam format VDX atau VSX. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | Menentukan apakah perlu memperbesar halaman untuk menyesuaikan konten gambar atau tidak. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Ketika karakter dalam diagram adalah unicode dan tidak diatur dengan nilai font yang benar atau font tidak terpasang secara lokal, mereka dapat muncul sebagai blok di pdf, gambar, atau XPS. Atur DefaultFont seperti MingLiu atau MS Gothic untuk menampilkan karakter tersebut. |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | Menentukan format di mana diagram yang dirender akan disimpan jika objek opsi penyimpanan ini digunakan. Dapat berupa [`VDX`](../../aspose.diagram/savefileformat/) atau [`VSX`](../../aspose.diagram/savefileformat/). |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Mendapatkan atau mengatur callback peringatan. |

## Catatan

Saat ini hanya menyediakan properti SaveFormat, tetapi di masa depan akan ditambahkan opsi lain.

### Lihat Juga

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


