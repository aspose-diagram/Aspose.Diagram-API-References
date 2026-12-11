---
title: "Enum OptionsValue"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Aspose.Diagram.OptionsValue enum. Entier non signé optionnel. Options à appliquer à l'ensemble d'enregistrements de données. Les valeurs possibles peuvent être n'importe quelle combinaison d'une ou plusieurs de celles affichées dans le tableau suivant."
type: docs
url: /fr/net/aspose.diagram/optionsvalue/
---
## OptionsValue enumeration

Entier non signé optionnel. Options à appliquer à l'ensemble d'enregistrements de données. Les valeurs possibles peuvent être toute combinaison d'une ou plusieurs de celles présentées dans le tableau suivant.

```csharp
[Flags]
public enum OptionsValue
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| NoExternalDataUI | `1` | Empêche les données de l'ensemble d'enregistrements de données d'être affichées dans la fenêtre Données externes. |
| NoAdvConfig | `4` | Limite le contrôle dont disposent les utilisateurs sur la façon dont l'ensemble d'enregistrements de données est actualisé dans la boîte de dialogue Configurer l'actualisation pour l'ensemble d'enregistrements de données. En particulier, les utilisateurs ne peuvent pas modifier la clé primaire ni spécifier le moment où les données de forme doivent être écrasées ; cependant, ils peuvent définir l'intervalle d'actualisation et modifier la source de données. |
| NoRefreshUI | `2` | Empêche l'ensemble d'enregistrements de données d'être affiché dans la boîte de dialogue Actualiser les données. |
| NoLinkOnPaste | `10` | Ne copie pas les liens forme-données dans le presse-papiers lorsque les formes sont copiées ou coupées. |
| DelayQuery | `8` | N'exécute pas la requête chaîne de commande avant la prochaine actualisation de l'ensemble d'enregistrements de données. |
| Undefined | `FFFFFFFF80000000` | Non défini. |

### Voir aussi

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


