---
title: "Klass DataRecordSet"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.DataRecordSet-klass. Lagrar format, uppdateringar och exponerar data som hämtas från en databas i Microsoft Visio"
type: docs
url: /sv/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Lagrar, formaterar, uppdaterar och exponerar data som hämtats från en databas i Microsoft Visio.

```csharp
public class DataRecordSet
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [DataRecordSet](datarecordset/)() | Konstruktor. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | Innehåller XML som följer det klassiska ADO XML-schemat för en ADO-recordset och som beskriver data i datarecordsetet. |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | Definierar en regel som jämför en kolumn i det överordnade DataRecordset-elementet med ett formdataobjekt från den senaste lyckade automatiska länkningsåtgärden som utförts i användargränssnittet. |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Ett kontrollsummavärde, genererat av Visio, och baserat på egenskaper för data-recordsetet. Sätt detta attribut till 0; Visio beräknar om detta värde vid körning. |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | Kommandosträngen som används för att fråga data från datakällan. |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | Anslutnings-ID för det associerade DataConnection-objektet. Existerar inte för XML-datakällor. |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | Innehåller alla DataColumn-element i ett datarecordset. |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | Datarecordsetets ID, unikt inom dokumentet. |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | Visningsnamnet (eller "vänliga" namnet) för datarecordsetet. |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | Nästa tillgängliga Visio-rad-ID. |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | Alternativ att tillämpa på datarecordsetet. Möjliga värden kan vara en kombination av en eller flera av de som visas i följande tabell. |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | Identifierar en eller flera primärnyckelkolumner i datarecordsetet. |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | Indikerar en rad i datarecordsetet som är länkad till en form som är i konflikt efter att datarecordsetet har uppdaterats. RowID - Indikerar en rad i datarecordsetet som är länkad till en form som är i konflikt efter att datarecordsetet har uppdaterats. ShapeID - Formens ID för den form som är inblandad i konflikten. PageID - Sidans ID för den form som är inblandad i konflikten. |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Hur ofta (i minuter) Visio automatiskt uppdaterar datarecordsetet. Detta värde måste vara 1 eller större. |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | Om användargränssnittet för dataåterställning ska vara inaktiverat. Sant (1) för att inaktivera användargränssnittet (UI). Falskt (0) för att aktivera UI. |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | Om användarändringar av formdataobjekt i former som är länkade till data ska skrivas över när datarecordsetet uppdateras. |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | Definierar hur länkar mellan former och data behandlas när former kopieras eller klipps. 1 för att ersätta befintliga länkar i målformen. 0 för att behålla befintliga länkar i målformen. Om detta attribut saknas frågar Visio användaren om länkar ska ersättas vid kopiering eller klippning. |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | Kopplar en rad i datarecordsetet till en form. RowID - Radens ID, unik inom datarecordsetet. ShapeID - Formens ID för den form som är länkad till data i datarecordset-raden identifierad av RowID. PageID - Sidans ID för den form som är länkad till data i datarecordset-raden identifierad av RowID. |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | Om ordningen på raderna i datarecordsetet ska användas som primärnyckel. Sant (1) om rad-ID:n bestäms av radordning. Falskt (0) om rad-ID:n bestäms av värden i primärnyckelkolumnen/kolumnerna i datarecordsetet. |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | Datumet och tiden då datarecordsetet senast uppdaterades. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | Kör frågesträngen som är associerad med den anslutna (icke-XML-baserade) DataRecordset och uppdaterar länkade former med ny data från datakällan som returneras av frågan. |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | Kör frågesträngen som är associerad med den anslutna (icke-XML-baserade) DataRecordset och uppdaterar länkade former med ny data från datakällan som returneras av frågan. |

### Se även

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


