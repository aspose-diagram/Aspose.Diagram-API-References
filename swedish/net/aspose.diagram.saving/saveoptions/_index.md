---
title: "Klass SaveOptions"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.SaveOptions-klass. Detta är en abstrakt basklass för klasser som låter användaren ange ytterligare alternativ när ett diagram sparas i ett specifikt format"
type: docs
url: /sv/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

Detta är en abstrakt basklass för klasser som tillåter användaren att ange ytterligare alternativ när ett diagram sparas i ett specifikt format.

```csharp
public abstract class SaveOptions
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | När tecken i diagrammet är Unicode och inte har rätt teckensnittsvärde eller teckensnittet inte är installerat lokalt, kan de visas som block i pdf, bild eller XPS. Ange DefaultFont, till exempel MingLiu eller MS Gothic, för att visa dessa tecken. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Anger formatet som dokumentet ska sparas i om detta spara-alternativobjekt används. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Hämtar eller anger varnings‑callback. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | Skapar ett spara-alternativobjekt av en klass som är lämplig för det angivna sparformatet. |

## Anmärkningar

En instans av klassen SaveOptions eller någon avledda klass skickas till ström‑Save‑ eller sträng‑Save‑överladdningarna så att användaren kan definiera anpassade alternativ när ett dokument sparas.

### Se även

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


