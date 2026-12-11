---
title: "Enum InterpolationMode"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Saving.InterpolationMode enum. De InterpolationMode‑enumeratie specificeert het algoritme dat wordt gebruikt wanneer afbeeldingen worden geschaald of geroteerd."
type: docs
url: /nl/net/aspose.diagram.saving/interpolationmode/
---
## InterpolationMode enumeration

De InterpolationMode-enumeratie specificeert het algoritme dat wordt gebruikt wanneer afbeeldingen worden geschaald of geroteerd.

```csharp
public enum InterpolationMode
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| Invalid | `-1` | Gelijk aan het Invalid‑element van de QualityMode‑enumeratie. |
| Default | `0` | Specificeert de standaardmodus. |
| Low | `1` | Specificeert interpolatie van lage kwaliteit. |
| High | `2` | Specificeert interpolatie van hoge kwaliteit. |
| Bilinear | `3` | Specificeert bilineaire interpolatie. Er wordt geen voorfiltering uitgevoerd. Deze modus is niet geschikt om een afbeelding te verkleinen tot minder dan 50 procent van de oorspronkelijke grootte. |
| Bicubic | `4` | Specificeert bicubische interpolatie. Er wordt geen voorfiltering uitgevoerd. Deze modus is niet geschikt om een afbeelding te verkleinen tot minder dan 25 procent van de oorspronkelijke grootte. |
| NearestNeighbor | `5` | Specificeert nearest-neighbor interpolatie. |
| HighQualityBilinear | `6` | Specificeert hoogwaardige, bilineaire interpolatie. Voorfiltering wordt uitgevoerd om een hoogwaardige verkleining te garanderen. |
| HighQualityBicubic | `7` | Specificeert hoogwaardige, bicubische interpolatie. Voorfiltering wordt uitgevoerd om een hoogwaardige verkleining te garanderen. Deze modus levert de afbeeldingen van de hoogste kwaliteit op. |

### Zie ook

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


