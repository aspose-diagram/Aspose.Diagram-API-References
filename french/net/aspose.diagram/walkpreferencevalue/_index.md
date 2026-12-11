---
title: "Enum WalkPreferenceValue"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Aspose.Diagram.WalkPreferenceValue enum. Spécifie si une extrémité d'une forme 1D se déplace vers un point de connexion horizontal ou vertical sur la forme à laquelle elle est collée à l'aide de colle dynamique lorsque la forme est déplacée vers une position ambiguë"
type: docs
url: /fr/net/aspose.diagram/walkpreferencevalue/
---
## WalkPreferenceValue enumeration

Spécifie si une extrémité d'une forme 1-D se déplace vers un point de connexion horizontal ou vertical sur la forme à laquelle elle est collée, en utilisant la colle dynamique, lorsque la forme est déplacée vers une position ambiguë.

```csharp
public enum WalkPreferenceValue
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| SideToSideConnections | `0` | Par défaut. Les deux extrémités de la forme 1-D se déplacent vers des points de connexion horizontaux (connexions latérales). |
| TopToSideOrBottomToSideConnections | `1` | Le point de départ de la forme 1-D se déplace vers un point de connexion vertical, et le point d'arrivée se déplace vers un point de connexion horizontal (connexions haut-vers-côté ou bas-vers-côté). |
| SideToTopOrSideToBottomConnections | `2` | Le point de départ de la forme 1-D se déplace vers un point de connexion horizontal, et le point d'arrivée se déplace vers un point de connexion vertical (connexions côté-vers-haut ou côté-vers-bas). |
| TopToBottomConnections | `3` | Les deux extrémités de la forme 1-D se déplacent vers des points de connexion verticaux (connexions haut-vers-bas). |
| Undefined | `-2147483648` | Non défini. |

### Voir aussi

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


