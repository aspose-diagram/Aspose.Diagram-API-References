---
title: "Shape.GluedShapes"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Méthode Shape. Retourne un tableau qui contient les identifiants des formes collées à une forme"
type: docs
url: /fr/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

Renvoie un tableau contenant les identifiants des formes collées à une forme.

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| flag | GluedShapesFlags | La dimensionalité et la directionnalité des points de connexion des formes à retourner. Voir Remarques pour les valeurs possibles[`GluedShapesFlags`](../../gluedshapesflags/). |
| categoryFilter | Chaîne | Filtre le tableau des ID de formes retournés en le limitant aux ID des formes qui correspondent à la chaîne de catégorie spécifiée. |
| otherShape | Shape | Optionnel : forme supplémentaire à laquelle les formes retournées doivent également être collées, peut être [`Shape`](../) ou null. |

### Valeur de retour

IDs arrayInt64.

### Voir aussi

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


