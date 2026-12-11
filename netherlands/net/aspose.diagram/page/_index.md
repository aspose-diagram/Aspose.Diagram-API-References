---
title: "Klasse Page"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Page-klasse. Bevat elementen die een pagina in het document definiëren"
type: docs
url: /nl/net/aspose.diagram/page/
---
## Page class

Bevat elementen die een pagina in het document definiëren.

```csharp
public class Page : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Page](page/#constructor)() | Constructor. |
| [Page](page/#constructor_1)(int) | Constructor. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | De ID van de oorspronkelijke tekenpagina die door beoordelaars van de tekening is gemarkeerd op afzonderlijke markup-overlays. |
| [Background](../../aspose.diagram/page/background/) { get; set; } | Een vlag die aangeeft of de pagina een achtergrondpagina is. |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | De achtergrondpagina van de pagina. |
| [Connects](../../aspose.diagram/page/connects/) { get; } | Bevat een Connect-element voor elke verbinding tussen twee vormen in een tekening. |
| [ID](../../aspose.diagram/page/id/) { get; set; } | De unieke ID van het element binnen het bovenliggende element. |
| [Name](../../aspose.diagram/page/name/) { get; set; } | De naam van het element. |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | De universele naam van het element. |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Pagina-collectie. |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Bevat elementen die het paginasheet definiëren voor een Pagina- of Master‑element. |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | Pas een vooraf ingesteld thema toe op deze pagina |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | Pas een vooraf ingestelde thema-variant quickstyle toe op deze pagina |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | Pas een vooraf ingestelde thema‑variant toe op deze pagina |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | De ID van de beoordelaar die is gekoppeld aan de markup overlay. |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | Vormverzameling. |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX en ViewCenterY geven een centraal punt op een pagina aan dat een nieuw weergave‑venster aanneemt wanneer het voor het eerst wordt geopend. |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX en ViewCenterY geven een centraal punt op een pagina aan dat een nieuw weergave‑venster aanneemt wanneer het voor het eerst wordt geopend. |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | De standaard vergrotingsfactor die wordt gebruikt wanneer een nieuw weergave‑venster van de pagina wordt geopend. Bijvoorbeeld, 1 = 100 %; 1,5 = 150 %, enzovoort. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Maakt een Activex‑besturingselement aan. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | Voegt een opmerking toe aan een vorm met de ID van de vorm. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | Voegt een opmerking toe aan een vorm. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | Voegt een opmerking toe met gedefinieerde PinX en PinY. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | Voegt een vorm, gemaakt door een master, toe aan een specifieke pagina. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | Voegt een vorm, gemaakt door een master, toe aan een pagina met gedefinieerde PinX en PinY. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | Voegt een vorm, gemaakt door een master, toe aan een pagina met gedefinieerde PinX en PinY. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | Voegt een vorm, gemaakt door een master, toe aan een pagina met gedefinieerde PinX, PinY, Breedte en Hoogte. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | Voegt een vorm, gemaakt door een master, toe aan een pagina met gedefinieerde PinX en PinY. |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | Voegt tekst toe met gedefinieerde PinX en PinY. |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | Voegt tekst toe met gedefinieerde PinX en PinY. |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | Past stijl toe voor de volledige pagina. |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | Automatisch spatiëren van vormen |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | Brengt een vorm, gedefinieerd door ID, één positie naar voren in de Z-volgorde. |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | Brengt een vorm, gedefinieerd door ID, naar de voorgrond van de Z-volgorde. |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | Centreert de vormen van een pagina ten opzichte van de omvang van de pagina. Het centreren van vormen verandert hun onderlinge positie niet. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | Verbind vormen via connector. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | Verbind vormen via connector. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | Verbind vormen via connector. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | Verbind vormen via connector‑index. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | Verbind vormen via connector‑index. |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | Voert door de applicatie gedefinieerde taken uit die verband houden met het vrijgeven, loslaten of resetten van niet-beheerde bronnen. |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | Het proces van het tekenen van een Bézier. Het aantal punten moet gelijk aan of groter dan 3 zijn. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | Het proces van het tekenen van een enkele lijn. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | Het proces van het tekenen van een lijn. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | Het proces van het tekenen van een lijn. |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | Het proces van het tekenen van een ovaal. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | Het proces van het tekenen van een polyline. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | Het proces van het tekenen van een polyline. |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | Het proces van het tekenen van een rechthoek. |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | Het proces van het tekenen van een spline. |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | Het proces van het maken van een Container. |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | Vormen plakken |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | Vormen plakken. |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | Vormen plakken in container |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | Vormen plakken in container met verbindingsnaam |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | Vormen plakken via verbindings-ID in container |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | Vorm plakken op BeginX van Connector |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | Vorm plakken op EndX van Connector |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | Rangschikt de vormen en/of leidt de connectoren voor de pagina opnieuw. |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | Verplaatst de pagina naar een andere locatie in de pagina's. |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | Verplaatst een vorm, gedefinieerd door ID, één positie terug in de z-volgorde. |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | Verplaatst een vorm, gedefinieerd door ID, naar het einde van de z-volgorde. |

### Zie ook

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


