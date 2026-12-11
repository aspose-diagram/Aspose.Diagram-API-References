---
title: "Klass SWFSaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.SWFSaveOptions-klass. Tillåter att ange ytterligare alternativ när diagramssidor renderas till SWF"
type: docs
url: /sv/net/aspose.diagram.saving/swfsaveoptions/
---
## SWFSaveOptions class

Tillåter att ange ytterligare alternativ när diagramssidor renderas till SWF.

```csharp
public class SWFSaveOptions : SaveOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [SWFSaveOptions](swfsaveoptions/)() | Initierar en ny instans av denna klass som kan användas för att spara ett dokument i [`XPS`](../../aspose.diagram/savefileformat/) formatet. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| [PageCount](../../aspose.diagram.saving/swfsaveoptions/pagecount/) { get; set; } | Hämtar eller anger antalet sidor som ska renderas i XPS. Standard är MaxValue vilket betyder att alla diagramssidor kommer att renderas. |
| [PageIndex](../../aspose.diagram.saving/swfsaveoptions/pageindex/) { get; set; } | Hämtar eller anger det nollbaserade indexet för den första sidan som ska renderas. Standard är 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/swfsaveoptions/saveforegroundpagesonly/) { get; set; } | Anger om alla sidor ska sparas som bild eller endast förgrunden. |
| override [SaveFormat](../../aspose.diagram.saving/swfsaveoptions/saveformat/) { get; set; } | Anger formatet som de renderade diagramssidorna ska sparas i om detta spara-alternativobjekt används. Kan endast vara [`XPS`](../../aspose.diagram/savefileformat/). |
| [ViewerIncluded](../../aspose.diagram.saving/swfsaveoptions/viewerincluded/) { get; set; } | Anger om det genererade SWF-dokumentet ska inkludera den integrerade dokumentvisaren eller inte. Standardvärdet är `true`. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

### Se även

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


