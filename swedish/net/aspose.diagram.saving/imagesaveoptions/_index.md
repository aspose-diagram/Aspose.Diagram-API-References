---
title: "Klass ImageSaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.ImageSaveOptions‑klass. Tillåter att ange ytterligare alternativ när diagrammetsidor renderas till bilder"
type: docs
url: /sv/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

Tillåter att ange ytterligare alternativ när diagramssidor renderas till bilder.

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | Initierar en ny instans av denna klass som kan användas för att spara renderade bilder i formatet [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) eller [`Jpeg`](../../aspose.diagram/savefileformat/). |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Hämtar eller anger området som formerna kommer att sparas. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | Anger kvalitetsnivån som ska användas under sammanslagning. |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | Denna parameter liknar skala, men påverkar inte den genererade bildens storlek. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Inställning för rendering av Emf‑metafil. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Anger om sidan ska förstoras. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definierar om guideformer ska exporteras eller inte. |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | Definierar om dolda sidor ska exporteras eller inte. |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | Hämtar eller anger ljusstyrkan för de genererade bilderna. |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | Hämtar eller anger färgläget för de genererade bilderna. |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | Hämtar eller anger kontrasten för de genererade bilderna. |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | Anger algoritmen som används när bilder skalas eller roteras. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definierar om kommentarer ska exporteras. |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | Hämtar eller anger ett värde som bestämmer kvaliteten på de genererade JPEG‑bilderna. |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | Hämtar eller anger antalet sidor som ska renderas när du sparar till en flersidig TIFF‑fil. Standard är MaxValue vilket betyder att alla diagrammets sidor kommer att renderas. |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | Hämtar eller anger det nollbaserade indexet för den första sidan som ska renderas. Standard är 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Hämtar eller anger sidstorleken för de genererade bilderna. Kan vara [`PageSize`](../pagesize/) eller null. |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | Hämtar eller anger ett värde som specificerar hur pixlar förskjuts under rendering. |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | Hämtar eller anger upplösningen för de genererade bilderna, i punkter per tum. |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | Anger om sparningsområdet är samma som PDF. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | Anger om alla sidor ska sparas som bild eller endast förgrunden. |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | Anger formatet som de renderade diagrammetsidorna ska sparas i om detta spara‑alternativobjekt används. Kan vara [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) eller [`Jpeg`](../../aspose.diagram/savefileformat/). |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | Hämtar eller anger zoomfaktorn för de genererade bilderna. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Hämtar eller anger former som ska renderas. Standardantalet är 0. |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | Anger om utjämning (kantutjämning) tillämpas på linjer och kurvor samt kanterna på fyllda områden. |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | Hämtar eller anger komprimeringstypen som ska tillämpas när genererade bilder sparas i TIFF‑format. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

### Se även

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


