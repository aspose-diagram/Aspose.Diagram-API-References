---
title: "Klass SVGSaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.SVGSaveOptions‑klass. Tillåter att ange ytterligare alternativ när diagramssidor renderas till SVG."
type: docs
url: /sv/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

Tillåter att ange ytterligare alternativ när diagramssidor renderas till SVG.

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | Initierar en ny instans av denna klass som kan användas för att spara ett dokument i [`XPS`](../../aspose.diagram/savefileformat/) formatet. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Hämtar eller anger området som formerna kommer att sparas. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | Den anpassade sökväg(URL) som användaren sparar i den genererade svg‑filen för bilden. Om den inte definieras av användaren används aktuell katalog. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Inställning för rendering av Emf‑metafil. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Anger om sidan ska förstoras. |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | Anger om rektangel‑element ska exporteras som rect‑tagg eller inte. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definierar om guideformer ska exporteras eller inte. |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | Definierar om dolda sidor ska exporteras eller inte. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definierar om kommentarer ska exporteras. |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | Anger om exportskala ska inkluderas i matrisen eller inte. |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | Anger om ett anpassat linjemönster ska sparas. |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | Anger om bilden ska sparas separat. |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | Hämtar eller anger det nollbaserade indexet för sidan som ska renderas. Standardvärdet är 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Hämtar eller anger sidstorleken för de genererade bilderna. Kan vara [`PageSize`](../pagesize/) eller null. |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | Hämtar eller anger ett värde som bestämmer kvaliteten på de genererade bilderna och som endast tillämpas när sidor sparas i `Jpeg`‑formatet. Standardvärdet är 100. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Anger formatet som dokumentet ska sparas i om detta spara-alternativobjekt används. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Hämtar eller anger former som ska renderas. Standardantalet är 0. |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | Om den här egenskapen är sann kommer den genererade svg‑filen att anpassas till visningsporten. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

### Se även

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


