---
title: "Classe SVGSaveOptions"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.Saving.SVGSaveOptions. Consente di specificare opzioni aggiuntive durante il rendering delle pagine del diagramma in SVG."
type: docs
url: /it/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

Consente di specificare opzioni aggiuntive durante il rendering delle pagine del diagramma in SVG.

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | Inizializza una nuova istanza di questa classe che può essere usata per salvare un documento nel formato [`XPS`](../../aspose.diagram/savefileformat/). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Ottiene o imposta l'area delle forme che verrà salvata. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | Il percorso personalizzato (URL) dell'utente salvato nel file SVG generato per l'immagine. Se non definito dall'utente, verrà utilizzata la directory corrente. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Quando i caratteri nel diagramma sono Unicode e non vengono impostati con il valore di carattere corretto o il carattere non è installato localmente, potrebbero apparire come blocchi in PDF, immagine o XPS. Imposta la proprietà DefaultFont, ad esempio MingLiu o MS Gothic, per visualizzare questi caratteri. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Impostazione per il rendering del metafile Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Specifica se ingrandire la pagina. |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | Definisce se è necessario esportare gli elementi rettangolo come tag rect o meno. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definisce se è necessario esportare le forme guida o meno. |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | Definisce se è necessario esportare la pagina nascosta o meno. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definisce se è necessario esportare i commenti. |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | Definisce se è necessario esportare la scala in una matrice o meno. |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | Definisce se salvare un modello di linea personalizzato. |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | Definisce se salvare l'immagine separatamente. |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | Ottiene o imposta l'indice basato su zero della pagina da renderizzare. Il valore predefinito è 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Ottiene o imposta la dimensione della pagina per le immagini generate. Può essere [`PageSize`](../pagesize/) o null. |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | Ottiene o imposta un valore che determina la qualità delle immagini generate da applicare solo quando si salvano le pagine nel formato `Jpeg`. Il valore predefinito è 100. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Specifica il formato in cui il documento verrà salvato se viene utilizzato questo oggetto di opzioni di salvataggio. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Ottiene o imposta le forme da renderizzare. Il conteggio predefinito è 0. |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | Se questa proprietà è true, l'SVG generato si adatterà alla viewport. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Ottiene o imposta il callback di avviso. |

### Vedi anche

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


