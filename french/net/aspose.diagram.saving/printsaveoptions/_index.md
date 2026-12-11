---
title: "Classe PrintSaveOptions"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.Saving.PrintSaveOptions. Permet de spécifier des options supplémentaires lors de l'impression du diagramme."
type: docs
url: /fr/net/aspose.diagram.saving/printsaveoptions/
---
## PrintSaveOptions class

Permet de spécifier des options supplémentaires lors de l'impression du diagramme.

```csharp
public class PrintSaveOptions : RenderingSaveOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [PrintSaveOptions](printsaveoptions/)() | Initialise une nouvelle instance de cette classe |

## Propriétés

| Nom | Description |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Obtient ou définit la zone des formes qui sera enregistrée. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Lorsque les caractères du diagramme sont Unicode et ne sont pas définis avec la bonne police ou que la police n'est pas installée localement, ils peuvent apparaître sous forme de blocs dans le PDF, l'image ou le XPS. Définissez la propriété DefaultFont, par exemple MingLiu ou MS Gothic, pour afficher ces caractères. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Paramètre pour le rendu du métafichier Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Spécifie si la page doit être agrandie. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Définit s'il faut exporter les formes de guide ou non. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Définit s'il faut exporter les commentaires. |
| [PageCount](../../aspose.diagram.saving/printsaveoptions/pagecount/) { get; set; } | Obtient ou définit le nombre de pages à rendre lors de l'enregistrement dans un fichier multipage. La valeur par défaut est MaxValue, ce qui signifie que toutes les pages du diagramme seront imprimées. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Obtient ou définit la taille de page pour les images générées. Peut être [`PageSize`](../pagesize/) ou null. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/printsaveoptions/saveforegroundpagesonly/) { get; set; } | Spécifie si toutes les pages seront imprimées ou uniquement le premier plan. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Spécifie le format dans lequel le document sera enregistré si cet objet d'options d'enregistrement est utilisé. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Obtient ou définit les formes à rendre. Le nombre par défaut est 0. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Obtient ou définit le rappel d'avertissement. |

### Voir aussi

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


