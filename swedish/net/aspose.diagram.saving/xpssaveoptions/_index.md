---
title: "Klass XPSSaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.XPSSaveOptions-klass. Tillåter att ange ytterligare alternativ när diagramssidor renderas till XPS"
type: docs
url: /sv/net/aspose.diagram.saving/xpssaveoptions/
---
## XPSSaveOptions class

Tillåter att ange ytterligare alternativ när diagramssidor renderas till XPS.

```csharp
public class XPSSaveOptions : SaveOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [XPSSaveOptions](xpssaveoptions/)() | Initierar en ny instans av denna klass som kan användas för att spara ett dokument i [`XPS`](../../aspose.diagram/savefileformat/) formatet. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| [ExportHiddenPage](../../aspose.diagram.saving/xpssaveoptions/exporthiddenpage/) { get; set; } | Definierar om dolda sidor ska exporteras eller inte. |
| [PageCount](../../aspose.diagram.saving/xpssaveoptions/pagecount/) { get; set; } | Hämtar eller anger antalet sidor som ska renderas i XPS. Standard är MaxValue vilket betyder att alla diagramssidor kommer att renderas. |
| [PageIndex](../../aspose.diagram.saving/xpssaveoptions/pageindex/) { get; set; } | Hämtar eller anger det nollbaserade indexet för den första sidan som ska renderas. Standard är 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xpssaveoptions/saveforegroundpagesonly/) { get; set; } | Anger om alla sidor ska sparas som bild eller endast förgrunden. |
| override [SaveFormat](../../aspose.diagram.saving/xpssaveoptions/saveformat/) { get; set; } | Anger formatet som de renderade diagramssidorna ska sparas i om detta spara-alternativobjekt används. Kan endast vara [`XPS`](../../aspose.diagram/savefileformat/). |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

### Se även

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


