---
title: "Classe ImageSaveOptions"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.Saving.ImageSaveOptions. Permet de spécifier des options supplémentaires lors du rendu des pages de diagramme en images"
type: docs
url: /fr/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

Permet de spécifier des options supplémentaires lors du rendu des pages de diagramme en images.

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | Initialise une nouvelle instance de cette classe qui peut être utilisée pour enregistrer les images rendues au format [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) ou [`Jpeg`](../../aspose.diagram/savefileformat/). |

## Propriétés

| Nom | Description |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Obtient ou définit la zone des formes qui sera enregistrée. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | Spécifie le niveau de qualité à utiliser lors du compositing. |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | Ce paramètre est similaire à l'échelle, mais n'affecte pas la taille de l'image générée. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Lorsque les caractères du diagramme sont Unicode et ne sont pas définis avec la bonne police ou que la police n'est pas installée localement, ils peuvent apparaître sous forme de blocs dans le PDF, l'image ou le XPS. Définissez la propriété DefaultFont, par exemple MingLiu ou MS Gothic, pour afficher ces caractères. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Paramètre pour le rendu du métafichier Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Spécifie si la page doit être agrandie. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Définit s'il faut exporter les formes de guide ou non. |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | Définit s'il faut exporter la page cachée ou non. |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | Obtient ou définit la luminosité des images générées. |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | Obtient ou définit le mode couleur des images générées. |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | Obtient ou définit le contraste des images générées. |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | Spécifie l'algorithme utilisé lorsque les images sont redimensionnées ou pivotées. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Définit s'il faut exporter les commentaires. |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | Obtient ou définit une valeur déterminant la qualité des images JPEG générées. |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | Obtient ou définit le nombre de pages à rendre lors de l'enregistrement dans un fichier TIFF multipage. La valeur par défaut est MaxValue, ce qui signifie que toutes les pages du diagramme seront rendues. |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | Obtient ou définit l'index basé sur 0 de la première page à rendre. La valeur par défaut est 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Obtient ou définit la taille de page pour les images générées. Peut être [`PageSize`](../pagesize/) ou null. |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | Obtient ou définit une valeur spécifiant comment les pixels sont décalés pendant le rendu. |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | Obtient ou définit la résolution des images générées, en points par pouce. |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | Spécifie si la zone d'enregistrement est la même que le PDF. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | Spécifie si toutes les pages seront enregistrées en image ou uniquement au premier plan. |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | Spécifie le format dans lequel les pages de diagramme rendues seront enregistrées si cet objet d'options d'enregistrement est utilisé. Peut être [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) ou [`Jpeg`](../../aspose.diagram/savefileformat/). |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | Obtient ou définit le facteur de zoom des images générées. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Obtient ou définit les formes à rendre. Le nombre par défaut est 0. |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | Spécifie si le lissage (antialiasing) est appliqué aux lignes et courbes ainsi qu'aux bords des zones remplies. |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | Obtient ou définit le type de compression à appliquer lors de l'enregistrement des images générées au format TIFF. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Obtient ou définit le rappel d'avertissement. |

### Voir aussi

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


