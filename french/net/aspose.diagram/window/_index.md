---
title: "Classe Window"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Aspose.Diagram.Window class. Représente une fenêtre ouverte dans une instance de Microsoft Visio. Cet élément contient les informations nécessaires pour recréer exactement une fenêtre d'interface utilisateur dans l'espace de travail de l'application lorsque le fichier DatadiagramML est ouvert initialement par Visio."
type: docs
url: /fr/net/aspose.diagram/window/
---
## Window class

Représente une fenêtre ouverte dans une instance de Microsoft Visio. Cet élément contient les informations nécessaires pour recréer exactement une fenêtre d'interface utilisateur dans l'espace de travail de l'application lorsque le fichier DatadiagramML est ouvert initialement par Visio.

```csharp
public class Window
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Window](window/)() | Constructeur. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | ID du conteneur : Page, Feuille ou Maître. Pertinent et nécessaire uniquement si ContainerType est spécifié. |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | Peut être l'une des valeurs suivantes : Document, Page ou Master. Pertinent uniquement lorsque WindowType est spécifié comme Drawing ou Sheet. |
| [Document](../../aspose.diagram/window/document/) { get; set; } | Chemin du fichier du document affiché dans cette fenêtre. Cet attribut est pertinent pour les fenêtres dont le WindowType est spécifié comme Stencil. |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | Spécifie si la fonction de grille dynamique est activée pour un document ou une fenêtre. |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | Spécifie les objets auxquels les formes sont collées lorsque la colle est activée dans le document. |
| [ID](../../aspose.diagram/window/id/) { get; set; } | L'ID unique de l'élément au sein de son élément parent. |
| [Master](../../aspose.diagram/window/master/) { get; set; } | ID du maître si cette fenêtre affiche un maître. |
| [Page](../../aspose.diagram/window/page/) { get; set; } | ID de la page si cette fenêtre affiche une page. Pertinent uniquement lorsque WindowType est spécifié comme Drawing et que ContainerType est spécifié comme Page. |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | ID de la fenêtre contenant cette fenêtre de pochoir. Pertinent uniquement lorsque WindowType est spécifié comme Stencil. |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | Indicateur en lecture seule si ce pochoir n'est pas un pochoir de document. |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | ID de la feuille dans le conteneur. Pertinent uniquement lorsque le conteneur est spécifié comme Feuille. |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | Spécifie si les points de connexion sont affichés dans une fenêtre. |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | Spécifie si une grille est affichée dans la fenêtre de dessin. |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | Spécifie si les repères sont affichés dans la fenêtre de dessin. |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | Spécifie si les sauts de page sont affichés dans une fenêtre. |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | Spécifie si les règles sont affichées dans la fenêtre de dessin. |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | Contient une collection d'éléments SnapAngle. |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | Spécifie si un paramètre d'extension d'accrochage spécifique est activé ou désactivé pour la fenêtre active. La valeur peut être la somme des valeurs dans le tableau suivant. |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | Spécifie les objets auxquels les formes s'alignent lorsque l'alignement est actif dans la fenêtre. La valeur peut être la somme des valeurs du tableau suivant. |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | Spécifie le groupe de fenêtres de pochoir fusionnées dont la fenêtre fait partie. Cet attribut n'est pertinent que pour les éléments Window dont l'attribut WindowType est Stencil, et uniquement si la fenêtre de pochoir fait partie d'un groupe fusionné de fenêtres de pochoir. Toutes les fenêtres de pochoir appartenant au même groupe fusionné ont la même valeur d'élément StencilGroup. |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | Contient un entier qui spécifie la position relative d'un pochoir au sein d'un groupe dans une fenêtre. |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | Spécifie la largeur du contrôle d'onglet de page d'une fenêtre de dessin (en tant que fraction de la largeur totale de la fenêtre de dessin). |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | Double optionnel. |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | Double optionnel. |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | Double optionnel. |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | Hauteur du rectangle de la fenêtre. |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | Coordonnée gauche du rectangle de la fenêtre. |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | Cet attribut peut être la somme des valeurs suivantes. |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | Coordonnée supérieure du rectangle de la fenêtre. |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | Une valeur énumérée qui peut être l'une des suivantes : Drawing, Sheet, Stencil ou Icon. Un élément Window de WindowType='Stencil' doit apparaître après sa fenêtre de dessin parente (WindowType='Drawing') et avant tout autre élément de fenêtre de dessin. |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | Largeur du rectangle de la fenêtre. |

### Voir aussi

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


