---
title: "Shape.GluedShapes"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Metodo Shape. Restituisce un array che contiene gli identificatori delle forme incollate a una forma"
type: docs
url: /it/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

Restituisce un array che contiene gli identificatori delle forme incollate a una forma.

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| flag | GluedShapesFlags | La dimensionalità e la direzionalità dei punti di connessione delle forme da restituire. Vedi Osservazioni per i valori[`GluedShapesFlags`](../../gluedshapesflags/). |
| categoryFilter | String | Filtra l'array degli ID delle forme restituite limitandolo agli ID delle forme che corrispondono alla stringa di categoria specificata. |
| otherShape | Shape | Opzionale: forma aggiuntiva a cui le forme restituite devono anche essere incollate, può essere [`Shape`](../) o null. |

### Valore di ritorno

ID arrayInt64.

### Vedi anche

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


