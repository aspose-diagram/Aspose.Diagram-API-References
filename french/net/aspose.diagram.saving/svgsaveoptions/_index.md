---
title: "Classe SVGSaveOptions"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.Saving.SVGSaveOptions. Permet de spécifier des options supplémentaires lors du rendu des pages de diagramme au format SVG."
type: docs
url: /fr/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

Permet de spécifier des options supplémentaires lors du rendu des pages de diagramme en SVG.

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | Initialise une nouvelle instance de cette classe qui peut être utilisée pour enregistrer un document au format [`XPS`](../../aspose.diagram/savefileformat/). |

## Propriétés

| Nom | Description |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Obtient ou définit la zone des formes qui sera enregistrée. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | Le chemin personnalisé (URL) de l'utilisateur enregistré dans le fichier SVG généré pour l'image. Si l'utilisateur ne le définit pas, le répertoire actuel sera utilisé. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Lorsque les caractères du diagramme sont Unicode et ne sont pas définis avec la bonne police ou que la police n'est pas installée localement, ils peuvent apparaître sous forme de blocs dans le PDF, l'image ou le XPS. Définissez la propriété DefaultFont, par exemple MingLiu ou MS Gothic, pour afficher ces caractères. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Paramètre pour le rendu du métafichier Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Spécifie si la page doit être agrandie. |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | Définit s'il faut exporter les éléments rectangle sous forme de balise rect ou non. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Définit s'il faut exporter les formes de guide ou non. |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | Définit s'il faut exporter la page cachée ou non. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Définit s'il faut exporter les commentaires. |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | Définit s'il faut exporter l'échelle dans une matrice ou non. |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | Définit s'il faut enregistrer le motif de ligne personnalisé. |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | Définit s'il faut enregistrer l'image séparément. |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | Obtient ou définit l'index basé sur zéro de la page à rendre. La valeur par défaut est 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Obtient ou définit la taille de page pour les images générées. Peut être [`PageSize`](../pagesize/) ou null. |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | Obtient ou définit une valeur déterminant la qualité des images générées à appliquer uniquement lors de l'enregistrement des pages au format `Jpeg`. La valeur par défaut est 100. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Spécifie le format dans lequel le document sera enregistré si cet objet d'options d'enregistrement est utilisé. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Obtient ou définit les formes à rendre. Le nombre par défaut est 0. |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | Si cette propriété est vraie, le SVG généré s'adaptera à la fenêtre d'affichage. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Obtient ou définit le rappel d'avertissement. |

### Voir aussi

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


