---
title: "Klasse SVGSaveOptions"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Saving.SVGSaveOptions‑Klasse. Ermöglicht das Festlegen zusätzlicher Optionen beim Rendern von Diagrammseiten zu SVG."
type: docs
url: /de/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten zu SVG.

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | Initialisiert eine neue Instanz dieser Klasse, die verwendet werden kann, um ein Dokument im [`XPS`](../../aspose.diagram/savefileformat/)‑Format zu speichern. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Liest oder setzt den Bereich, in dem die Formen gespeichert werden. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | Der vom Benutzer angegebene Pfad (URL), der in der erzeugten SVG‑Datei für das Bild gespeichert wird. Wenn der Benutzer keinen definiert, wird das aktuelle Verzeichnis verwendet. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wenn Zeichen im Diagramm Unicode sind und nicht mit dem korrekten Schriftwert gesetzt werden oder die Schriftart nicht lokal installiert ist, können sie als Block in PDF, Bild oder XPS erscheinen. Setzen Sie die DefaultFont, z. B. MingLiu oder MS Gothic, um diese Zeichen anzuzeigen. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Einstellung für das Rendern von Emf‑Metadateien. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Gibt an, ob die Seite vergrößert werden soll. |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | Definiert, ob Rechteckelemente als <rect>-Tag exportiert werden sollen oder nicht. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definiert, ob Leitlinienformen exportiert werden sollen oder nicht. |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | Definiert, ob versteckte Seiten exportiert werden sollen oder nicht. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definiert, ob Kommentare exportiert werden sollen. |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | Definiert, ob die Skalierung in einer Matrix exportiert werden soll oder nicht. |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | Definiert, ob ein benutzerdefiniertes Linienmuster gespeichert wird. |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | Definiert, ob das Bild separat gespeichert wird. |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | Liest oder legt den nullbasierten Index der zu rendernden Seite fest. Standard ist 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Liest oder setzt die Seitengröße für die erzeugten Bilder. Kann [`PageSize`](../pagesize/) oder null sein. |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | Liest oder legt einen Wert fest, der die Qualität der erzeugten Bilder bestimmt und nur beim Speichern von Seiten im `Jpeg`‑Format angewendet wird. Der Standardwert ist 100. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Gibt das Format an, in dem das Dokument gespeichert wird, wenn dieses Speicheroptionsobjekt verwendet wird. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Liest oder setzt die zu rendernden Formen. Standardanzahl ist 0. |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | Wenn diese Eigenschaft true ist, passt das erzeugte SVG an den Viewport an. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Liest oder setzt den Warn‑Callback. |

### Siehe auch

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


