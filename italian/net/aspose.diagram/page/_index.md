---
title: "Classe Page"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe **Aspose.Diagram.Page**. Contiene elementi che definiscono una pagina nel documento"
type: docs
url: /it/net/aspose.diagram/page/
---
## Page class

Contiene gli elementi che definiscono una pagina nel documento.

```csharp
public class Page : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Page](page/#constructor)() | Costruttore. |
| [Page](page/#constructor_1)(int) | Costruttore. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | L'ID della pagina di disegno originale che è stata annotata su sovrapposizioni di markup separate dai revisori del disegno. |
| [Background](../../aspose.diagram/page/background/) { get; set; } | Un flag che indica se la pagina è una pagina di sfondo. |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | La pagina di sfondo della pagina. |
| [Connects](../../aspose.diagram/page/connects/) { get; } | Contiene un elemento Connect per ogni connessione tra due forme in un disegno. |
| [ID](../../aspose.diagram/page/id/) { get; set; } | L'ID univoco dell'elemento all'interno del suo elemento genitore. |
| [Name](../../aspose.diagram/page/name/) { get; set; } | Il nome dell'elemento. |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | Il nome universale dell'elemento. |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Raccolta Page. |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Contiene elementi che definiscono il foglio della pagina per un elemento Page o Master. |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | Applica un tema predefinito a questa pagina |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | Applica una variante di tema predefinita quickstyle a questa pagina |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | Applica una variante di tema predefinita a questa pagina |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | L'ID del revisore associato alla sovrapposizione di markup. |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | Raccolta di forme. |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX e ViewCenterY specificano un punto centrale su una pagina che una nuova vista (finestra) assume quando viene aperta inizialmente. |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX e ViewCenterY specificano un punto centrale su una pagina che una nuova vista (finestra) assume quando viene aperta inizialmente. |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | Il fattore di ingrandimento predefinito da utilizzare quando viene aperta una nuova vista (finestra) della pagina. Per esempio, 1 = 100%; 1.5 = 150%, e così via. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Crea un controllo Activex. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | Aggiunge un commento a una forma con l'ID della forma. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | Aggiunge un commento a una forma. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | Aggiunge un commento con PinX e PinY definiti. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | Aggiunge una forma creata dal master a una pagina specifica. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | Aggiunge una forma creata dal master sulla pagina con PinX e PinY definiti. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | Aggiunge una forma creata dal master sulla pagina con PinX e PinY definiti. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | Aggiunge una forma creata dal master sulla pagina con PinX, PinY, larghezza e altezza definiti. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | Aggiunge una forma creata dal master sulla pagina con PinX e PinY definiti. |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | Aggiunge testo con PinX e PinY definiti. |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | Aggiunge testo con PinX e PinY definiti. |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | Applica lo stile per l'intera pagina. |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | Spaziatura automatica delle forme |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | Sposta una forma, definita per ID, in avanti di una posizione nell'ordine Z. |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | Sposta una forma, definita per ID, in cima all'ordine Z. |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | Centra le forme di una pagina rispetto all'estensione della pagina. Il centramento delle forme non cambia la loro posizione relativa tra loro. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | Collega le forme tramite connettore. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | Collega le forme tramite connettore. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | Collega le forme tramite connettore. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | Collega le forme tramite indice del connettore. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | Collega le forme tramite indice del connettore. |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | Esegue attività definite dall'applicazione associate al rilascio, alla liberazione o al reset delle risorse non gestite. |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | Il processo di disegno di una curva Bézier. Il numero di punti deve essere uguale o superiore a 3. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | Il processo di disegno di una singola linea. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | Il processo di disegno di una linea. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | Il processo di disegno di una linea. |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | Il processo di disegno di un ovale. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | Il processo di disegno di una polilinea. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | Il processo di disegno della polilinea. |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | Il processo di disegno del rettangolo. |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | Il processo di disegno della spline. |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | Il processo di creazione del contenitore. |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | Incolla forme |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | Incolla forme. |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | Incolla forme nel contenitore |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | Incolla forme nel contenitore usando il nome della connessione |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | Incolla forme per ID di connessione nel contenitore |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | Incolla forma al BeginX del connettore |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | Incolla forma all'EndX del connettore |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | Dispone le forme e/o riorienta i connettori per la pagina. |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | Sposta la pagina in un'altra posizione nelle pagine. |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | Sposta una forma, definita per ID, indietro di una posizione nell'ordine Z. |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | Sposta una forma, definita per ID, in fondo all'ordine Z. |

### Vedi anche

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


