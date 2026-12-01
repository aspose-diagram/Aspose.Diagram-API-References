---
title: "Classe DiagramSaveOptions"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.Saving.DiagramSaveOptions. Può essere usata per specificare opzioni aggiuntive durante il salvataggio di un diagramma nel formato Visio VDXVSX."
type: docs
url: /it/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

Può essere utilizzato per specificare opzioni aggiuntive durante il salvataggio di un diagramma nel formato Visio (VDX\VSX).

```csharp
public class DiagramSaveOptions : SaveOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | Inizializza una nuova istanza di questa classe che può essere usata per salvare un diagramma nel formato VDX. |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | Inizializza una nuova istanza di questa classe che può essere usata per salvare un diagramma nei formati VDX o VSX. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | Definisce se è necessario ingrandire la pagina per adattare il contenuto del disegno o meno. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Quando i caratteri nel diagramma sono Unicode e non vengono impostati con il valore di carattere corretto o il carattere non è installato localmente, potrebbero apparire come blocchi in PDF, immagine o XPS. Imposta la proprietà DefaultFont, ad esempio MingLiu o MS Gothic, per visualizzare questi caratteri. |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | Specifica il formato in cui il diagramma renderizzato sarà salvato se viene usato questo oggetto di opzioni di salvataggio. Può essere [`VDX`](../../aspose.diagram/savefileformat/) o [`VSX`](../../aspose.diagram/savefileformat/). |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Ottiene o imposta il callback di avviso. |

## Osservazioni

Al momento fornisce solo la proprietà SaveFormat, ma in futuro verranno aggiunte altre opzioni.

### Vedi anche

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


