---
title: "Énumération InterpolationMode"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Énumération Aspose.Diagram.Saving.InterpolationMode. L'énumération InterpolationMode spécifie l'algorithme utilisé lorsque les images sont redimensionnées ou pivotées."
type: docs
url: /fr/net/aspose.diagram.saving/interpolationmode/
---
## InterpolationMode enumeration

L'énumération InterpolationMode spécifie l'algorithme utilisé lorsque les images sont redimensionnées ou pivotées.

```csharp
public enum InterpolationMode
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| Invalid | `-1` | Équivalent à l'élément Invalid de l'énumération QualityMode. |
| Default | `0` | Spécifie le mode par défaut. |
| Low | `1` | Spécifie une interpolation de basse qualité. |
| High | `2` | Spécifie une interpolation de haute qualité. |
| Bilinear | `3` | Spécifie une interpolation bilinéaire. Aucun préfiltrage n'est effectué. Ce mode n'est pas adapté pour réduire une image à moins de 50 % de sa taille originale. |
| Bicubic | `4` | Spécifie une interpolation bicubique. Aucun préfiltrage n'est effectué. Ce mode n'est pas adapté pour réduire une image à moins de 25 % de sa taille originale. |
| NearestNeighbor | `5` | Spécifie une interpolation du plus proche voisin. |
| HighQualityBilinear | `6` | Spécifie une interpolation bilinéaire de haute qualité. Un préfiltrage est effectué pour garantir une réduction de haute qualité. |
| HighQualityBicubic | `7` | Spécifie une interpolation bicubique de haute qualité. Un préfiltrage est effectué pour garantir une réduction de haute qualité. Ce mode produit les images transformées de la plus haute qualité. |

### Voir aussi

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


