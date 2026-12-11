---
title: "Aufzählung GluedShapesFlags"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.GluedShapesFlags Aufzählung. Gibt Konstanten an, die bestimmen, welche Formen zurückgegeben werden, basierend auf der Dimensionalität und Richtungsabhängigkeit der Verbindungspunkte, die an einer bestimmten Form kleben, die an die Methode Shape.GluedShapes übergeben wird."
type: docs
url: /de/net/aspose.diagram/gluedshapesflags/
---
## GluedShapesFlags enumeration

Gibt Konstanten an, die bestimmen, welche Formen zurückgegeben werden, basierend auf der Dimensionalität und Richtungs­orientierung der Verbindungspunkte, die an einer bestimmten Form befestigt sind; wird an die Methode Shape.GluedShapes übergeben.

```csharp
public enum GluedShapesFlags
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| GluedShapesAll1D | `0` | Gibt IDs aller 1-D Formen zurück, die an dieser Form kleben. |
| GluedShapesIncoming1D | `1` | Gibt IDs von 1-D Formen zurück, deren Endpunkte an dieser Form kleben. |
| GluedShapesOutgoing1D | `2` | Gibt IDs von 1-D Formen zurück, deren Anfangspunkte an dieser Form kleben. |
| GluedShapesAll2D | `3` | Gibt alle 2-D Formen zurück, die an dieser Form kleben, sowie alle 2-D Formen, an die diese Form geklebt ist. |
| GluedShapesIncoming2D | `4` | Wenn das Quellobjekt eine 1-D Form ist, gibt IDs der 2-D Form zurück, an die der Anfangspunkt geklebt ist. Wenn das Quellobjekt eine 2-D Form ist, gibt IDs der 2-D Formen zurück, die an dieser Form kleben. |
| GluedShapesOutgoing2D | `5` | Wenn das Quellobjekt eine 1-D Form ist, gibt IDs der 2-D Form zurück, an die der Endpunkt geklebt ist. Wenn das Quellobjekt eine 2-D Form ist, gibt IDs der 2-D Formen zurück, an die diese Form geklebt ist. |

### Siehe auch

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


