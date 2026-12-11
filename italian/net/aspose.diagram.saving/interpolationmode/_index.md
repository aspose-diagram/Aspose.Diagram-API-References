---
title: "Enum InterpolationMode"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Enum Aspose.Diagram.Saving.InterpolationMode. L'enumerazione InterpolationMode specifica l'algoritmo utilizzato quando le immagini vengono scalate o ruotate."
type: docs
url: /it/net/aspose.diagram.saving/interpolationmode/
---
## InterpolationMode enumeration

L'enumerazione InterpolationMode specifica l'algoritmo utilizzato quando le immagini vengono ridimensionate o ruotate.

```csharp
public enum InterpolationMode
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| Invalid | `-1` | Equivalente all'elemento Invalid dell'enumerazione QualityMode. |
| Default | `0` | Specifica la modalità predefinita. |
| Low | `1` | Specifica l'interpolazione a bassa qualità. |
| High | `2` | Specifica l'interpolazione ad alta qualità. |
| Bilinear | `3` | Specifica l'interpolazione bilineare. Non viene eseguito alcun prefiltraggio. Questa modalità non è adatta per ridurre un'immagine al di sotto del 50 percento della sua dimensione originale. |
| Bicubic | `4` | Specifica l'interpolazione bicubica. Non viene eseguito alcun prefiltraggio. Questa modalità non è adatta per ridurre un'immagine al di sotto del 25 percento della sua dimensione originale. |
| NearestNeighbor | `5` | Specifica l'interpolazione nearest-neighbor. |
| HighQualityBilinear | `6` | Specifica l'interpolazione bilineare ad alta qualità. Viene eseguito il prefiltraggio per garantire una riduzione ad alta qualità. |
| HighQualityBicubic | `7` | Specifica l'interpolazione bicubica ad alta qualità. Viene eseguito il prefiltraggio per garantire una riduzione ad alta qualità. Questa modalità produce le immagini trasformate della massima qualità. |

### Vedi anche

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


