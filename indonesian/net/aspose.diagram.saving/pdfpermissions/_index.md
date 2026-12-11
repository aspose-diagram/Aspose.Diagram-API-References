---
title: "Enum PdfPermissions"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Enum Aspose.Diagram.Saving.PdfPermissions. Menentukan izin pengguna untuk dokumen PDF"
type: docs
url: /id/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

Menentukan izin pengguna untuk dokumen PDF.

```csharp
[Flags]
public enum PdfPermissions
```

### Nilai

| Nama | Nilai | Deskripsi |
| --- | --- | --- |
| DisallowAll | `0` | Melarang semua operasi pada dokumen PDF. Ini adalah nilai default. |
| Printing | `4` | Mengizinkan pencetakan dokumen. |
| ModifyContents | `8` | Mengizinkan memodifikasi isi dokumen. |
| ContentCopy | `10` | Mengizinkan menyalin atau mengekstrak teks dan grafik dari dokumen, termasuk ekstraksi untuk tujuan aksesibilitas. |
| ModifyAnnotations | `20` | Mengizinkan menambahkan atau memodifikasi anotasi teks. Saat menggunakan enkripsi RC4 40-bit, opsi ini juga mengizinkan mengisi bidang formulir. |
| FillIn | `100` | Mengizinkan mengisi formulir dan menandatangani dokumen. Saat menggunakan enkripsi RC4 40-bit, opsi ini diabaikan dan pengisian formulir diizinkan setiap kali ModifyAnnotations diatur. |
| ContentCopyForAccessibility | `200` | Mengizinkan mengekstrak teks dan grafik untuk mendukung aksesibilitas bagi pengguna disabilitas atau untuk tujuan lain. Saat menggunakan enkripsi RC4 40-bit, opsi ini diabaikan dan aksesibilitas diizinkan setiap kali ContentCopy diatur. |
| DocumentAssembly | `400` | Mengizinkan merakit dokumen: menyisipkan, memutar, atau menghapus halaman serta membuat elemen navigasi seperti bookmark atau gambar mini. Saat menggunakan enkripsi RC4 40-bit, opsi ini diabaikan dan perakitan dokumen diizinkan ketika ModifyContents diatur. |
| HighResolutionPrinting | `804` | Mengizinkan mencetak dokumen dengan resolusi tertinggi yang memungkinkan. Saat menggunakan enkripsi RC4 40-bit, opsi ini diabaikan dan pencetakan resolusi tinggi diizinkan ketika Printing diatur. |
| AllowAll | `FFFF` | Mengizinkan semua operasi pada dokumen PDF. |

### Lihat Juga

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


