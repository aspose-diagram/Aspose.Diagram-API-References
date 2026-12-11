---
title: "Classe HTMLSaveOptions"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.Saving.HTMLSaveOptions. Permet de spécifier des options supplémentaires lors du rendu des pages de diagramme en HTML"
type: docs
url: /fr/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

Permet de spécifier des options supplémentaires lors du rendu des pages de diagramme en HTML.

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | Initialise une nouvelle instance de cette classe qui peut être utilisée pour enregistrer un document au format [`HTML`](../../aspose.diagram/savefileformat/). |

## Propriétés

| Nom | Description |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Obtient ou définit la zone des formes qui sera enregistrée. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Lorsque les caractères du diagramme sont Unicode et ne sont pas définis avec la bonne police ou que la police n'est pas installée localement, ils peuvent apparaître sous forme de blocs dans le PDF, l'image ou le XPS. Définissez la propriété DefaultFont, par exemple MingLiu ou MS Gothic, pour afficher ces caractères. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Paramètre pour le rendu du métafichier Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Spécifie si la page doit être agrandie. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Définit s'il faut exporter les formes de guide ou non. |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | Définit s'il faut exporter la page cachée ou non. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Définit s'il faut exporter les commentaires. |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | Obtient ou définit le nombre de pages à rendre en HTML. La valeur par défaut est MaxValue, ce qui signifie que toutes les pages du diagramme seront rendues. |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | Obtient ou définit l'index basé sur 0 de la première page à rendre. La valeur par défaut est 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Obtient ou définit la taille de page pour les images générées. Peut être [`PageSize`](../pagesize/) ou null. |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | Obtient ou définit la résolution du HTML généré, en points par pouce. |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | Indique s'il faut enregistrer le HTML en un seul fichier. La valeur par défaut est false. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | Spécifie si toutes les pages seront enregistrées en image ou uniquement au premier plan. |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | Spécifie le format dans lequel les pages du diagramme rendu seront enregistrées si cet objet d'options d'enregistrement est utilisé. Peut être uniquement [`HTML`](../../aspose.diagram/savefileformat/). |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | Définit s'il faut exporter le titre ou non. |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | Spécifie si la barre d'outils d'enregistrement est activée. La valeur par défaut est true. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Obtient ou définit les formes à rendre. Le nombre par défaut est 0. |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | Obtient ou définit le IStreamProvider pour l'exportation des objets. |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | Obtient ou définit le titre du diagramme à rendre en HTML. Si Title est null, Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) sera utilisé comme titre. Si Diagram.DocumentProperties.Title est null ou vide, le nom de fichier du diagramme sera utilisé comme titre. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Obtient ou définit le rappel d'avertissement. |

### Voir aussi

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


