---
title: "Klass Page"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Page-klass. Innehåller element som definierar en sida i dokumentet"
type: docs
url: /sv/net/aspose.diagram/page/
---
## Page class

Innehåller element som definierar en sida i dokumentet.

```csharp
public class Page : IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Page](page/#constructor)() | Konstruktor. |
| [Page](page/#constructor_1)(int) | Konstruktor. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | ID-t för den ursprungliga ritningssidan som markerades med separata markup-lager av ritningsgranskare. |
| [Background](../../aspose.diagram/page/background/) { get; set; } | En flagga som indikerar om sidan är en bakgrundssida. |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | Sidans bakgrundssida. |
| [Connects](../../aspose.diagram/page/connects/) { get; } | Innehåller ett Connect-element för varje anslutning mellan två former i en ritning. |
| [ID](../../aspose.diagram/page/id/) { get; set; } | Det unika ID:t för elementet inom dess överordnade element. |
| [Name](../../aspose.diagram/page/name/) { get; set; } | Namnet på elementet. |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | Det universella namnet på elementet. |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Page-samling. |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Innehåller element som definierar sidbladet för ett Page- eller Master-element. |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | Tillämpa ett förinställt tema på den här sidan |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | Tillämpa en förinställd temavariant snabbstil på den här sidan |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | Tillämpa en förinställd temavariant på den här sidan |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | ID:t för granskaren som är associerad med markup‑överlägget. |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | Formsamling. |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX och ViewCenterY anger en mittpunkt på en sida som en ny vy (fönster) antar när den öppnas initialt. |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX och ViewCenterY anger en mittpunkt på en sida som en ny vy (fönster) antar när den öppnas initialt. |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | Standardförstoringsfaktor att använda när en ny vy (fönster) av sidan öppnas. Till exempel, 1 = 100 %; 1,5 = 150 %, osv. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Skapar en Activex‑kontroll. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | Lägger till en kommentar till en form med formens ID. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | Lägger till en kommentar till en form. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | Lägger till en kommentar med definierade PinX och PinY. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | Lägger till en form skapad av master till en specifik sida. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | Lägger till en form skapad av master på sidan med definierade PinX och PinY. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | Lägger till en form skapad av master på sidan med definierade PinX och PinY. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | Lägger till en form skapad av master på sidan med definierade PinX, PinY, bredd och höjd. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | Lägger till en form skapad av master på sidan med definierade PinX och PinY. |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | Lägger till text med definierade PinX och PinY. |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | Lägger till text med definierade PinX och PinY. |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | Tillämpar stil för hela sidan. |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | Automatiskt mellanrum för former |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | Flyttar en form, definierad av ID, fram ett steg i z‑ordningen. |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | Flyttar en form, definierad av ID, till främst i z‑ordningen. |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | Centrerar en sidas former i förhållande till sidans omfång. Att centrera former ändrar inte deras position relativt varandra. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | Koppla ihop former via anslutare. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | Koppla ihop former via anslutare. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | Koppla ihop former via anslutare. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | Koppla ihop former via anslutningsindex. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | Koppla ihop former via anslutningsindex. |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | Utför applikationsdefinierade uppgifter som är relaterade till att frigöra, släppa eller återställa ohanterade resurser. |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | Processen för att rita en Bézier. Antalet punkter bör vara lika med eller större än 3. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | Processen för att rita en enkel linje. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | Processen för att rita en linje. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | Processen för att rita en linje. |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | Processen för att rita en oval. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | Processen för att rita en polylinje. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | Processen för att rita en polylinje. |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | Processen för att rita en rektangel. |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | Processen för att rita en spline. |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | Processen för att skapa en Container. |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | Fäst former |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | Fäst former. |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | Fäst former i en container |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | Fäst former i en container med anslutningsnamn |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | Fäst former med anslutnings-ID i en container |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | Fäst formen till Connector's BeginX |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | Fäst formen till Connector's EndX |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | Lägger ut formerna och/eller omdirigerar anslutningarna för sidan. |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | Flyttar sidan till en annan plats i sidorna. |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | Flyttar en form, definierad av ID, ett steg bakåt i z-ordningen. |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | Flyttar en form, definierad av ID, till slutet av z-ordningen. |

### Se även

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


