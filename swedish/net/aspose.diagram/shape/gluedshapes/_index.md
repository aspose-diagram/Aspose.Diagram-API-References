---
title: "Shape.GluedShapes"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Shape-metod. Returnerar en array som innehåller identifierarna för formerna som är fastklistrade till en form"
type: docs
url: /sv/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

Returnerar en array som innehåller identifierarna för de former som är limmade på en form.

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| flag | GluedShapesFlags | Dimensionaliteten och riktningen för anslutningspunkterna för formerna som ska returneras. Se anmärkningar för möjliga värden[`GluedShapesFlags`](../../gluedshapesflags/). |
| categoryFilter | Sträng | Filtrerar arrayen av returnerade form-ID:n genom att begränsa den till ID:n för former som matchar den angivna categoryString. |
| otherShape | Shape | Valfritt: ytterligare form som de returnerade formerna också måste vara fastklistrade till, kan vara [`Shape`](../) eller null. |

### Returvärde

ID:n arrayInt64.

### Se även

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


