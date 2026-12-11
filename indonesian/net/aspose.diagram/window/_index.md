---
title: "Class Window"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Window. Mewakili jendela terbuka dalam sebuah instance Microsoft Visio. Elemen ini berisi informasi yang diperlukan untuk secara tepat merekonstruksi jendela antarmuka pengguna di ruang kerja aplikasi ketika file DatadiagramML pertama kali dibuka oleh Visio."
type: docs
url: /id/net/aspose.diagram/window/
---
## Window class

Mewakili jendela terbuka dalam sebuah instance Microsoft Visio. Elemen ini berisi informasi yang diperlukan untuk secara tepat membuat kembali jendela antarmuka pengguna di ruang kerja aplikasi ketika file DatadiagramML pertama kali dibuka oleh Visio.

```csharp
public class Window
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Window](window/)() | Konstruktor. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | ID kontainer: Page, Sheet, atau Master. Hanya relevan dan diperlukan jika ContainerType ditentukan. |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | Dapat berupa salah satu nilai berikut: Document, Page, atau Master. Hanya relevan ketika WindowType ditentukan sebagai Drawing atau Sheet. |
| [Document](../../aspose.diagram/window/document/) { get; set; } | Jalur file dokumen yang ditampilkan di jendela ini. Atribut ini relevan untuk jendela yang WindowType-nya ditentukan sebagai Stencil. |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | Menentukan apakah fitur kisi dinamis diaktifkan untuk dokumen atau jendela. |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | Menentukan objek yang direkatkan oleh bentuk ketika lem diaktifkan dalam dokumen. |
| [ID](../../aspose.diagram/window/id/) { get; set; } | ID unik elemen dalam elemen induknya. |
| [Master](../../aspose.diagram/window/master/) { get; set; } | ID Master jika jendela ini menampilkan master. |
| [Page](../../aspose.diagram/window/page/) { get; set; } | ID Page jika jendela ini menampilkan halaman. Hanya relevan ketika WindowType ditentukan sebagai Drawing dan ContainerType ditentukan sebagai Page. |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | ID jendela tempat jendela stencil ini berada. Hanya relevan ketika WindowType ditentukan sebagai Stencil. |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | Bendera hanya-baca jika stensil ini bukan stensil dokumen. |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | ID lembar dalam kontainer. Relevan hanya ketika Kontainer ditentukan sebagai Lembar. |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | Menentukan apakah titik koneksi ditampilkan dalam jendela. |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | Menentukan apakah grid ditampilkan dalam jendela gambar. |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | Menentukan apakah panduan ditampilkan dalam jendela gambar. |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | Menentukan apakah jeda halaman ditampilkan dalam jendela. |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | Menentukan apakah penggaris ditampilkan dalam jendela gambar. |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | Berisi kumpulan elemen SnapAngle. |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | Menentukan apakah pengaturan ekstensi snap tertentu diaktifkan atau dinonaktifkan untuk jendela aktif. Nilainya dapat berupa jumlah dari nilai-nilai dalam tabel berikut. |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | Menentukan objek yang akan dipasangkan bentuk ketika snap aktif dalam jendela. Nilainya dapat berupa jumlah nilai dalam tabel berikut. |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | Menentukan grup jendela stensil yang digabungkan yang menjadi anggota jendela tersebut. Atribut ini relevan hanya untuk elemen Window yang atribut WindowType‑nya adalah Stencil, dan hanya jika jendela stensil merupakan bagian dari grup gabungan jendela stensil. Semua jendela stensil yang merupakan bagian dari grup gabungan yang sama memiliki nilai elemen StencilGroup yang sama. |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | Mengandung bilangan bulat yang menentukan posisi relatif stensil dalam grup di sebuah jendela. |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | Menentukan lebar kontrol tab halaman dari jendela gambar (sebagai pecahan dari lebar total jendela gambar). |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | Double opsional. |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | Double opsional. |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | Double opsional. |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | Tinggi persegi panjang jendela. |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | Koordinat kiri persegi panjang jendela. |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | Atribut ini dapat berupa jumlah nilai berikut. |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | Koordinat atas persegi panjang jendela. |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | Nilai enumerasi yang dapat berupa salah satu berikut: Drawing, Sheet, Stencil, atau Icon. Elemen Window dengan WindowType='Stencil' harus muncul setelah jendela gambar induknya (WindowType='Drawing') dan sebelum elemen jendela gambar lainnya. |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | Lebar persegi panjang jendela. |

### Lihat Juga

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


