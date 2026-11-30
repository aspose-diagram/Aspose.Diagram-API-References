---
title: "Classe Page"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.Page. Contient les éléments qui définissent une page dans le document"
type: docs
url: /fr/net/aspose.diagram/page/
---
## Page class

Contient les éléments qui définissent une page dans le document.

```csharp
public class Page : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Page](page/#constructor)() | Constructeur. |
| [Page](page/#constructor_1)(int) | Constructeur. |

## Propriétés

| Nom | Description |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | L'ID de la page de dessin originale qui a été annotée avec des superpositions de marquage séparées par les examinateurs du dessin. |
| [Background](../../aspose.diagram/page/background/) { get; set; } | Un indicateur indiquant si la page est une page d'arrière-plan. |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | La page d'arrière-plan de la page. |
| [Connects](../../aspose.diagram/page/connects/) { get; } | Contient un élément Connect pour chaque connexion entre deux formes dans un dessin. |
| [ID](../../aspose.diagram/page/id/) { get; set; } | L'ID unique de l'élément au sein de son élément parent. |
| [Name](../../aspose.diagram/page/name/) { get; set; } | Le nom de l'élément. |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | Le nom universel de l'élément. |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Collection Page. |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Contient des éléments qui définissent la feuille de page pour un élément Page ou Master. |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | Appliquer un thème prédéfini à cette page |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | Appliquer une variante de thème prédéfini quickstyle à cette page |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | Appliquer une variante de thème prédéfinie à cette page |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | L'ID du réviseur associé à la superposition de balisage. |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | Collection de formes. |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX et ViewCenterY spécifient un point central sur une page que la nouvelle vue (fenêtre) adopte lorsqu'elle est ouverte initialement. |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX et ViewCenterY spécifient un point central sur une page que la nouvelle vue (fenêtre) adopte lorsqu'elle est ouverte initialement. |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | Le facteur d'agrandissement par défaut à utiliser lorsqu'une nouvelle vue (fenêtre) de la page est ouverte. Par exemple, 1 = 100 %; 1,5 = 150 %, etc. |

## Méthodes

| Nom | Description |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Crée un contrôle Activex. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | Ajoute un commentaire à une forme avec l'ID de la forme. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | Ajoute un commentaire à une forme. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | Ajoute un commentaire avec les coordonnées PinX et PinY définies. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | Ajoute une forme créée par le maître à une page spécifique. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | Ajoute une forme créée par le maître sur la page avec les coordonnées PinX et PinY définies. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | Ajoute une forme créée par le maître sur la page avec les coordonnées PinX et PinY définies. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | Ajoute une forme créée par le maître sur la page avec les coordonnées PinX, PinY, la largeur et la hauteur définies. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | Ajoute une forme créée par le maître sur la page avec les coordonnées PinX et PinY définies. |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | Ajoute du texte avec les coordonnées PinX et PinY définies. |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | Ajoute du texte avec les coordonnées PinX et PinY définies. |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | Applique le style pour toute la page. |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | Espacement automatique des formes |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | Déplace une forme, définie par ID, d'une position vers l'avant dans l'ordre Z. |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | Déplace une forme, définie par ID, au premier plan de l'ordre Z. |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | Centre les formes d'une page par rapport à l'étendue de la page. Le centrage des formes ne modifie pas leur position relative les unes par rapport aux autres. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | Connecte les formes via un connecteur. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | Connecte les formes via un connecteur. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | Connecte les formes via un connecteur. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | Connecte les formes via l'index du connecteur. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | Connecte les formes via l'index du connecteur. |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | Effectue les tâches définies par l'application associées à la libération, la remise ou la réinitialisation des ressources non gérées. |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | Le processus de dessin d'une courbe de Bézier. Le nombre de points doit être égal ou supérieur à 3. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | Le processus de dessin d'une ligne unique. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | Le processus de dessin d'une ligne. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | Le processus de dessin d'une ligne. |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | Le processus de dessin d'un ovale. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | Le processus de dessin d'une polyligne. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | Le processus de dessin d'une polyligne. |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | Le processus de dessin d'un rectangle. |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | Le processus de dessin d'une spline. |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | Le processus de création d'un conteneur. |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | Coller les formes |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | Coller les formes. |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | Coller les formes dans le conteneur |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | Coller les formes dans le conteneur en utilisant le nom de connexion |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | Coller les formes par identifiant de connexion dans le conteneur |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | Coller la forme au BeginX du Connecteur |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | Coller la forme au EndX du Connecteur |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | Dispose les formes et/ou reroute les connecteurs pour la page. |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | Déplace la page vers un autre emplacement parmi les pages. |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | Déplace une forme, définie par ID, d'une position en arrière dans l'ordre Z. |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | Déplace une forme, définie par ID, à l'arrière de l'ordre Z. |

### Voir aussi

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


