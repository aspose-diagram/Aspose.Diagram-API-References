---
title: "Klasse DataRecordSet"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.DataRecordSet Klasse. Speichert Formate, aktualisiert und stellt Daten bereit, die aus einer Datenbank in Microsoft Visio abgefragt wurden."
type: docs
url: /de/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Speichert, formatiert, aktualisiert und stellt Daten bereit, die aus einer Datenbank in Microsoft Visio abgefragt wurden.

```csharp
public class DataRecordSet
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [DataRecordSet](datarecordset/)() | Konstruktor. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | Enthält XML, das dem klassischen ADO-XML-Schema für ein ADO-Recordset entspricht und die Daten im Datenrecordset beschreibt. |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | Definiert eine Regel, die eine Spalte im übergeordneten DataRecordset-Element mit einem Formulardaten‑Element aus der letzten erfolgreichen automatischen Verknüpfungsaktion in der Benutzeroberfläche vergleicht. |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Ein Prüfsummenwert, von Visio erzeugt und basierend auf den Eigenschaften des Datenrecordsets. Setzen Sie dieses Attribut auf 0; Visio berechnet diesen Wert zur Laufzeit neu. |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | Die Befehlszeichenfolge, die zum Abfragen von Daten aus der Datenquelle verwendet wird. |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | Die Verbindungs-ID für das zugehörige DataConnection-Objekt. Existiert nicht für XML-Datenquellen. |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | Enthält alle DataColumn-Elemente in einem Datenrecordset. |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | Die Datenrecordset-ID, eindeutig innerhalb des Dokuments. |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | Der Anzeigename (oder "freundlicher" Name) des Datenrecordsets. |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | Die nächste verfügbare Visio-Zeilen-ID. |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | Optionen, die auf das Datenrecordset angewendet werden. Mögliche Werte können jede Kombination von einem oder mehreren der in der folgenden Tabelle gezeigten Werte sein. |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | Identifiziert eine oder mehrere Primärschlüsselspalten im Datenrecordset. |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | Zeigt eine Zeile im Datenrecordset an, die mit einer Form verknüpft ist, die nach dem Aktualisieren des Datenrecordsets in Konflikt steht. RowID – Zeigt eine Zeile im Datenrecordset an, die mit einer Form verknüpft ist, die nach dem Aktualisieren des Datenrecordsets in Konflikt steht. ShapeID – Shape-ID der am Konflikt beteiligten Form. PageID – Page-ID der am Konflikt beteiligten Form. |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Wie oft (in Minuten) Visio das Datenrecordset automatisch aktualisiert. Dieser Wert muss 1 oder größer sein. |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | Ob die Benutzeroberfläche für die Datenabstimmung deaktiviert werden soll. Wahr (1) zum Deaktivieren der Benutzeroberfläche (UI). Falsch (0) zum Aktivieren der UI. |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | Ob Benutzeränderungen an Formdatenobjekten in Formen, die mit Daten verknüpft sind, beim Aktualisieren des Datenrecordsets überschrieben werden sollen. |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | Definiert, wie Form-Daten-Links behandelt werden, wenn Formen kopiert oder ausgeschnitten werden. 1, um vorhandene Links in der Zielform zu ersetzen. 0, um vorhandene Links in der Zielform beizubehalten. Wenn dieses Attribut fehlt, fragt Visio den Benutzer, ob Links beim Kopieren oder Ausschneiden ersetzt werden sollen. |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | Ordnet eine Datenrecordset-Zeile einer Form zu. RowID – Zeilen-ID der Zeile, eindeutig innerhalb des Datenrecordsets. ShapeID – Shape-ID der Form, die mit Daten in der Datenrecordset-Zeile verknüpft ist, die durch RowID identifiziert wird. PageID – Page-ID der Form, die mit Daten in der Datenrecordset-Zeile verknüpft ist, die durch RowID identifiziert wird. |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | Ob die Reihenfolge der Zeilen im Datenrecordset als Primärschlüssel verwendet werden soll. Wahr (1), wenn Zeilen-IDs durch die Zeilenreihenfolge bestimmt werden. Falsch (0), wenn Zeilen-IDs durch Werte in den Primärschlüsselspalten des Datenrecordsets bestimmt werden. |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | Das Datum und die Uhrzeit, zu der das Daten-Recordset zuletzt aktualisiert wurde. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | Führt die Abfragezeichenfolge aus, die dem verbundenen (nicht XML-basierten) DataRecordset zugeordnet ist, und aktualisiert verknüpfte Formen mit neuen Daten aus der Datenquelle, die von der Abfrage zurückgegeben wird. |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | Führt die Abfragezeichenfolge aus, die dem verbundenen (nicht XML-basierten) DataRecordset zugeordnet ist, und aktualisiert verknüpfte Formen mit neuen Daten aus der Datenquelle, die von der Abfrage zurückgegeben wird. |

### Siehe auch

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


