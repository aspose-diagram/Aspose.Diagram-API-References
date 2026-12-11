---
title: "Klasse ImageSaveOptions"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Klasse Aspose.Diagram.Saving.ImageSaveOptions. Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten zu Bildern"
type: docs
url: /de/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten zu Bildern.

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | Initialisiert eine neue Instanz dieser Klasse, die zum Speichern gerenderter Bilder im [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) oder [`Jpeg`](../../aspose.diagram/savefileformat/) Format verwendet werden kann. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Liest oder setzt den Bereich, in dem die Formen gespeichert werden. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | Gibt die Qualitätsstufe an, die beim Compositing verwendet wird. |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | Dieser Parameter ist ähnlich wie scale, wirkt sich jedoch nicht auf die Größe des erzeugten Bildes aus. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wenn Zeichen im Diagramm Unicode sind und nicht mit dem korrekten Schriftwert gesetzt werden oder die Schriftart nicht lokal installiert ist, können sie als Block in PDF, Bild oder XPS erscheinen. Setzen Sie die DefaultFont, z. B. MingLiu oder MS Gothic, um diese Zeichen anzuzeigen. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Einstellung für das Rendern von Emf‑Metadateien. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Gibt an, ob die Seite vergrößert werden soll. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definiert, ob Leitlinienformen exportiert werden sollen oder nicht. |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | Definiert, ob versteckte Seiten exportiert werden sollen oder nicht. |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | Liest oder setzt die Helligkeit für die erzeugten Bilder. |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | Liest oder setzt den Farbmodus für die erzeugten Bilder. |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | Liest oder setzt den Kontrast für die erzeugten Bilder. |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | Gibt den Algorithmus an, der verwendet wird, wenn Bilder skaliert oder rotiert werden. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definiert, ob Kommentare exportiert werden sollen. |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | Liest oder setzt einen Wert, der die Qualität der erzeugten JPEG-Bilder bestimmt. |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | Liest oder setzt die Anzahl der Seiten, die beim Speichern in einer mehrseitigen TIFF-Datei gerendert werden sollen. Standard ist MaxValue, was bedeutet, dass alle Seiten des Diagramms gerendert werden. |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | Liest oder setzt den nullbasierten Index der ersten zu rendernden Seite. Standard ist 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Liest oder setzt die Seitengröße für die erzeugten Bilder. Kann [`PageSize`](../pagesize/) oder null sein. |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | Liest oder setzt einen Wert, der angibt, wie Pixel beim Rendern verschoben werden. |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | Liest oder setzt die Auflösung für die erzeugten Bilder, in Punkten pro Zoll. |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | Gibt an, ob der Speicherbereich derselbe wie bei PDF ist. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | Gibt an, ob alle Seiten als Bild oder nur im Vordergrund gespeichert werden. |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | Gibt das Format an, in dem die gerenderten Diagrammseiten gespeichert werden, wenn dieses Speicheroptionsobjekt verwendet wird. Kann [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) oder [`Jpeg`](../../aspose.diagram/savefileformat/) sein. |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | Liest oder setzt den Zoomfaktor für die erzeugten Bilder. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Liest oder setzt die zu rendernden Formen. Standardanzahl ist 0. |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | Gibt an, ob Glättung (Antialiasing) auf Linien und Kurven sowie die Kanten gefüllter Bereiche angewendet wird. |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | Liest oder setzt den Kompressionstyp, der beim Speichern erzeugter Bilder im TIFF-Format angewendet wird. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Liest oder setzt den Warn‑Callback. |

### Siehe auch

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


