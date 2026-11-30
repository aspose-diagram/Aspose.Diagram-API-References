---
title: "Klasse Page"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Page Klasse. Enthält Elemente, die eine Seite im Dokument definieren"
type: docs
url: /de/net/aspose.diagram/page/
---
## Page class

Enthält Elemente, die eine Seite im Dokument definieren.

```csharp
public class Page : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Page](page/#constructor)() | Konstruktor. |
| [Page](page/#constructor_1)(int) | Konstruktor. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | Die ID der ursprünglichen Zeichenblattseite, die von den Prüfern der Zeichnung in separaten Markup-Overlays markiert wurde. |
| [Background](../../aspose.diagram/page/background/) { get; set; } | Ein Flag, das angibt, ob die Seite eine Hintergrundseite ist. |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | Die Hintergrundseite der Seite. |
| [Connects](../../aspose.diagram/page/connects/) { get; } | Enthält ein Connect-Element für jede Verbindung zwischen zwei Formen in einer Zeichnung. |
| [ID](../../aspose.diagram/page/id/) { get; set; } | Die eindeutige ID des Elements innerhalb seines übergeordneten Elements. |
| [Name](../../aspose.diagram/page/name/) { get; set; } | Der Name des Elements. |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | Der universelle Name des Elements. |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Seiten-Sammlung. |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Enthält Elemente, die das Seitenblatt für ein Page- oder Master-Element definieren. |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | Wenden Sie ein vordefiniertes Design auf diese Seite an |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | Wenden Sie eine vordefinierte Designvariante Quickstyle auf diese Seite an |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | Wenden Sie eine voreingestellte Themenvariante auf dieser Seite an |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | Die ID des Prüfers, die mit dem Markup-Overlay verknüpft ist. |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | Formensammlung. |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX und ViewCenterY geben einen Mittelpunkt auf einer Seite an, den eine neue Ansicht (Fenster) beim ersten Öffnen annimmt. |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX und ViewCenterY geben einen Mittelpunkt auf einer Seite an, den eine neue Ansicht (Fenster) beim ersten Öffnen annimmt. |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | Der Standardvergrößerungsfaktor, der verwendet wird, wenn eine neue Ansicht (Fenster) der Seite geöffnet wird. Zum Beispiel, 1 = 100 %; 1,5 = 150 % und so weiter. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Erstellt ein Activex-Steuerelement. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | Fügt einem Objekt mit der Objekt-ID einen Kommentar hinzu. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | Fügt einem Objekt einen Kommentar hinzu. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | Fügt einen Kommentar mit definierten PinX und PinY hinzu. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | Fügt ein vom Master erstelltes Objekt zu einer bestimmten Seite hinzu. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | Fügt ein vom Master erstelltes Objekt auf einer Seite mit definierten PinX und PinY hinzu. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | Fügt ein vom Master erstelltes Objekt auf einer Seite mit definierten PinX und PinY hinzu. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | Fügt ein vom Master erstelltes Objekt auf einer Seite mit definierten PinX, PinY, Breite und Höhe hinzu. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | Fügt ein vom Master erstelltes Objekt auf einer Seite mit definierten PinX und PinY hinzu. |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | Fügt Text mit definierten PinX und PinY hinzu. |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | Fügt Text mit definierten PinX und PinY hinzu. |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | Wendet Stil für die gesamte Seite an. |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | Automatischer Abstand zwischen Objekten |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | Bringt ein Objekt, definiert durch ID, eine Position im Z‑Order nach vorne. |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | Bringt ein Objekt, definiert durch ID, an die Spitze des Z‑Order. |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | Zentriert die Objekte einer Seite relativ zum Umfang der Seite. Das Zentrieren der Objekte ändert nicht ihre relative Position zueinander. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | Verbinde Objekte über einen Verbinder. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | Verbinde Objekte über einen Verbinder. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | Verbinde Objekte über einen Verbinder. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | Verbinde Objekte über den Verbinder-Index. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | Verbinde Objekte über den Verbinder-Index. |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen nicht verwalteter Ressourcen verbunden sind. |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | Der Vorgang des Zeichnens von Bézier-Kurven. Die Anzahl der Punkte muss mindestens 3 betragen. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | Der Vorgang des Zeichnens einer einzelnen Linie. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | Der Vorgang des Zeichnens einer Linie. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | Der Vorgang des Zeichnens einer Linie. |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | Der Vorgang des Zeichnens eines Ovals. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | Der Vorgang des Zeichnens einer Polylinie. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | Der Vorgang des Zeichnens einer Polylinie. |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | Der Vorgang des Zeichnens eines Rechtecks. |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | Der Vorgang des Zeichnens einer Spline. |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | Der Vorgang des Erstellens eines Containers. |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | Formen verbinden |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | Formen verbinden. |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | Formen im Container verbinden |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | Formen im Container mit Verbindungsnamen verbinden |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | Formen im Container über Verbindungs-ID verbinden |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | Form an Connector's BeginX binden |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | Form an Connector's EndX binden |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | Ordnet die Formen und/oder leitet die Connectors für die Seite neu. |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | Verschiebt die Seite zu einem anderen Ort in den Seiten. |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | Verschiebt eine Form, definiert durch ID, um eine Position im Z‑Order zurück. |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | Verschiebt eine Form, definiert durch ID, nach hinten im Z‑Order. |

### Siehe auch

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


