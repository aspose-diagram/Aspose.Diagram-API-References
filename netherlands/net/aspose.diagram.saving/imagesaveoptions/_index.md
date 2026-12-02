---
title: "Klasse ImageSaveOptions"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Saving.ImageSaveOptions‑klasse. Stelt u in staat extra opties op te geven bij het renderen van diagrampagina's naar afbeeldingen"
type: docs
url: /nl/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

Staat toe om extra opties te specificeren bij het renderen van diagrampagina's naar afbeeldingen.

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | Initialiseert een nieuw exemplaar van deze klasse dat kan worden gebruikt om gerenderde afbeeldingen op te slaan in het [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) of [`Jpeg`](../../aspose.diagram/savefileformat/) formaat. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Haalt het gebied van de vormen op of stelt dit in dat zal worden opgeslagen. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | Specificeert het kwaliteitsniveau dat tijdens compositing moet worden gebruikt. |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | Deze parameter is vergelijkbaar met schaal, maar beïnvloedt niet de grootte van de gegenereerde afbeelding. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wanneer tekens in het diagram Unicode zijn en niet met de juiste lettertypewaarde zijn ingesteld of het lettertype niet lokaal is geïnstalleerd, kunnen ze als blok verschijnen in pdf, afbeelding of XPS. Stel het DefaultFont in, zoals MingLiu of MS Gothic, om deze tekens weer te geven. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Instelling voor het renderen van Emf-metabestand. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Specificeert of de pagina moet worden vergroot. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definieert of de gidsvormen geëxporteerd moeten worden of niet. |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | Definieert of de verborgen pagina geëxporteerd moet worden of niet. |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | Haalt op of stelt de helderheid in voor de gegenereerde afbeeldingen. |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | Haalt op of stelt de kleermodus in voor de gegenereerde afbeeldingen. |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | Haalt op of stelt het contrast in voor de gegenereerde afbeeldingen. |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | Specificeert het algoritme dat wordt gebruikt wanneer afbeeldingen worden geschaald of geroteerd. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definieert of de opmerkingen geëxporteerd moeten worden. |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | Haalt op of stelt een waarde in die de kwaliteit van de gegenereerde JPEG‑afbeeldingen bepaalt. |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | Haalt op of stelt het aantal pagina's in dat moet worden gerenderd bij het opslaan naar een meerpagina‑TIFF‑bestand. Standaard is MaxValue, wat betekent dat alle pagina's van het diagram worden gerenderd. |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | Haalt de 0-gebaseerde index van de eerste te renderen pagina op of stelt deze in. Standaard is 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Haalt de paginagrootte voor de gegenereerde afbeeldingen op of stelt deze in. Kan [`PageSize`](../pagesize/) zijn of null. |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | Haalt op of stelt een waarde in die aangeeft hoe pixels worden verschoven tijdens het renderen. |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | Haalt op of stelt de resolutie in voor de gegenereerde afbeeldingen, in dots per inch. |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | Specificeert of het opslaangebied hetzelfde is als pdf. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | Specificeert of alle pagina's worden opgeslagen als afbeelding of alleen de voorgrond. |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | Specificeert het formaat waarin de gerenderde diagrampagina's worden opgeslagen als dit opslaanopties‑object wordt gebruikt. Kan [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) of [`Jpeg`](../../aspose.diagram/savefileformat/) zijn. |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | Haalt op of stelt de zoomfactor in voor de gegenereerde afbeeldingen. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Haalt op of stelt vormen in die moeten worden gerenderd. Standaard aantal is 0. |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | Specificeert of gladstrijken (antialiasing) wordt toegepast op lijnen en curven en de randen van gevulde gebieden. |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | Haalt op of stelt het type compressie in dat moet worden toegepast bij het opslaan van gegenereerde afbeeldingen in het TIFF‑formaat. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Haalt op of stelt de waarschuwingscallback in. |

### Zie ook

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


