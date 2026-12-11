---
title: "Klass DiagramSaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.DiagramSaveOptions-klass. Kan användas för att ange ytterligare alternativ när ett diagram sparas i Visio VDXVSX-format."
type: docs
url: /sv/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

Kan användas för att ange ytterligare alternativ när ett diagram sparas i Visio (VDX\VSX)-format.

```csharp
public class DiagramSaveOptions : SaveOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | Initierar en ny instans av denna klass som kan användas för att spara ett diagram i VDX-formatet. |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | Initierar en ny instans av denna klass som kan användas för att spara ett diagram i VDX- eller VSX-formatet. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | Definierar om sidan behöver förstoras för att passa ritningsinnehållet eller inte. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | Anger det format i vilket det renderade diagrammet kommer att sparas om detta spara-alternativ-objekt används. Kan vara [`VDX`](../../aspose.diagram/savefileformat/) eller [`VSX`](../../aspose.diagram/savefileformat/). |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

## Anmärkningar

För närvarande tillhandahåller den endast egenskapen SaveFormat, men i framtiden kommer andra alternativ att läggas till.

### Se även

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


