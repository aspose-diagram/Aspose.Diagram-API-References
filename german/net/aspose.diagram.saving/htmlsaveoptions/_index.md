---
title: "Klasse HTMLSaveOptions"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Saving.HTMLSaveOptions Klasse. Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten nach HTML."
type: docs
url: /de/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten zu HTML.

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | Initialisiert eine neue Instanz dieser Klasse, die verwendet werden kann, um ein Dokument im [`HTML`](../../aspose.diagram/savefileformat/) Format zu speichern. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | Liest oder setzt den Bereich, in dem die Formen gespeichert werden. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wenn Zeichen im Diagramm Unicode sind und nicht mit dem korrekten Schriftwert gesetzt werden oder die Schriftart nicht lokal installiert ist, können sie als Block in PDF, Bild oder XPS erscheinen. Setzen Sie die DefaultFont, z. B. MingLiu oder MS Gothic, um diese Zeichen anzuzeigen. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Einstellung für das Rendern von Emf‑Metadateien. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | Gibt an, ob die Seite vergrößert werden soll. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | Definiert, ob Leitlinienformen exportiert werden sollen oder nicht. |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | Definiert, ob versteckte Seiten exportiert werden sollen oder nicht. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | Definiert, ob Kommentare exportiert werden sollen. |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | Liest oder setzt die Anzahl der Seiten, die in HTML gerendert werden sollen. Standard ist MaxValue, was bedeutet, dass alle Seiten des Diagramms gerendert werden. |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | Liest oder setzt den nullbasierten Index der ersten zu rendernden Seite. Standard ist 0. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | Liest oder setzt die Seitengröße für die erzeugten Bilder. Kann [`PageSize`](../pagesize/) oder null sein. |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | Liest oder setzt die Auflösung für das erzeugte HTML, in DPI. |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | Gibt an, ob das HTML als einzelne Datei gespeichert werden soll. Der Standardwert ist false. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | Gibt an, ob alle Seiten als Bild oder nur im Vordergrund gespeichert werden. |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | Gibt das Format an, in dem die gerenderten Diagrammseiten gespeichert werden, wenn dieses Speicheroptionsobjekt verwendet wird. Kann nur [`HTML`](../../aspose.diagram/savefileformat/) sein. |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | Definiert, ob der Titel exportiert werden muss oder nicht. |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | Gibt an, ob die Speicher‑Toolbar angezeigt wird. Der Standardwert ist true. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | Liest oder setzt die zu rendernden Formen. Standardanzahl ist 0. |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | Liest oder setzt den IStreamProvider zum Exportieren von Objekten. |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | Liest oder setzt den Titel des Diagramms, das in HTML gerendert wird. Ist Title null, wird Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) als Titel verwendet. Ist Diagram.DocumentProperties.Title null oder leer, wird der Dateiname des Diagramms als Titel verwendet. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Liest oder setzt den Warn‑Callback. |

### Siehe auch

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


