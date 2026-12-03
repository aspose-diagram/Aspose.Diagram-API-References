---
title: "Klass PdfSaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.PdfSaveOptions-klass. Tillåter att ange ytterligare alternativ när diagramssidor renderas till PDF"
type: docs
url: /sv/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

Tillåter att ange ytterligare alternativ när diagramssidor renderas till PDF.

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | Initierar en ny instans av denna klass som kan användas för att spara ett dokument i [`Pdf`](../../aspose.diagram/savefileformat/) formatet. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Hämtar eller anger området som formerna kommer att sparas. |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | Hämtar och anger [`PdfBookmarkEntry`](../pdfbookmarkentry/) objektet. |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | Önskad kompatibilitetsnivå för genererat PDF-dokument. Standard är Pdf15. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | Hämtar eller anger detaljer för digital signatur. Om den inte anges kommer ingen signering att utföras. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Inställning för rendering av Emf‑metafil. |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | Hämtar eller anger detaljer för kryptering. Om den inte anges kommer ingen kryptering att utföras. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Anger om sidan ska förstoras. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definierar om guideformer ska exporteras eller inte. |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | Definierar om dolda sidor ska exporteras eller inte. |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | Hämtar eller anger den horisontella upplösningen för genererade bilder, i punkter per tum. Gäller för bildgenereringsmetoden förutom Emf-formatbilder. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definierar om kommentarer ska exporteras. |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | Anger kvaliteten på JPEG-kompression för bilder (om JPEG-kompression används). Standard är 95. |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | Hämtar eller anger antalet sidor som ska renderas i PDF. Standard är MaxValue vilket betyder att alla diagramssidor kommer att renderas. |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | Hämtar eller anger det nollbaserade indexet för den första sidan som ska renderas. Standard är 0. |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | Styr/indikera framsteg för sidsparningsprocessen. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Hämtar eller anger sidstorleken för de genererade bilderna. Kan vara [`PageSize`](../pagesize/) eller null. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | Anger om alla sidor ska sparas som bild eller endast förgrunden. |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | Anger formatet som de renderade diagrammetsidorna ska sparas i om detta spara‑alternativobjekt används. Kan endast vara [`PDF`](../../aspose.diagram/savefileformat/). |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Hämtar eller anger former som ska renderas. Standardantalet är 0. |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | Definierar om diagrammet ska delas upp i flera sidor enligt sidinställningarna. |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | Anger komprimeringstyp som ska användas för alla innehållsströmmar förutom bilder. Standard är Flate. |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | Hämtar eller anger den vertikala upplösningen för genererade bilder, i punkter per tum. Gäller för bildgenereringsmetoden förutom Emf‑formatbilder. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

### Se även

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


