---
title: "Kelas Page"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.Page. Berisi elemen yang mendefinisikan halaman dalam dokumen"
type: docs
url: /id/net/aspose.diagram/page/
---
## Page class

Berisi elemen yang mendefinisikan halaman dalam dokumen.

```csharp
public class Page : IDisposable
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Page](page/#constructor)() | Konstruktor. |
| [Page](page/#constructor_1)(int) | Konstruktor. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | ID halaman gambar asli yang ditandai pada lapisan markup terpisah oleh peninjau gambar. |
| [Background](../../aspose.diagram/page/background/) { get; set; } | Bendera yang menunjukkan apakah halaman tersebut adalah halaman latar belakang. |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | Halaman latar belakang halaman. |
| [Connects](../../aspose.diagram/page/connects/) { get; } | Berisi elemen Connect untuk setiap koneksi antara dua bentuk dalam gambar. |
| [ID](../../aspose.diagram/page/id/) { get; set; } | ID unik elemen dalam elemen induknya. |
| [Name](../../aspose.diagram/page/name/) { get; set; } | Nama elemen. |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | Nama universal elemen. |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Koleksi Page. |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Berisi elemen-elemen yang mendefinisikan lembar halaman untuk elemen Page atau Master. |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | Terapkan tema preset ke halaman ini |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | Terapkan varian tema preset quickstyle ke halaman ini |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | Terapkan varian tema preset ke halaman ini |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | ID peninjau yang terkait dengan lapisan markup. |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | Koleksi bentuk. |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX dan ViewCenterY menentukan titik pusat pada halaman yang diasumsikan oleh tampilan (jendela) baru saat pertama kali dibuka. |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX dan ViewCenterY menentukan titik pusat pada halaman yang diasumsikan oleh tampilan (jendela) baru saat pertama kali dibuka. |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | Faktor pembesaran default yang digunakan saat tampilan (jendela) baru halaman dibuka. Misalnya, 1 = 100%; 1.5 = 150%, dan seterusnya. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Membuat kontrol Activex. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | Menambahkan komentar ke bentuk dengan ID bentuk. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | Menambahkan komentar ke bentuk. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | Menambahkan komentar dengan PinX dan PinY yang ditentukan. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | Menambahkan bentuk yang dibuat oleh master ke halaman tertentu. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | Menambahkan bentuk yang dibuat oleh master pada halaman dengan PinX dan PinY yang ditentukan. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | Menambahkan bentuk yang dibuat oleh master pada halaman dengan PinX dan PinY yang ditentukan. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | Menambahkan bentuk yang dibuat oleh master pada halaman dengan PinX, PinY, Lebar, dan Tinggi yang ditentukan. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | Menambahkan bentuk yang dibuat oleh master pada halaman dengan PinX dan PinY yang ditentukan. |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | Menambahkan Teks dengan PinX dan PinY yang ditentukan. |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | Menambahkan Teks dengan PinX dan PinY yang ditentukan. |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | Menerapkan gaya untuk seluruh halaman. |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | Atur spasi otomatis bentuk |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | Membawa bentuk, yang didefinisikan oleh ID, maju satu posisi dalam urutan z. |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | Membawa bentuk, yang didefinisikan oleh ID, ke depan urutan z. |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | Menyelaraskan bentuk pada halaman dengan memperhatikan batas halaman. Menyelaraskan bentuk tidak mengubah posisi mereka relatif satu sama lain. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | Hubungkan bentuk melalui konektor. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | Hubungkan bentuk melalui konektor. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | Hubungkan bentuk melalui konektor. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | Hubungkan bentuk melalui indeks konektor. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | Hubungkan bentuk melalui indeks konektor. |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | Melakukan tugas yang ditentukan aplikasi terkait dengan membebaskan, melepaskan, atau mengatur ulang sumber daya yang tidak dikelola. |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | Proses menggambar bezier. Jumlah titik harus sama atau lebih dari 3. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | Proses menggambar satu garis. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | Proses menggambar garis. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | Proses menggambar garis. |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | Proses menggambar oval. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | Proses menggambar Polyline. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | Proses menggambar polyline. |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | Proses menggambar persegi panjang. |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | Proses menggambar spline. |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | Proses membuat Container. |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | Tempelkan bentuk |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | Tempelkan bentuk. |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | Tempelkan bentuk dalam container |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | Tempelkan bentuk dalam container menggunakan nama koneksi |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | Tempelkan bentuk dengan ID koneksi dalam container |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | Tempelkan bentuk ke BeginX Connector |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | Tempelkan bentuk ke EndX Connector |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | Menyusun bentuk dan/atau mengarahkan ulang konektor untuk halaman. |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | Memindahkan halaman ke lokasi lain dalam halaman. |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | Memindahkan sebuah bentuk, yang didefinisikan oleh ID, satu posisi ke belakang dalam urutan z. |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | Memindahkan sebuah bentuk, yang didefinisikan oleh ID, ke bagian belakang urutan z. |

### Lihat Juga

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


