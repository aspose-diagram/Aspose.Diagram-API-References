---
title: "Shape.GluedShapes"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Shape-methode. Retourneert een array die de identifiers bevat van de vormen die aan een vorm zijn geplakt"
type: docs
url: /nl/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

Retourneert een array die de identifiers bevat van de vormen die aan een vorm zijn geplakt.

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| flag | GluedShapesFlags | De dimensionaliteit en directionele eigenschappen van de verbindingspunten van de vormen om terug te geven. Zie Opmerkingen voor mogelijke waarden[`GluedShapesFlags`](../../gluedshapesflags/). |
| categoryFilter | String | Filtert de array van geretourneerde vorm-ID's door deze te beperken tot de ID's van vormen die overeenkomen met de opgegeven categoryString. |
| otherShape | Shape | Optioneel: extra vorm waaraan geretourneerde vormen ook moeten worden geplakt, kan [`Shape`](../) of null zijn. |

### Retourwaarde

ID's arrayInt64.

### Zie ook

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


