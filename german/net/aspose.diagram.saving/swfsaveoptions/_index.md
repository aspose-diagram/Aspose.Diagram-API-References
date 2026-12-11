---
title: "Klasse SWFSaveOptions"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Saving.SWFSaveOptions Klasse. Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten zu SWF."
type: docs
url: /de/net/aspose.diagram.saving/swfsaveoptions/
---
## SWFSaveOptions class

Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten zu SWF.

```csharp
public class SWFSaveOptions : SaveOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [SWFSaveOptions](swfsaveoptions/)() | Initialisiert eine neue Instanz dieser Klasse, die verwendet werden kann, um ein Dokument im [`XPS`](../../aspose.diagram/savefileformat/)‑Format zu speichern. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wenn Zeichen im Diagramm Unicode sind und nicht mit dem korrekten Schriftwert gesetzt werden oder die Schriftart nicht lokal installiert ist, können sie als Block in PDF, Bild oder XPS erscheinen. Setzen Sie die DefaultFont, z. B. MingLiu oder MS Gothic, um diese Zeichen anzuzeigen. |
| [PageCount](../../aspose.diagram.saving/swfsaveoptions/pagecount/) { get; set; } | Liest oder setzt die Anzahl der in XPS zu rendernden Seiten. Standard ist MaxValue, was bedeutet, dass alle Seiten des Diagramms gerendert werden. |
| [PageIndex](../../aspose.diagram.saving/swfsaveoptions/pageindex/) { get; set; } | Liest oder setzt den nullbasierten Index der ersten zu rendernden Seite. Standard ist 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/swfsaveoptions/saveforegroundpagesonly/) { get; set; } | Gibt an, ob alle Seiten als Bild oder nur im Vordergrund gespeichert werden. |
| override [SaveFormat](../../aspose.diagram.saving/swfsaveoptions/saveformat/) { get; set; } | Gibt das Format an, in dem die gerenderten Diagrammseiten gespeichert werden, wenn dieses Speicheroptionsobjekt verwendet wird. Kann nur [`XPS`](../../aspose.diagram/savefileformat/) sein. |
| [ViewerIncluded](../../aspose.diagram.saving/swfsaveoptions/viewerincluded/) { get; set; } | Gibt an, ob das erzeugte SWF-Dokument den integrierten Dokumentbetrachter enthalten soll oder nicht. Standardwert ist `true`. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Liest oder setzt den Warn‑Callback. |

### Siehe auch

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


