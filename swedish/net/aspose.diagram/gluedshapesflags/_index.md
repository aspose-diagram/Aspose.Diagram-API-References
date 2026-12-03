---
title: "Enum GluedShapesFlags"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.GluedShapesFlags enum. Anger konstanter som identifierar vilka former som ska returneras baserat på dimensionen och riktningen för anslutningspunkterna som är fästa vid en viss form som skickas till Shape.GluedShapes-metoden"
type: docs
url: /sv/net/aspose.diagram/gluedshapesflags/
---
## GluedShapesFlags enumeration

Anger konstanter som identifierar vilka former som ska returneras, baserat på dimensionen och riktningen för anslutningspunkterna som är fästa vid en viss form; skickas till metoden Shape.GluedShapes.

```csharp
public enum GluedShapesFlags
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| GluedShapesAll1D | `0` | Returnera ID:n för alla 1-D-former som är fästa vid denna form. |
| GluedShapesIncoming1D | `1` | Returnera ID:n för 1-D-former vars ändpunkter är fästa vid denna form. |
| GluedShapesOutgoing1D | `2` | Returnera ID:n för 1-D-former vars startpunkter är fästa vid denna form. |
| GluedShapesAll2D | `3` | Returnera alla 2-D-former som är fästa vid denna form och alla 2-D-former som denna form är fäst vid. |
| GluedShapesIncoming2D | `4` | Om källobjektet är en 1-D-form, returnera ID:n för 2-D-formen som startpunkten är fäst vid. Om källobjektet är en 2-D-form, returnera ID:n för 2-D-former som är fästa vid denna form. |
| GluedShapesOutgoing2D | `5` | Om källobjektet är en 1-D-form, returnera ID:n för 2-D-formen som ändpunkten är fäst vid. Om källobjektet är en 2-D-form, returnera ID:n för 2-D-former som denna form är fäst vid. |

### Se även

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


