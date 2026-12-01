---
title: "Classe XAMLSaveOptions"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.Saving.XAMLSaveOptions. Consente di specificare opzioni aggiuntive durante il rendering delle pagine del diagramma in XAML"
type: docs
url: /it/net/aspose.diagram.saving/xamlsaveoptions/
---
## XAMLSaveOptions class

Consente di specificare opzioni aggiuntive durante il rendering delle pagine del diagramma in XAML.

```csharp
public class XAMLSaveOptions : SaveOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [XAMLSaveOptions](xamlsaveoptions/)() | Inizializza una nuova istanza di questa classe che può essere utilizzata per salvare un documento nel formato [`XAML`](../../aspose.diagram/savefileformat/). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Quando i caratteri nel diagramma sono Unicode e non vengono impostati con il valore di carattere corretto o il carattere non è installato localmente, potrebbero apparire come blocchi in PDF, immagine o XPS. Imposta la proprietà DefaultFont, ad esempio MingLiu o MS Gothic, per visualizzare questi caratteri. |
| [PageCount](../../aspose.diagram.saving/xamlsaveoptions/pagecount/) { get; set; } | Ottiene o imposta il numero di pagine da renderizzare in XAML. Il valore predefinito è MaxValue, il che significa che verranno renderizzate tutte le pagine del diagramma. |
| [PageIndex](../../aspose.diagram.saving/xamlsaveoptions/pageindex/) { get; set; } | Ottiene o imposta l'indice basato su zero della prima pagina da renderizzare. Il valore predefinito è 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xamlsaveoptions/saveforegroundpagesonly/) { get; set; } | Specifica se tutte le pagine verranno salvate come immagine o solo in primo piano. |
| override [SaveFormat](../../aspose.diagram.saving/xamlsaveoptions/saveformat/) { get; set; } | Specifica il formato in cui le pagine del diagramma renderizzate saranno salvate se viene utilizzato questo oggetto di opzioni di salvataggio. Può essere solo [`XAML`](../../aspose.diagram/savefileformat/). |
| [StreamProvider](../../aspose.diagram.saving/xamlsaveoptions/streamprovider/) { get; set; } | Ottiene o imposta l'IStreamProvider per l'esportazione degli oggetti. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Ottiene o imposta il callback di avviso. |

### Vedi anche

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


