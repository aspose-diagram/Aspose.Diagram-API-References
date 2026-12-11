---
title: "Klasse DiagramSaveOptions"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Saving.DiagramSaveOptions Klasse. Kann verwendet werden, um zusätzliche Optionen beim Speichern eines Diagramms im Visio VDX/VSX-Format anzugeben."
type: docs
url: /de/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

Kann verwendet werden, um zusätzliche Optionen beim Speichern eines Diagramms im Visio-Format (VDX\\VSX) anzugeben.

```csharp
public class DiagramSaveOptions : SaveOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | Initialisiert eine neue Instanz dieser Klasse, die zum Speichern eines Diagramms im VDX-Format verwendet werden kann. |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | Initialisiert eine neue Instanz dieser Klasse, die zum Speichern eines Diagramms im VDX- oder VSX-Format verwendet werden kann. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | Definiert, ob die Seite vergrößert werden muss, um den Zeicheninhalt anzupassen oder nicht. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wenn Zeichen im Diagramm Unicode sind und nicht mit dem korrekten Schriftwert gesetzt werden oder die Schriftart nicht lokal installiert ist, können sie als Block in PDF, Bild oder XPS erscheinen. Setzen Sie die DefaultFont, z. B. MingLiu oder MS Gothic, um diese Zeichen anzuzeigen. |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | Gibt das Format an, in dem das gerenderte Diagramm gespeichert wird, wenn dieses SaveOptions-Objekt verwendet wird. Kann [`VDX`](../../aspose.diagram/savefileformat/) oder [`VSX`](../../aspose.diagram/savefileformat/) sein. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Liest oder setzt den Warn‑Callback. |

## Hinweise

Derzeit wird nur die SaveFormat-Eigenschaft bereitgestellt, aber in Zukunft werden weitere Optionen hinzugefügt.

### Siehe auch

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


