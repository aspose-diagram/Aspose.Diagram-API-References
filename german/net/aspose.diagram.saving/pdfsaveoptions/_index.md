---
title: "Klasse PdfSaveOptions"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Saving.PdfSaveOptions Klasse. Ermöglicht das Festlegen zusätzlicher Optionen beim Rendern von Diagrammseiten zu PDF."
type: docs
url: /de/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten zu PDF.

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | Initialisiert eine neue Instanz dieser Klasse, die verwendet werden kann, um ein Dokument im [`Pdf`](../../aspose.diagram/savefileformat/) Format zu speichern. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Liest oder setzt den Bereich, in dem die Formen gespeichert werden. |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | Liest und setzt das [`PdfBookmarkEntry`](../pdfbookmarkentry/) Objekt. |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | Gewünschtes Konformitätsniveau für das erzeugte PDF-Dokument. Standard ist Pdf15. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wenn Zeichen im Diagramm Unicode sind und nicht mit dem korrekten Schriftwert gesetzt werden oder die Schriftart nicht lokal installiert ist, können sie als Block in PDF, Bild oder XPS erscheinen. Setzen Sie die DefaultFont, z. B. MingLiu oder MS Gothic, um diese Zeichen anzuzeigen. |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | Liest oder setzt Details einer digitalen Signatur. Wenn nicht gesetzt, wird keine Signatur durchgeführt. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Einstellung für das Rendern von Emf‑Metadateien. |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | Liest oder setzt Details einer Verschlüsselung. Wenn nicht gesetzt, wird keine Verschlüsselung durchgeführt. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Gibt an, ob die Seite vergrößert werden soll. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definiert, ob Leitlinienformen exportiert werden sollen oder nicht. |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | Definiert, ob versteckte Seiten exportiert werden sollen oder nicht. |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | Liest oder setzt die horizontale Auflösung für erzeugte Bilder, in Punkten pro Zoll. Gilt für die Bildgenerierungsmethode, außer für EMF‑Formatbilder. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definiert, ob Kommentare exportiert werden sollen. |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | Gibt die Qualität der JPEG-Kompression für Bilder an (wenn JPEG-Kompression verwendet wird). Standard ist 95. |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | Liest oder setzt die Anzahl der Seiten, die in PDF gerendert werden sollen. Standard ist MaxValue, was bedeutet, dass alle Seiten des Diagramms gerendert werden. |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | Liest oder setzt den nullbasierten Index der ersten zu rendernden Seite. Standard ist 0. |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | Steuern/Anzeigen des Fortschritts des Seiten‑Speichervorgangs. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Liest oder setzt die Seitengröße für die erzeugten Bilder. Kann [`PageSize`](../pagesize/) oder null sein. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | Gibt an, ob alle Seiten als Bild oder nur im Vordergrund gespeichert werden. |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | Gibt das Format an, in dem die gerenderten Diagrammseiten gespeichert werden, wenn dieses Speicheroptionsobjekt verwendet wird. Kann nur [`PDF`](../../aspose.diagram/savefileformat/) sein. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Liest oder setzt die zu rendernden Formen. Standardanzahl ist 0. |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | Definiert, ob das Diagramm gemäß den Seiteneinstellungen in mehrere Seiten aufgeteilt wird. |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | Gibt den Kompressionstyp an, der für alle Inhaltsströme außer Bildern verwendet wird. Standard ist Flate. |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | Liest oder setzt die vertikale Auflösung für erzeugte Bilder, in Punkten pro Zoll. Gilt für die Bildgenerierungsmethode, außer für das Emf-Bildformat. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Liest oder setzt den Warn‑Callback. |

### Siehe auch

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


