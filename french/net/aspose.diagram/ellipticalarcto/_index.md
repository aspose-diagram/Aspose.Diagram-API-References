---
title: "Class EllipticalArcTo"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.EllipticalArcTo. Contient des éléments qui spécifient des informations sur un arc elliptique"
type: docs
url: /fr/net/aspose.diagram/ellipticalarcto/
---
## EllipticalArcTo class

Contient des éléments qui spécifient des informations sur un arc elliptique.

```csharp
public class EllipticalArcTo : Coordinate
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [EllipticalArcTo](ellipticalarcto/)() | Crée une instance de la classe `EllipticalArcTo`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [A](../../aspose.diagram/ellipticalarcto/a/) { get; set; } | La coordonnée x du point de contrôle de l'arc. Le point de contrôle est idéalement situé à mi-chemin entre les sommets de début et de fin de l'arc. Sinon, l'arc peut s'étendre à une taille extrême afin de passer par le point de contrôle, avec des résultats imprévisibles. |
| [B](../../aspose.diagram/ellipticalarcto/b/) { get; set; } | La coordonnée y du point de contrôle d'un arc. |
| [C](../../aspose.diagram/ellipticalarcto/c/) { get; set; } | L'angle de l'axe majeur d'un arc par rapport à l'axe x de son parent. |
| [D](../../aspose.diagram/ellipticalarcto/d/) { get; set; } | Le rapport de l'axe majeur d'un arc à son axe mineur. Malgré le sens habituel de ces termes, l'axe majeur n'a pas besoin d'être supérieur à l'axe mineur, donc ce rapport n'a pas besoin d'être supérieur à 1. Définir cet élément à une valeur inférieure ou égale à 0 ou supérieure à 1000 peut entraîner des résultats imprévisibles. |
| override [Del](../../aspose.diagram/ellipticalarcto/del/) { get; set; } | Un indicateur indiquant si l'élément a été supprimé localement. Une valeur de 1 indique que l'élément a été supprimé localement. |
| override [IX](../../aspose.diagram/ellipticalarcto/ix/) { get; set; } | L'index basé sur zéro de l'élément au sein de son élément parent. |
| [X](../../aspose.diagram/ellipticalarcto/x/) { get; set; } | La coordonnée x du sommet final d'un arc elliptique. |
| [Y](../../aspose.diagram/ellipticalarcto/y/) { get; set; } | La coordonnée y du sommet final d'un arc elliptique. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.diagram/coordinate/clone/)() | Crée une copie profonde de cette instance. |

### Voir aussi

* class [Coordinate](../coordinate/)
* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


