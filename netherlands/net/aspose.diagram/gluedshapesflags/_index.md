---
title: "Enum GluedShapesFlags"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.GluedShapesFlags enum. Specificeert constanten die aangeven welke vormen moeten worden geretourneerd op basis van de dimensionaliteit en richting van de verbindingspunten die aan een specifieke vorm zijn gehecht die wordt doorgegeven aan de Shape.GluedShapes method"
type: docs
url: /nl/net/aspose.diagram/gluedshapesflags/
---
## GluedShapesFlags enumeration

Specificeert constanten die identificeren welke vormen moeten worden geretourneerd, gebaseerd op de dimensionaliteit en richting van de verbindingspunten die aan een bepaalde vorm zijn vastgelijmd; doorgegeven aan de Shape.GluedShapes-methode.

```csharp
public enum GluedShapesFlags
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| GluedShapesAll1D | `0` | Retourneer ID's van alle 1-D vormen die aan deze vorm zijn gehecht. |
| GluedShapesIncoming1D | `1` | Retourneer ID's van 1-D vormen waarvan de eindpunten aan deze vorm zijn gehecht. |
| GluedShapesOutgoing1D | `2` | Retourneer ID's van 1-D vormen waarvan de beginpunten aan deze vorm zijn gehecht. |
| GluedShapesAll2D | `3` | Retourneer alle 2-D vormen die aan deze vorm zijn gehecht en alle 2-D vormen waaraan deze vorm is gehecht. |
| GluedShapesIncoming2D | `4` | Als het bronobject een 1-D vorm is, retourneer dan ID's van de 2-D vorm waaraan het beginpunt is gehecht. Als het bronobject een 2-D vorm is, retourneer dan ID's van de 2-D vormen die aan deze vorm zijn gehecht. |
| GluedShapesOutgoing2D | `5` | Als het bronobject een 1-D vorm is, retourneer dan ID's van de 2-D vorm waaraan het eindpunt is gehecht. Als het bronobject een 2-D vorm is, retourneer dan ID's van de 2-D vormen waaraan deze vorm is gehecht. |

### Zie ook

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


