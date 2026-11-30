---
title: "Klasse XPSSaveOptions"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Saving.XPSSaveOptions Klasse. Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten zu XPS"
type: docs
url: /de/net/aspose.diagram.saving/xpssaveoptions/
---
## XPSSaveOptions class

Ermöglicht das Angeben zusätzlicher Optionen beim Rendern von Diagrammseiten zu XPS.

```csharp
public class XPSSaveOptions : SaveOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [XPSSaveOptions](xpssaveoptions/)() | Initialisiert eine neue Instanz dieser Klasse, die verwendet werden kann, um ein Dokument im [`XPS`](../../aspose.diagram/savefileformat/)‑Format zu speichern. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wenn Zeichen im Diagramm Unicode sind und nicht mit dem korrekten Schriftwert gesetzt werden oder die Schriftart nicht lokal installiert ist, können sie als Block in PDF, Bild oder XPS erscheinen. Setzen Sie die DefaultFont, z. B. MingLiu oder MS Gothic, um diese Zeichen anzuzeigen. |
| [ExportHiddenPage](../../aspose.diagram.saving/xpssaveoptions/exporthiddenpage/) { get; set; } | Definiert, ob versteckte Seiten exportiert werden sollen oder nicht. |
| [PageCount](../../aspose.diagram.saving/xpssaveoptions/pagecount/) { get; set; } | Liest oder setzt die Anzahl der in XPS zu rendernden Seiten. Standard ist MaxValue, was bedeutet, dass alle Seiten des Diagramms gerendert werden. |
| [PageIndex](../../aspose.diagram.saving/xpssaveoptions/pageindex/) { get; set; } | Liest oder setzt den nullbasierten Index der ersten zu rendernden Seite. Standard ist 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xpssaveoptions/saveforegroundpagesonly/) { get; set; } | Gibt an, ob alle Seiten als Bild oder nur im Vordergrund gespeichert werden. |
| override [SaveFormat](../../aspose.diagram.saving/xpssaveoptions/saveformat/) { get; set; } | Gibt das Format an, in dem die gerenderten Diagrammseiten gespeichert werden, wenn dieses Speicheroptionsobjekt verwendet wird. Kann nur [`XPS`](../../aspose.diagram/savefileformat/) sein. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Liest oder setzt den Warn‑Callback. |

### Siehe auch

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


