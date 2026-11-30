---
title: "Classe DataRecordSet"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.DataRecordSet. Stocke les formats, rafraîchit et expose les données interrogées depuis une base de données dans Microsoft Visio"
type: docs
url: /fr/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Stocke, formate, actualise et expose les données interrogées depuis une base de données dans Microsoft Visio.

```csharp
public class DataRecordSet
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [DataRecordSet](datarecordset/)() | Constructeur. |

## Propriétés

| Nom | Description |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | Contient du XML conforme au schéma XML classique ADO pour un jeu d'enregistrements ADO et qui décrit les données du jeu d'enregistrements. |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | Définit une règle qui compare une colonne de l'élément DataRecordset parent avec un élément de données de forme provenant de la dernière action de liaison automatique réussie effectuée dans l'interface utilisateur. |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Une valeur de somme de contrôle, générée par Visio, et basée sur les propriétés du jeu d'enregistrements. Définissez cet attribut sur 0 ; Visio recalcule cette valeur à l'exécution. |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | La chaîne de commande utilisée pour interroger les données de la source de données. |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | L'ID de connexion pour l'objet DataConnection associé. N'existe pas pour les sources de données XML. |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | Contient tous les éléments DataColumn d'un jeu d'enregistrements. |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | L'ID du jeu d'enregistrements, unique dans le document. |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | Le nom d'affichage (ou « convivial ») du jeu d'enregistrements. |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | L'ID de ligne Visio suivant disponible. |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | Options à appliquer au jeu d'enregistrements. Les valeurs possibles peuvent être n'importe quelle combinaison d'une ou plusieurs de celles affichées dans le tableau suivant. |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | Identifie une ou plusieurs colonnes de clé primaire dans le jeu d'enregistrements. |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | Indique une ligne du jeu d'enregistrements liée à une forme qui est en conflit après le rafraîchissement du jeu d'enregistrements. RowID - Indique une ligne du jeu d'enregistrements liée à une forme qui est en conflit après le rafraîchissement du jeu d'enregistrements. ShapeID - ID de la forme impliquée dans le conflit. PageID - ID de la page de la forme impliquée dans le conflit. |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Fréquence (en minutes) à laquelle Visio rafraîchit automatiquement le jeu d'enregistrements. Cette valeur doit être supérieure ou égale à 1. |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | Indique si l'interface utilisateur de réconciliation des données doit être désactivée. Vrai (1) pour désactiver l'interface utilisateur (UI). Faux (0) pour activer l'UI. |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | Indique s'il faut écraser les modifications utilisateur des éléments de données de forme dans les formes liées aux données lorsque le jeu d'enregistrements est rafraîchi. |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | Définit comment les liens forme-données sont traités lorsque les formes sont copiées ou coupées. 1 pour remplacer les liens existants dans la forme cible. 0 pour conserver les liens existants dans la forme cible. Si cet attribut est absent, Visio demande à l'utilisateur s'il faut remplacer les liens lors de la copie ou de la coupe. |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | Mappe une ligne du jeu d'enregistrements à une forme. RowID - ID de la ligne, unique dans le jeu d'enregistrements. ShapeID - ID de la forme liée aux données dans la ligne du jeu d'enregistrements identifiée par RowID. PageID - ID de la page de la forme liée aux données dans la ligne du jeu d'enregistrements identifiée par RowID. |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | Indique s'il faut utiliser l'ordre des lignes du jeu d'enregistrements comme clé primaire. Vrai (1) si les ID de ligne sont déterminés par l'ordre des lignes. Faux (0) si les ID de ligne sont déterminés par les valeurs des colonnes de clé primaire du jeu d'enregistrements. |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | La date et l'heure auxquelles l'ensemble d'enregistrements de données a été rafraîchi pour la dernière fois. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | Exécute la chaîne de requête associée au DataRecordset connecté (non basé sur XML) et met à jour les formes liées avec les nouvelles données provenant de la source de données renvoyée par la requête. |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | Exécute la chaîne de requête associée au DataRecordset connecté (non basé sur XML) et met à jour les formes liées avec les nouvelles données provenant de la source de données renvoyée par la requête. |

### Voir aussi

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


