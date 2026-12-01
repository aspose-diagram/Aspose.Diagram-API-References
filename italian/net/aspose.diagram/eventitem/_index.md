---
title: "Classe EventItem"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.EventItem. Incapsula un codice evento. Un elemento EventItem può attivare due tipi di azioni: può eseguire un add-on o può inviare una notifica dell'evento al programma chiamante"
type: docs
url: /it/net/aspose.diagram/eventitem/
---
## EventItem class

Incapsula un codice evento. Un elemento EventItem può attivare due tipi di azioni: può eseguire un add-on o può inviare una notifica dell'evento al programma chiamante.

```csharp
public class EventItem
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [EventItem](eventitem/)() | Costruttore. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Action](../../aspose.diagram/eventitem/action/) { get; set; } | Specifica il codice azione dell'elemento EventItem padre. Perché un elemento EventItem venga salvato in un file DatadiagramML, deve essere persistente. Attualmente, l'unico codice azione valido che un evento persistente può avere è 1 (ONEVENT_ACT_RUNADDON). |
| [Enabled](../../aspose.diagram/eventitem/enabled/) { get; set; } | Rappresenta un flag che indica se l'evento è abilitato o disabilitato. |
| [EventCode](../../aspose.diagram/eventitem/eventcode/) { get; set; } | Un codice che indica l'evento che attiva l'add-on. Per ulteriori informazioni sui codici evento, vedere Codici Evento nella Microsoft Visio 2007 Automation Reference. |
| [ID](../../aspose.diagram/eventitem/id/) { get; set; } | L'ID dell'evento. |
| [Target](../../aspose.diagram/eventitem/target/) { get; set; } | Specifica il target di un evento. |
| [TargetArgs](../../aspose.diagram/eventitem/targetargs/) { get; set; } | Specifica una stringa contenente argomenti da inviare al target di un evento. |

### Vedi anche

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


