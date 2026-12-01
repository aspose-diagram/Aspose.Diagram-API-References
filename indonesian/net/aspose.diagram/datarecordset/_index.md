---
title: "Kelas DataRecordSet"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.DataRecordSet. Menyimpan format, menyegarkan, dan mengekspose data yang diambil dari basis data di Microsoft Visio"
type: docs
url: /id/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Menyimpan, memformat, menyegarkan, dan mengekspor data yang diambil dari basis data di Microsoft Visio.

```csharp
public class DataRecordSet
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [DataRecordSet](datarecordset/)() | Konstruktor. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | Berisi XML yang sesuai dengan skema XML klasik ADO untuk recordset ADO dan yang menjelaskan data dalam data recordset. |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | Mendefinisikan aturan yang membandingkan kolom dalam elemen DataRecordset induk dengan item data bentuk dari tindakan penautan otomatis terakhir yang berhasil dilakukan di antarmuka pengguna. |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Nilai checksum, dihasilkan oleh Visio, dan berdasarkan properti data-recordset. Setel atribut ini ke 0; Visio menghitung ulang nilai ini saat runtime. |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | String perintah yang digunakan untuk mengquery data dari sumber data. |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | ID koneksi untuk objek DataConnection yang terkait. Tidak ada untuk sumber data XML. |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | Berisi semua elemen DataColumn dalam data recordset. |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | ID data recordset, unik dalam dokumen. |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | Nama tampilan (atau \"friendly\") dari data recordset. |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | ID baris Visio berikutnya yang tersedia. |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | Opsi yang diterapkan pada data recordset. Nilai yang mungkin dapat berupa kombinasi satu atau lebih dari yang ditampilkan dalam tabel berikut. |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | Mengidentifikasi satu atau lebih kolom primary-key dalam data recordset. |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | Menunjukkan baris dalam data recordset yang terhubung ke shape yang berada dalam konflik setelah data recordset disegarkan. RowID - Menunjukkan baris dalam data recordset yang terhubung ke shape yang berada dalam konflik setelah data recordset disegarkan. ShapeID - ID Shape dari shape yang terlibat dalam konflik. PageID - ID Halaman dari shape yang terlibat dalam konflik. |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Seberapa sering (dalam menit) Visio menyegarkan data recordset secara otomatis. Nilai ini harus 1 atau lebih. |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | Apakah antarmuka pengguna data-reconciliation harus dinonaktifkan. True (1) untuk menonaktifkan antarmuka pengguna (UI). False (0) untuk mengaktifkan UI. |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | Apakah menimpa perubahan pengguna pada item data shape dalam shape yang terhubung ke data ketika data recordset disegarkan. |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | Mendefinisikan bagaimana tautan shape-data diperlakukan ketika shape disalin atau dipotong. 1 untuk mengganti tautan yang ada pada shape target. 0 untuk mempertahankan tautan yang ada pada shape target. Jika atribut ini tidak ada, Visio menanyakan kepada pengguna apakah akan mengganti tautan pada penyalinan atau pemotongan. |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | Memetakan baris data-recordset ke sebuah shape. RowID - ID Baris dari baris, unik dalam data recordset. ShapeID - ID Shape dari shape yang terhubung ke data dalam baris data-recordset yang diidentifikasi oleh RowID. PageID - ID Halaman dari shape yang terhubung ke data dalam baris data-recordset yang diidentifikasi oleh RowID. |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | Apakah menggunakan urutan baris dalam data recordset sebagai primary key. True (1) jika ID baris ditentukan oleh urutan baris. False (0) jika ID baris ditentukan oleh nilai dalam kolom primary key pada data recordset. |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | Tanggal dan waktu recordset data terakhir diperbarui. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | Menjalankan string kueri yang terkait dengan DataRecordset yang terhubung (bukan berbasis XML) dan memperbarui bentuk yang terhubung dengan data baru dari sumber data yang dikembalikan oleh kueri. |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | Menjalankan string kueri yang terkait dengan DataRecordset yang terhubung (bukan berbasis XML) dan memperbarui bentuk yang terhubung dengan data baru dari sumber data yang dikembalikan oleh kueri. |

### Lihat Juga

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


