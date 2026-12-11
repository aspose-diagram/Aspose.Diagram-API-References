---
title: "Klass HTMLSaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.HTMLSaveOptions-klass. Tillåter att ange ytterligare alternativ när diagramssidor renderas till HTML"
type: docs
url: /sv/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

Tillåter att ange ytterligare alternativ när diagramssidor renderas till HTML.

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | Initierar en ny instans av denna klass som kan användas för att spara ett dokument i [`HTML`](../../aspose.diagram/savefileformat/) formatet. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Hämtar eller anger området som formerna kommer att sparas. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Inställning för rendering av Emf‑metafil. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Anger om sidan ska förstoras. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definierar om guideformer ska exporteras eller inte. |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | Definierar om dolda sidor ska exporteras eller inte. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definierar om kommentarer ska exporteras. |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | Hämtar eller anger antalet sidor som ska renderas i HTML. Standard är MaxValue vilket betyder att alla diagramssidor kommer att renderas. |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | Hämtar eller anger det nollbaserade indexet för den första sidan som ska renderas. Standard är 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Hämtar eller anger sidstorleken för de genererade bilderna. Kan vara [`PageSize`](../pagesize/) eller null. |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | Hämtar eller anger upplösningen för den genererade html, i punkter per tum. |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | Indikerar om html ska sparas som en enda fil. Standardvärdet är falskt. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | Anger om alla sidor ska sparas som bild eller endast förgrunden. |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | Anger det format i vilket de renderade diagrammetsidorna kommer att sparas om detta spara‑alternativ‑objekt används. Kan endast vara [`HTML`](../../aspose.diagram/savefileformat/). |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | Definierar om titeln ska exporteras eller inte. |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | Anger om sparningsverktygsfältet ska visas. Standardvärdet är true. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Hämtar eller anger former som ska renderas. Standardantalet är 0. |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | Hämtar eller anger IStreamProvider för export av objekt. |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | Hämtar eller anger diagrammets titel som ska renderas i HTML. Om Title är null används Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) som titel. Om Diagram.DocumentProperties.Title är null eller tomt används diagramfilens namn som titel. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

### Se även

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


