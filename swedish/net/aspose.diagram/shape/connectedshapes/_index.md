---
title: "Shape.ConnectedShapes"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Shape-metod. Returnerar en array som innehåller identifierarna ID för formerna som är anslutna till formen"
type: docs
url: /sv/net/aspose.diagram/shape/connectedshapes/
---
## Shape.ConnectedShapes method

Returnerar en array som innehåller identifierarna (ID:n) för de former som är anslutna till formen.

```csharp
public long[] ConnectedShapes(ConnectedShapesFlags flag, string categoryFilter)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| flag | ConnectedShapesFlags | Filtrerar arrayen av returnerade form-ID:n efter anslutningarnas riktning. Se Remarks för möjliga värden[`ConnectedShapesFlags`](../../connectedshapesflags/). |
| categoryFilter | Sträng | Filtrerar arrayen av returnerade form-ID:n genom att begränsa den till ID:n för former som matchar den angivna categoryString. |

### Returvärde

ID:n arrayInt64.

### Se även

* enum [ConnectedShapesFlags](../../connectedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


