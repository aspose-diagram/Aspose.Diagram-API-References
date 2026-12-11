---
title: "Klassendiagramm"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Diagram Klasse. Wurzelelement der Visio-Objekt-Hierarchie"
type: docs
url: /de/net/aspose.diagram/diagram/
---
## Diagram class

Root-Element der Visio-Objekthierarchie.

```csharp
public class Diagram : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Diagram](diagram/#constructor)() | Der Standardkonstruktor. |
| [Diagram](diagram/#constructor_1)(Stream) | Öffentlicher Klassenkonstruktor, lädt das Diagramm aus dem Stream. |
| [Diagram](diagram/#constructor_4)(string) | Öffentlicher Klassenkonstruktor, lädt das Diagramm aus der Datei. |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | Öffentlicher Klassenkonstruktor, lädt das Diagramm aus dem Stream unter Verwendung eines vordefinierten Formats. |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | Öffentlicher Klassenkonstruktor, lädt das Diagramm aus dem Stream unter Verwendung vordefinierter Ladeoptionen. |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | Öffentlicher Klassenkonstruktor, lädt das Diagramm aus der Datei unter Verwendung eines vordefinierten Formats. |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | Öffentlicher Klassenkonstruktor, lädt das Diagramm aus der Datei unter Verwendung vordefinierter Ladeoptionen. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | Gibt die aktive Seite an |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | Die Build-Nummer der Visio-Instanz, die zum Erstellen des Dokuments verwendet wurde. |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | Enthält die Farbtabelle des Dokuments. Jedes Dokument enthält eine einzelne Farbtabelle, die die 24 Standardfarben auflistet, die auf Objekte wie Formen, Text und Ebenen im Dokument angewendet werden können. |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | Enthält die DataConnection-Elemente für das Dokument. |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | Die Sammlung von DataRecordset-Objekten, die mit einem Document-Objekt verknüpft sind. |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | Die eindeutige ID der Benutzeroberflächensprache, die der Benutzer in den Microsoft Office 2010 Sprachoptionen angegeben hat. |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | Enthält Dokumenteigenschaftselemente wie Titel, Autor und so weiter. |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | Enthält Elemente, die Dokumenteinstellungen festlegen. |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | Gibt die ShapeSheet-Struktur eines Dokuments an. |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | Enthält einen MIME (Multipurpose Internet Mail Extensions) codierten MAPI-E-Mail-Routing-Slip für das Dokument. |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | Enthält ein EventItem-Element für jedes Ereignis, auf das ein Objekt reagieren soll. |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | Gibt den Pfad zum Schriftartenordner an |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | Enthält eine Sammlung von Font-Elementen |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | Enthält Elemente für die Kopf‑ und Fußzeile eines Dokuments. |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | Liest und setzt den Interrupt-Monitor. |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | Gibt an, ob das Dokument außerhalb von Visio geändert wurde. Falls vorhanden, wird Visio den Inhalt der Datei vollständig prüfen. Für Dateien, die Sie außerhalb von Visio erstellen, weglassen. |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | Sammlung von Master-Objekten. |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | Ob metrische Einheiten in der Zeichnung verwendet werden sollen. Setzen Sie dieses Attribut auf True (1), um metrische Einheiten zu verwenden; setzen Sie es auf False (0), um englische Einheiten zu verwenden. |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | Sammlung von Page-Objekten. |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | Der Ribbon-XML-String, der an das Dokument übergeben wird, um die Ribbon-Benutzeroberfläche anzupassen. |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | XML-Wert. |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | Gibt an, ob das Dokument außerhalb von Visio geändert wurde. Falls vorhanden, wird Visio den Inhalt der Datei vollständig prüfen. Für Dateien, die Sie außerhalb von Visio erstellen, weglassen. |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | Sammlung von StyleSheet-Objekten. |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | Der Ribbon XML-String, der an das Dokument übergeben wird, um die Schnellzugriffsleiste oder das Ribbon anzupassen. |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | Speichert Informationen zur Diagrammvalidierung für das Dokument. |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | Ruft das VbaProject[`VbaProject`](./vbaproject/) ab. |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | Enthält die Microsoft Visual Basic for Applications-Projektdaten im MIME (Multipurpose Internet Mail Extensions)-kodierten Format. |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Die Versionsnummer der Visio-Instanz. Microsoft Visio 2010 = 14. |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | Enthält die Fenster-Elemente für ein Dokument. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | Fügt master zum Diagramm aus dem Quell‑Diagramm anhand des Namens oder NameU des Masters hinzu. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | Fügt master zum Diagramm aus dem Vorlagen‑Stream anhand der ID des Masters hinzu. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | Fügt master zum Diagramm aus dem Vorlagen‑Stream anhand des Namens oder NameU des Masters hinzu. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | Fügt master zum Diagramm aus der Vorlagendatei anhand der ID des Masters hinzu. |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | Fügt master zum Diagramm aus der Vorlagendatei anhand des Namens oder NameU des Masters hinzu. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | Fügt ein vom Master erstelltes Objekt zu einer bestimmten Seite hinzu. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | Fügt ein vom Master erstelltes Objekt auf einer Seite mit definierten PinX und PinY hinzu. |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | Fügt ein vom Master erstelltes Objekt auf einer Seite mit definierten PinX, PinY, Breite und Höhe hinzu. |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | Kombiniert ein weiteres Diagramm‑Objekt. |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | Kopiert das Theme aus einem Quell‑Diagramm. |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen nicht verwalteter Ressourcen verbunden sind. |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | Erhalte den Pfad des Standard‑Schriftarten‑Ordners |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | Erhalte ungenutzte Stile |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | Gibt an, ob dieses Diagramm versteckte Informationen enthält. |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | Ordnet die Formen und/oder leitet die Verbinder für alle Seiten des Diagramms neu. |
| [Print](../../aspose.diagram/diagram/print/#print)() | Druckt das gesamte Dokument auf dem Standarddrucker. |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | Druckt das gesamte Dokument auf dem Standarddrucker. |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | Druckt das gesamte Dokument auf dem angegebenen Drucker, wobei der Standard‑Druckcontroller (ohne Benutzeroberfläche) verwendet wird. |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | Druckt das Dokument gemäß den angegebenen Druckereinstellungen, wobei der Standard‑Druckcontroller (ohne Benutzeroberfläche) und ein Dokumentname verwendet werden. |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | Druckt das gesamte Dokument auf dem angegebenen Drucker, wobei der Standard‑Druckcontroller (ohne Benutzeroberfläche) verwendet wird. |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | Druckt das Dokument, wobei der Standard‑Druckcontroller (ohne Benutzeroberfläche) und ein Dokumentname verwendet werden. |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | Druckt das Dokument gemäß den angegebenen Druckereinstellungen, wobei der Standard‑Druckcontroller (ohne Benutzeroberfläche) und ein Dokumentname verwendet werden. |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | Druckt das Dokument, wobei der Standard‑Druckcontroller (ohne Benutzeroberfläche) und ein Dokumentname verwendet werden. |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | Ruft die Refresh‑Methode für alle DataRecordSet‑Objekte im Diagramm auf. |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | Entferne ungenutzte Informationen |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | Entfernt VBA/Makro aus diesem Diagramm. |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | Speichert die Diagrammdaten in den Stream. |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | Speichert das Diagramm in einen Stream unter Verwendung der angegebenen Speicheroptionen. |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | Speichert die Diagrammdaten in die Datei. |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | Speichert das Dokument in eine Datei unter Verwendung der angegebenen Speicheroptionen. |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | Exportiert das Diagramm vom VSD-Stream in das VDW-Stream-Format. Noch nicht implementiert. |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | Exportiert das Diagramm vom VSD-Stream in das *.vdw-Dateiformat. Noch nicht implementiert. |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | Exportiert das Diagramm von einer VSD-Datei in das VDW-Stream-Format. Noch nicht implementiert. |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | Exportiert das Diagramm von VSD nach VDW-Format. Noch nicht implementiert. |

### Siehe auch

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


