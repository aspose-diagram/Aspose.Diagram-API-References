---
title: "Sınıf Page"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Page sınıf. Belgede bir sayfayı tanımlayan öğeleri içerir"
type: docs
url: /tr/net/aspose.diagram/page/
---
## Page class

Belgede bir sayfayı tanımlayan öğeleri içerir.

```csharp
public class Page : IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Page](page/#constructor)() | Yapıcı. |
| [Page](page/#constructor_1)(int) | Yapıcı. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | Çizimin inceleyenleri tarafından ayrı işaretleme katmanları üzerinde işaretlenen orijinal çizim sayfasının kimliği. |
| [Background](../../aspose.diagram/page/background/) { get; set; } | Sayfanın bir arka plan sayfası olup olmadığını gösteren bir bayrak. |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | Sayfanın arka plan sayfası. |
| [Connects](../../aspose.diagram/page/connects/) { get; } | Bir çizimde iki şekil arasındaki her bağlantı için bir Connect öğesi içerir. |
| [ID](../../aspose.diagram/page/id/) { get; set; } | Öğenin ebeveyn öğesi içindeki benzersiz kimliği. |
| [Name](../../aspose.diagram/page/name/) { get; set; } | Öğenin adı. |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | Öğenin evrensel adı. |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Sayfa koleksiyonu. |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Bir Sayfa ya da Ana öğe için sayfa sayfasını tanımlayan öğeleri içerir. |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | Bu sayfaya önceden ayarlanmış bir tema uygula |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | Bu sayfaya önceden ayarlanmış tema varyantı hızlı stil uygula |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | Bu sayfaya önceden ayarlanmış bir tema varyantı uygula. |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | İşaretleme katmanı ile ilişkili gözden geçirenin kimliği. |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | Şekil koleksiyonu. |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX ve ViewCenterY, bir sayfada yeni bir görünüm (pencere) ilk açıldığında varsaydığı merkez noktasını belirtir. |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX ve ViewCenterY, bir sayfada yeni bir görünüm (pencere) ilk açıldığında varsaydığı merkez noktasını belirtir. |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | Sayfanın yeni bir görünümü (pencere) açıldığında kullanılacak varsayılan büyütme faktörü. Örneğin, 1 = %100; 1.5 = %150 vb. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Bir Activex Kontrolü oluşturur. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | Şeklin kimliğiyle bir şekle yorum ekler. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | Bir şekle yorum ekler. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | Tanımlı PinX ve PinY ile yorum ekler. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | Ana şablon tarafından oluşturulan şekli belirli bir sayfaya ekler. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | Ana şablon tarafından oluşturulan şekli, tanımlı PinX ve PinY ile sayfaya ekler. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | Ana şablon tarafından oluşturulan şekli, tanımlı PinX ve PinY ile sayfaya ekler. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | Ana şablon tarafından oluşturulan şekli, tanımlı PinX, PinY, Genişlik ve Yükseklik ile sayfaya ekler. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | Ana şablon tarafından oluşturulan şekli, tanımlı PinX ve PinY ile sayfaya ekler. |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | Tanımlı PinX ve PinY ile Metin ekler. |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | Tanımlı PinX ve PinY ile Metin ekler. |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | Tam sayfa için stil uygular. |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | Şekilleri otomatik aralıklı yerleştir. |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | Kimliğiyle tanımlanan bir şekli z-sırasında bir konum ileri getirir. |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | Kimliğiyle tanımlanan bir şekli z-sırasının önüne getirir. |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | Sayfanın şekillerini sayfanın kapsamına göre ortalar. Şekilleri ortalamak, birbirlerine göre konumlarını değiştirmez. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | Şekilleri bağlayıcı aracılığıyla bağla. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | Şekilleri bağlayıcı aracılığıyla bağla. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | Şekilleri bağlayıcı aracılığıyla bağla. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | Şekilleri bağlayıcı indeksi aracılığıyla bağla. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | Şekilleri bağlayıcı indeksi aracılığıyla bağla. |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | Uygulama tanımlı, yönetilmeyen kaynakların serbest bırakılması, salınması veya sıfırlanmasıyla ilgili görevleri yürütür. |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | Bezier çizme işlemi. Nokta sayısı 3 veya daha fazla olmalıdır. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | Tek bir çizgi çizme işlemi. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | Çizgi çizme işlemi. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | Çizgi çizme işlemi. |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | Oval çizme işlemi. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | Çoklu çizgi (Polyline) çizme işlemi. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | Polyline çizim süreci. |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | Dikdörtgen çizim süreci. |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | Spline çizim süreci. |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | Container oluşturma süreci. |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | Şekilleri yapıştır |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | Şekilleri yapıştır. |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | Konteynerdeki şekilleri yapıştır |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | Bağlantı adı kullanarak konteynerdeki şekilleri yapıştır |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | Konteynerde bağlantı kimliğiyle şekilleri yapıştır |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | Şekli Connector'ın BeginX'ine yapıştır |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | Şekli Connector'ın EndX'ine yapıştır |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | Sayfa için şekilleri düzenler ve/veya bağlayıcıları yeniden yönlendirir. |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | Sayfayı sayfalar içinde başka bir konuma taşır. |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | Bir şekli, ID ile tanımlanan, z-sırasında bir konum geriye hareket ettirir. |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | Bir şekli, ID ile tanımlanan, z-sırasının sonuna taşır. |

### Ayrıca Bakınız

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


