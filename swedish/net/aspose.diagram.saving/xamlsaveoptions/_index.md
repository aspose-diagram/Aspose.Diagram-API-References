---
title: "Klass XAMLSaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.XAMLSaveOptions-klass. Tillåter att ange ytterligare alternativ när diagramssidor renderas till XAML"
type: docs
url: /sv/net/aspose.diagram.saving/xamlsaveoptions/
---
## XAMLSaveOptions class

Tillåter att ange ytterligare alternativ när diagramssidor renderas till XAML.

```csharp
public class XAMLSaveOptions : SaveOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [XAMLSaveOptions](xamlsaveoptions/)() | Initierar en ny instans av denna klass som kan användas för att spara ett dokument i [`XAML`](../../aspose.diagram/savefileformat/) formatet. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| [PageCount](../../aspose.diagram.saving/xamlsaveoptions/pagecount/) { get; set; } | Hämtar eller anger antalet sidor som ska renderas i XAML. Standard är MaxValue vilket betyder att alla diagramssidor kommer att renderas. |
| [PageIndex](../../aspose.diagram.saving/xamlsaveoptions/pageindex/) { get; set; } | Hämtar eller anger det nollbaserade indexet för den första sidan som ska renderas. Standard är 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xamlsaveoptions/saveforegroundpagesonly/) { get; set; } | Anger om alla sidor ska sparas som bild eller endast förgrunden. |
| override [SaveFormat](../../aspose.diagram.saving/xamlsaveoptions/saveformat/) { get; set; } | Anger formatet som de renderade diagramssidorna ska sparas i om detta sparalternativ-objekt används. Kan endast vara [`XAML`](../../aspose.diagram/savefileformat/). |
| [StreamProvider](../../aspose.diagram.saving/xamlsaveoptions/streamprovider/) { get; set; } | Hämtar eller anger IStreamProvider för export av objekt. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

### Se även

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


