---
title: "Classe SaveOptions"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.Saving.SaveOptions. Questa è una classe base astratta per le classi che consentono all'utente di specificare opzioni aggiuntive quando si salva un diagramma in un formato specifico"
type: docs
url: /it/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

Questa è una classe base astratta per le classi che consentono all'utente di specificare opzioni aggiuntive durante il salvataggio di un diagramma in un formato particolare.

```csharp
public abstract class SaveOptions
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Quando i caratteri nel diagramma sono Unicode e non vengono impostati con il valore di carattere corretto o il carattere non è installato localmente, potrebbero apparire come blocchi in PDF, immagine o XPS. Imposta la proprietà DefaultFont, ad esempio MingLiu o MS Gothic, per visualizzare questi caratteri. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Specifica il formato in cui il documento verrà salvato se viene utilizzato questo oggetto di opzioni di salvataggio. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Ottiene o imposta il callback di avviso. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | Crea un oggetto di opzioni di salvataggio di una classe adatta al formato di salvataggio specificato. |

## Osservazioni

Un'istanza della classe SaveOptions o di qualsiasi classe derivata viene passata alle overload di stream Save o string Save affinché l'utente possa definire opzioni personalizzate durante il salvataggio di un documento.

### Vedi anche

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


