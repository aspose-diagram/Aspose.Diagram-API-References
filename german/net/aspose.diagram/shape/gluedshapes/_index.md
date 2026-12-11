---
title: "Shape.GluedShapes"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Shape-Methode. Gibt ein Array zurück, das die Bezeichner der Formen enthält, die an eine Form geklebt sind"
type: docs
url: /de/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

Gibt ein Array zurück, das die Kennungen der Formen enthält, die an einer Form geklebt sind.

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| flag | GluedShapesFlags | Die Dimensionalität und Richtungsabhängigkeit der Verbindungspunkte der Formen, die zurückgegeben werden. Siehe Anmerkungen für mögliche Werte[`GluedShapesFlags`](../../gluedshapesflags/). |
| categoryFilter | String | Filtert das Array der zurückgegebenen Shape-IDs, indem es auf die IDs von Formen beschränkt wird, die der angegebenen categoryString entsprechen. |
| otherShape | Shape | Optional: zusätzliches Shape, an das zurückgegebene Shapes ebenfalls geklebt sein müssen, kann [`Shape`](../) oder null sein. |

### Rückgabewert

IDs arrayInt64.

### Siehe auch

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


