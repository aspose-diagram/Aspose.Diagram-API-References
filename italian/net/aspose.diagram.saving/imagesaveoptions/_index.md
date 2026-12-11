---
title: "Classe ImageSaveOptions"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.Saving.ImageSaveOptions. Consente di specificare opzioni aggiuntive durante il rendering delle pagine del diagramma in immagini"
type: docs
url: /it/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

Consente di specificare opzioni aggiuntive durante il rendering delle pagine del diagramma in immagini.

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | Inizializza una nuova istanza di questa classe che può essere utilizzata per salvare le immagini renderizzate nei formati [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) o [`Jpeg`](../../aspose.diagram/savefileformat/). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Ottiene o imposta l'area delle forme che verrà salvata. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | Specifica il livello di qualità da utilizzare durante il compositing. |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | Questo parametro è simile a scala, ma non influisce sulla dimensione dell'immagine generata. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Quando i caratteri nel diagramma sono Unicode e non vengono impostati con il valore di carattere corretto o il carattere non è installato localmente, potrebbero apparire come blocchi in PDF, immagine o XPS. Imposta la proprietà DefaultFont, ad esempio MingLiu o MS Gothic, per visualizzare questi caratteri. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Impostazione per il rendering del metafile Emf. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Specifica se ingrandire la pagina. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definisce se è necessario esportare le forme guida o meno. |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | Definisce se è necessario esportare la pagina nascosta o meno. |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | Ottiene o imposta la luminosità per le immagini generate. |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | Ottiene o imposta la modalità colore per le immagini generate. |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | Ottiene o imposta il contrasto per le immagini generate. |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | Specifica l'algoritmo utilizzato quando le immagini vengono scalate o ruotate. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definisce se è necessario esportare i commenti. |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | Ottiene o imposta un valore che determina la qualità delle immagini JPEG generate. |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | Ottiene o imposta il numero di pagine da renderizzare quando si salva in un file TIFF multipagina. Il valore predefinito è MaxValue, il che significa che verranno renderizzate tutte le pagine del diagramma. |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | Ottiene o imposta l'indice basato su zero della prima pagina da renderizzare. Il valore predefinito è 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Ottiene o imposta la dimensione della pagina per le immagini generate. Può essere [`PageSize`](../pagesize/) o null. |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | Ottiene o imposta un valore che specifica come i pixel vengono spostati durante il rendering. |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | Ottiene o imposta la risoluzione per le immagini generate, in punti per pollice. |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | Specifica se l'area di salvataggio è la stessa del PDF. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | Specifica se tutte le pagine verranno salvate come immagine o solo in primo piano. |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | Specifica il formato in cui le pagine del diagramma renderizzate saranno salvate se viene utilizzato questo oggetto di opzioni di salvataggio. Può essere [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) o [`Jpeg`](../../aspose.diagram/savefileformat/). |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | Ottiene o imposta il fattore di zoom per le immagini generate. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Ottiene o imposta le forme da renderizzare. Il conteggio predefinito è 0. |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | Specifica se la smussatura (antialiasing) è applicata a linee e curve e ai bordi delle aree riempite. |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | Ottiene o imposta il tipo di compressione da applicare quando si salvano le immagini generate nel formato TIFF. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Ottiene o imposta il callback di avviso. |

### Vedi anche

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


