---
title: "Klass RenderingSaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.RenderingSaveOptions-klass. Detta är en abstrakt basklass för klasser som låter användaren ange ytterligare alternativ när ett diagram sparas i ett specifikt format"
type: docs
url: /sv/net/aspose.diagram.saving/renderingsaveoptions/
---
## RenderingSaveOptions class

Detta är en abstrakt basklass för klasser som tillåter användaren att ange ytterligare alternativ när ett diagram sparas i ett specifikt format.

```csharp
public abstract class RenderingSaveOptions : SaveOptions
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Hämtar eller anger området som formerna kommer att sparas. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Inställning för rendering av Emf‑metafil. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Anger om sidan ska förstoras. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definierar om guideformer ska exporteras eller inte. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definierar om kommentarer ska exporteras. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Hämtar eller anger sidstorleken för de genererade bilderna. Kan vara [`PageSize`](../pagesize/) eller null. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Anger formatet som dokumentet ska sparas i om detta spara-alternativobjekt används. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Hämtar eller anger former som ska renderas. Standardantalet är 0. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

### Se även

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


