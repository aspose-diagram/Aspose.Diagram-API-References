---
title: "Enum GluedShapesFlags"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Aspose.Diagram.GluedShapesFlags enum. Spécifie les constantes qui identifient quelles formes retourner en fonction de la dimensionalité et de la directionnalité des points de connexion collés à une forme particulière passée à la méthode Shape.GluedShapes."
type: docs
url: /fr/net/aspose.diagram/gluedshapesflags/
---
## GluedShapesFlags enumeration

Spécifie les constantes qui identifient quelles formes retourner, en fonction de la dimensionnalité et de la directionnalité des points de connexion collés à une forme particulière ; transmis à la méthode Shape.GluedShapes.

```csharp
public enum GluedShapesFlags
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| GluedShapesAll1D | `0` | Retourne les ID de toutes les formes 1-D qui sont collées à cette forme. |
| GluedShapesIncoming1D | `1` | Retourne les ID des formes 1-D dont les points d'extrémité sont collés à cette forme. |
| GluedShapesOutgoing1D | `2` | Retourne les ID des formes 1-D dont les points de départ sont collés à cette forme. |
| GluedShapesAll2D | `3` | Retourne toutes les formes 2-D qui sont collées à cette forme ainsi que toutes les formes 2-D auxquelles cette forme est collée. |
| GluedShapesIncoming2D | `4` | Si l'objet source est une forme 1-D, retourne les ID de la forme 2-D à laquelle le point de départ est collé. Si l'objet source est une forme 2-D, retourne les ID des formes 2-D qui sont collées à cette forme. |
| GluedShapesOutgoing2D | `5` | Si l'objet source est une forme 1-D, retourne les ID de la forme 2-D à laquelle le point d'extrémité est collé. Si l'objet source est une forme 2-D, retourne les ID des formes 2-D auxquelles cette forme est collée. |

### Voir aussi

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


