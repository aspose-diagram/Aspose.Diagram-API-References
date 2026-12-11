---
title: "Classe EventItem"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.EventItem. Encapsule un code d'événement. Un élément EventItem peut déclencher deux types d'actions : il peut exécuter un module complémentaire ou envoyer une notification de l'événement au programme appelant"
type: docs
url: /fr/net/aspose.diagram/eventitem/
---
## EventItem class

Encapsule un code d'événement. Un élément EventItem peut déclencher deux types d'actions : il peut exécuter un module complémentaire, ou il peut envoyer une notification de l'événement au programme appelant.

```csharp
public class EventItem
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [EventItem](eventitem/)() | Constructeur. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Action](../../aspose.diagram/eventitem/action/) { get; set; } | Spécifie le code d'action de l'élément EventItem parent. Pour qu'un élément EventItem soit enregistré dans un fichier DatadiagramML, il doit être persistant. Actuellement, le seul code d'action valide qu'un événement persistant peut avoir est 1 (ONEVENT_ACT_RUNADDON). |
| [Enabled](../../aspose.diagram/eventitem/enabled/) { get; set; } | Représente un indicateur indiquant si l'événement est activé ou désactivé. |
| [EventCode](../../aspose.diagram/eventitem/eventcode/) { get; set; } | Un code indiquant l'événement qui déclenche le module complémentaire. Pour plus d'informations sur les codes d'événement, voir Codes d'événement dans la Référence d'automatisation Microsoft Visio 2007. |
| [ID](../../aspose.diagram/eventitem/id/) { get; set; } | L'ID de l'événement. |
| [Target](../../aspose.diagram/eventitem/target/) { get; set; } | Spécifie la cible d'un événement. |
| [TargetArgs](../../aspose.diagram/eventitem/targetargs/) { get; set; } | Spécifie une chaîne contenant les arguments à envoyer à la cible d'un événement. |

### Voir aussi

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


