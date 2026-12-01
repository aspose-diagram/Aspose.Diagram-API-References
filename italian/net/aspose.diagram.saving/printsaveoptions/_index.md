---
title: "Classe PrintSaveOptions"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.Saving.PrintSaveOptions. Consente di specificare opzioni aggiuntive durante la stampa del diagramma."
type: docs
url: /it/net/aspose.diagram.saving/printsaveoptions/
---
## PrintSaveOptions class

Consente di specificare opzioni aggiuntive durante la stampa del diagramma.

```csharp
public class PrintSaveOptions : RenderingSaveOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [PrintSaveOptions](printsaveoptions/)() | Inizializza una nuova istanza di questa classe |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Ottiene o imposta l'area delle forme che verrà salvata. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Quando i caratteri nel diagramma sono Unicode e non vengono impostati con il valore di carattere corretto o il carattere non è installato localmente, potrebbero apparire come blocchi in PDF, immagine o XPS. Imposta la proprietà DefaultFont, ad esempio MingLiu o MS Gothic, per visualizzare questi caratteri. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Impostazione per il rendering del metafile Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Specifica se ingrandire la pagina. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definisce se è necessario esportare le forme guida o meno. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definisce se è necessario esportare i commenti. |
| [PageCount](../../aspose.diagram.saving/printsaveoptions/pagecount/) { get; set; } | Ottiene o imposta il numero di pagine da renderizzare quando si salva in un file multipagina. Il valore predefinito è MaxValue, il che significa che tutte le pagine del diagramma saranno stampate. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Ottiene o imposta la dimensione della pagina per le immagini generate. Può essere [`PageSize`](../pagesize/) o null. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/printsaveoptions/saveforegroundpagesonly/) { get; set; } | Specifica se verranno stampate tutte le pagine o solo il primo piano. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Specifica il formato in cui il documento verrà salvato se viene utilizzato questo oggetto di opzioni di salvataggio. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Ottiene o imposta le forme da renderizzare. Il conteggio predefinito è 0. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Ottiene o imposta il callback di avviso. |

### Vedi anche

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


