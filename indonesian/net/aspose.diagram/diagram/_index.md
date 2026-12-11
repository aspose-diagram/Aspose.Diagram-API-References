---
title: "Diagram Kelas"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Diagram. Elemen akar hierarki objek Visio"
type: docs
url: /id/net/aspose.diagram/diagram/
---
## Diagram class

Elemen akar dari hierarki objek Visio.

```csharp
public class Diagram : IDisposable
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Diagram](diagram/#constructor)() | Konstruktor default. |
| [Diagram](diagram/#constructor_1)(Stream) | Konstruktor kelas publik, memuat diagram dari aliran. |
| [Diagram](diagram/#constructor_4)(string) | Konstruktor kelas publik, memuat diagram dari file. |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | Konstruktor kelas publik, memuat diagram dari aliran menggunakan format yang telah ditentukan. |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | Konstruktor kelas publik, memuat diagram dari aliran menggunakan opsi pemuatan file yang telah ditentukan. |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | Konstruktor kelas publik, memuat diagram dari file menggunakan format yang telah ditentukan. |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | Konstruktor kelas publik, memuat diagram dari file menggunakan opsi pemuatan file yang telah ditentukan. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | Menentukan halaman aktif |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | Nomor build dari instance Visio yang digunakan untuk membuat dokumen. |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | Berisi tabel warna dokumen. Setiap dokumen berisi satu tabel warna, yang mencantumkan 24 warna standar yang tersedia untuk diterapkan pada objek seperti bentuk, teks, dan lapisan dalam dokumen. |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | Mengandung elemen DataConnection untuk dokumen. |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | Koleksi objek DataRecordset yang terkait dengan objek Document. |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | ID unik bahasa antarmuka pengguna yang telah ditentukan pengguna dalam Preferensi Bahasa Microsoft Office 2010. |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | Berisi elemen properti dokumen seperti judul dokumen, penulis, dan sebagainya. |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | Berisi elemen yang menentukan pengaturan dokumen. |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | Menentukan struktur ShapeSheet dokumen. |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | Mengandung slip perutean e-mail MAPI yang dienkode MIME (Multipurpose Internet Mail Extensions) untuk dokumen. |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | Mengandung elemen EventItem untuk setiap peristiwa yang harus ditanggapi oleh objek. |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | Menunjukkan jalur folder Fonts |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | Mengandung koleksi elemen Font |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | Berisi elemen untuk header dan footer dokumen. |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | Mendapatkan dan mengatur monitor interupsi. |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | Menunjukkan apakah dokumen telah dimodifikasi di luar Visio. Jika ada, Visio akan menguji sepenuhnya isi file. Abaikan untuk file yang Anda buat di luar Visio. |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | Koleksi objek Master. |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | Apakah menggunakan satuan metrik dalam gambar. Atur atribut ini ke True (1) untuk menggunakan satuan metrik; atur ke False (0) untuk menggunakan satuan Inggris. |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | Koleksi objek Page. |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | String XML Ribbon yang diteruskan ke dokumen untuk menyesuaikan antarmuka pengguna ribbon. |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | Nilai XML. |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | Menunjukkan apakah dokumen telah dimodifikasi di luar Visio. Jika ada, Visio akan menguji sepenuhnya isi file. Abaikan untuk file yang Anda buat di luar Visio. |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | Koleksi objek StyleSheet. |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | String Ribbon XML yang diteruskan ke dokumen untuk menyesuaikan toolbar Akses Cepat atau ribbon. |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | Menyimpan informasi tentang validasi diagram untuk dokumen. |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | Mendapatkan VbaProject[`VbaProject`](./vbaproject/). |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | Berisi data proyek Microsoft Visual Basic for Applications dalam format terkode MIME (Multipurpose Internet Mail Extensions). |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Nomor versi dari instance Visio. Microsoft Visio 2010 = 14. |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | Berisi elemen Window untuk sebuah dokumen. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | Menambahkan master ke diagram dari diagram sumber berdasarkan Nama master atau NameU. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | Menambahkan master ke diagram dari aliran templat berdasarkan ID master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | Menambahkan master ke diagram dari aliran templat berdasarkan Nama master atau NameU. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | Menambahkan master ke diagram dari file templat berdasarkan ID master. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | Menambahkan master ke diagram dari file templat berdasarkan Nama master atau NameU. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | Menambahkan bentuk yang dibuat oleh master ke halaman tertentu. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | Menambahkan bentuk yang dibuat oleh master pada halaman dengan PinX dan PinY yang ditentukan. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | Menambahkan bentuk yang dibuat oleh master pada halaman dengan PinX, PinY, Lebar, dan Tinggi yang ditentukan. |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | Menggabungkan objek Diagram lain. |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | Menyalin Tema dari Diagram sumber. |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | Melakukan tugas yang ditentukan aplikasi terkait dengan membebaskan, melepaskan, atau mengatur ulang sumber daya yang tidak dikelola. |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | Dapatkan jalur folder Font Default |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | Dapatkan Gaya yang tidak terpakai |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | Menunjukkan apakah diagram ini memiliki informasi tersembunyi. |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | Menata bentuk dan/atau mengarahkan ulang konektor untuk semua halaman diagram. |
| [Print](../../aspose.diagram/diagram/print/#print)() | Mencetak seluruh dokumen ke printer default. |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | Mencetak seluruh dokumen ke printer default. |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | Mencetak seluruh dokumen ke printer yang ditentukan, menggunakan kontrol pencetakan standar (tanpa Antarmuka Pengguna). |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | Mencetak dokumen sesuai dengan pengaturan printer yang ditentukan, menggunakan kontrol pencetakan standar (tanpa Antarmuka Pengguna) dan nama dokumen. |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | Mencetak seluruh dokumen ke printer yang ditentukan, menggunakan kontrol pencetakan standar (tanpa Antarmuka Pengguna). |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | Mencetak dokumen, menggunakan kontrol pencetakan standar (tanpa Antarmuka Pengguna) dan nama dokumen. |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | Mencetak dokumen sesuai dengan pengaturan printer yang ditentukan, menggunakan kontrol pencetakan standar (tanpa Antarmuka Pengguna) dan nama dokumen. |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | Mencetak dokumen, menggunakan kontrol pencetakan standar (tanpa Antarmuka Pengguna) dan nama dokumen. |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | Memanggil metode Refresh untuk semua DataRecordSet dalam Diagram. |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | Hapus informasi yang tidak terpakai |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | Menghapus VBA/makro dari diagram ini. |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | Menyimpan data diagram ke aliran. |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | Menyimpan diagram ke aliran menggunakan opsi penyimpanan yang ditentukan. |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | Menyimpan data diagram ke file. |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | Menyimpan dokumen ke file menggunakan opsi penyimpanan yang ditentukan. |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | Mengekspor diagram dari aliran vsd ke format aliran vdw. Belum diimplementasikan. |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | Mengekspor diagram dari aliran vsd ke format file *.vdw. Belum diimplementasikan. |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | Mengekspor diagram dari file vsd ke format aliran vdw. Belum diimplementasikan. |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | Mengekspor diagram dari vsd ke format vdw. Belum diimplementasikan. |

### Lihat Juga

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


