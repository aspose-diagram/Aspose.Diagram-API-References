---
title: "Klasse SaveOptions"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Saving.SaveOptions Klasse. Dies ist eine abstrakte Basisklasse für Klassen, die dem Benutzer ermöglichen, zusätzliche Optionen beim Speichern eines Diagramms in ein bestimmtes Format anzugeben."
type: docs
url: /de/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

Dies ist eine abstrakte Basisklasse für Klassen, die dem Benutzer ermöglichen, zusätzliche Optionen beim Speichern eines Diagramms in ein bestimmtes Format anzugeben.

```csharp
public abstract class SaveOptions
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wenn Zeichen im Diagramm Unicode sind und nicht mit dem korrekten Schriftwert gesetzt werden oder die Schriftart nicht lokal installiert ist, können sie als Block in PDF, Bild oder XPS erscheinen. Setzen Sie die DefaultFont, z. B. MingLiu oder MS Gothic, um diese Zeichen anzuzeigen. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Gibt das Format an, in dem das Dokument gespeichert wird, wenn dieses Speicheroptionsobjekt verwendet wird. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Liest oder setzt den Warn‑Callback. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | Erstellt ein Speicheroptionsobjekt einer Klasse, die für das angegebene Speicherformat geeignet ist. |

## Hinweise

Eine Instanz der SaveOptions‑Klasse oder einer abgeleiteten Klasse wird an die Stream‑Save‑ oder String‑Save‑Überladungen übergeben, damit der Benutzer beim Speichern eines Dokuments benutzerdefinierte Optionen festlegen kann.

### Siehe auch

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


