---
title: "Classe SWFSaveOptions"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.Saving.SWFSaveOptions. Consente di specificare opzioni aggiuntive durante il rendering delle pagine del diagramma in SWF."
type: docs
url: /it/net/aspose.diagram.saving/swfsaveoptions/
---
## SWFSaveOptions class

Consente di specificare opzioni aggiuntive durante il rendering delle pagine del diagramma in SWF.

```csharp
public class SWFSaveOptions : SaveOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [SWFSaveOptions](swfsaveoptions/)() | Inizializza una nuova istanza di questa classe che può essere usata per salvare un documento nel formato [`XPS`](../../aspose.diagram/savefileformat/). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Quando i caratteri nel diagramma sono Unicode e non vengono impostati con il valore di carattere corretto o il carattere non è installato localmente, potrebbero apparire come blocchi in PDF, immagine o XPS. Imposta la proprietà DefaultFont, ad esempio MingLiu o MS Gothic, per visualizzare questi caratteri. |
| [PageCount](../../aspose.diagram.saving/swfsaveoptions/pagecount/) { get; set; } | Ottiene o imposta il numero di pagine da renderizzare in XPS. Il valore predefinito è MaxValue, il che significa che verranno renderizzate tutte le pagine del diagramma. |
| [PageIndex](../../aspose.diagram.saving/swfsaveoptions/pageindex/) { get; set; } | Ottiene o imposta l'indice basato su zero della prima pagina da renderizzare. Il valore predefinito è 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/swfsaveoptions/saveforegroundpagesonly/) { get; set; } | Specifica se tutte le pagine verranno salvate come immagine o solo in primo piano. |
| override [SaveFormat](../../aspose.diagram.saving/swfsaveoptions/saveformat/) { get; set; } | Specifica il formato in cui verranno salvate le pagine del diagramma renderizzate se viene utilizzato questo oggetto di opzioni di salvataggio. Può essere solo [`XPS`](../../aspose.diagram/savefileformat/). |
| [ViewerIncluded](../../aspose.diagram.saving/swfsaveoptions/viewerincluded/) { get; set; } | Specifica se il documento SWF generato deve includere o meno il visualizzatore di documenti integrato. Il valore predefinito è `true`. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Ottiene o imposta il callback di avviso. |

### Vedi anche

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


