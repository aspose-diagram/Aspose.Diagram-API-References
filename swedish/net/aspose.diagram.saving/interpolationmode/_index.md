---
title: "Enum InterpolationMode"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Saving.InterpolationMode-enum. InterpolationMode-enumerationen specificerar den algoritm som används när bilder skalas eller roteras."
type: docs
url: /sv/net/aspose.diagram.saving/interpolationmode/
---
## InterpolationMode enumeration

Interpolationslägesenumerationen specificerar den algoritm som används när bilder skalas eller roteras.

```csharp
public enum InterpolationMode
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Invalid | `-1` | Motsvarar elementet Invalid i QualityMode-enumerationen. |
| Default | `0` | Anger standardläge. |
| Low | `1` | Anger interpolering med låg kvalitet. |
| High | `2` | Anger interpolering med hög kvalitet. |
| Bilinear | `3` | Anger bilinjär interpolering. Ingen förfiltrering utförs. Detta läge är inte lämpligt för att minska en bild till under 50 % av dess ursprungliga storlek. |
| Bicubic | `4` | Anger bikubisk interpolering. Ingen förfiltrering utförs. Detta läge är inte lämpligt för att minska en bild till under 25 % av dess ursprungliga storlek. |
| NearestNeighbor | `5` | Anger närmaste granne-interpolering. |
| HighQualityBilinear | `6` | Anger högkvalitativ, bilinjär interpolering. Förfiltrering utförs för att säkerställa högkvalitativ krympning. |
| HighQualityBicubic | `7` | Anger högkvalitativ, bikubisk interpolering. Förfiltrering utförs för att säkerställa högkvalitativ krympning. Detta läge ger de högsta kvaliteten på transformerade bilder. |

### Se även

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


