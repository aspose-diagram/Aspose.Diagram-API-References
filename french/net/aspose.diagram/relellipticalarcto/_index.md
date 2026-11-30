---
title: "Classe RelEllipticalArcTo"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.RelEllipticalArcTo. Contient des éléments qui spécifient des informations sur un arc elliptique. Les coordonnées sont spécifiées comme coordonnées relatives"
type: docs
url: /fr/net/aspose.diagram/relellipticalarcto/
---
## RelEllipticalArcTo class

Contient des éléments qui spécifient des informations sur un arc elliptique. Les coordonnées sont spécifiées comme coordonnées relatives.

```csharp
public class RelEllipticalArcTo : Coordinate
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [RelEllipticalArcTo](relellipticalarcto/)() | Crée une instance de la classe [`EllipticalArcTo`](../ellipticalarcto/). |

## Propriétés

| Nom | Description |
| --- | --- |
| [A](../../aspose.diagram/relellipticalarcto/a/) { get; set; } | La coordonnée x du point de contrôle de l'arc. Le point de contrôle est idéalement situé à mi-chemin entre les sommets de début et de fin de l'arc. Sinon, l'arc peut s'étendre à une taille extrême afin de passer par le point de contrôle, avec des résultats imprévisibles. |
| [B](../../aspose.diagram/relellipticalarcto/b/) { get; set; } | La coordonnée y du point de contrôle d'un arc. |
| [C](../../aspose.diagram/relellipticalarcto/c/) { get; set; } | L'angle de l'axe majeur d'un arc par rapport à l'axe x de son parent. |
| [D](../../aspose.diagram/relellipticalarcto/d/) { get; set; } | Le rapport de l'axe majeur d'un arc à son axe mineur. Malgré le sens habituel de ces termes, l'axe majeur n'a pas besoin d'être supérieur à l'axe mineur, donc ce rapport n'a pas besoin d'être supérieur à 1. Définir cet élément à une valeur inférieure ou égale à 0 ou supérieure à 1000 peut entraîner des résultats imprévisibles. |
| override [Del](../../aspose.diagram/relellipticalarcto/del/) { get; set; } | Un indicateur indiquant si l'élément a été supprimé localement. Une valeur de 1 indique que l'élément a été supprimé localement. |
| override [IX](../../aspose.diagram/relellipticalarcto/ix/) { get; set; } | L'index basé sur zéro de l'élément au sein de son élément parent. |
| [X](../../aspose.diagram/relellipticalarcto/x/) { get; set; } | La coordonnée x du sommet final d'un arc elliptique. |
| [Y](../../aspose.diagram/relellipticalarcto/y/) { get; set; } | La coordonnée y du sommet final d'un arc elliptique. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.diagram/coordinate/clone/)() | Crée une copie profonde de cette instance. |

### Voir aussi

* class [Coordinate](../coordinate/)
* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


