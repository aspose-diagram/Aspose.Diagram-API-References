---
title: "Klasse DataRecordSet"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.DataRecordSet klasse. Slaat formaten op, vernieuwt en maakt gegevens beschikbaar die uit een database in Microsoft Visio zijn opgehaald"
type: docs
url: /nl/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Slaat gegevens op, formatteert, vernieuwt en maakt gegevens die uit een database zijn opgehaald beschikbaar in Microsoft Visio.

```csharp
public class DataRecordSet
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [DataRecordSet](datarecordset/)() | Constructor. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | Bevat XML die voldoet aan het klassieke ADO‑XML‑schema voor een ADO‑recordset en die de gegevens in de datarecordset beschrijft. |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | Definieert een regel die een kolom in het bovenliggende DataRecordset-element vergelijkt met een vormgegevensitem van de laatste succesvolle automatische koppelingsactie die in de gebruikersinterface is uitgevoerd. |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Een controlesomwaarde, gegenereerd door Visio, en gebaseerd op eigenschappen van de data‑recordset. Stel dit attribuut in op 0; Visio berekent deze waarde opnieuw tijdens runtime. |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | De opdracht‑tekenreeks die wordt gebruikt om gegevens op te vragen uit de gegevensbron. |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | De verbindings‑ID voor het gekoppelde DataConnection‑object. Bestaat niet voor XML‑gegevensbronnen. |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | Bevat alle DataColumn‑elementen in een datarecordset. |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | De datarecordset‑ID, uniek binnen het document. |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | De weergave‑ (of "vriendelijke") naam van de datarecordset. |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | De volgende beschikbare Visio‑rij‑ID. |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | Opties die op de datarecordset moeten worden toegepast. Mogelijke waarden kunnen elke combinatie zijn van één of meer van de in de onderstaande tabel getoonde opties. |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | Identificeert één of meer primaire‑sleutelkolommen in de datarecordset. |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | Geeft een rij in de datarecordset aan die gekoppeld is aan een vorm die in conflict is nadat de datarecordset is vernieuwd. RowID - Geeft een rij in de datarecordset aan die gekoppeld is aan een vorm die in conflict is nadat de datarecordset is vernieuwd. ShapeID - Vorm‑ID van de betrokken vorm. PageID - Pagina‑ID van de betrokken vorm. |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Hoe vaak (in minuten) Visio de datarecordset automatisch vernieuwt. Deze waarde moet 1 of groter zijn. |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | Of de gebruikersinterface voor data‑reconciliatie moet worden uitgeschakeld. Waar (1) om de UI uit te schakelen. Onwaar (0) om de UI in te schakelen. |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | Of gebruikerswijzigingen aan vorm‑data‑items in vormen die aan data zijn gekoppeld moeten worden overschreven wanneer de datarecordset wordt vernieuwd. |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | Definieert hoe vorm‑data‑koppelingen worden behandeld wanneer vormen worden gekopieerd of geknipt. 1 om bestaande koppelingen in de doelvorm te vervangen. 0 om bestaande koppelingen in de doelvorm te behouden. Als dit attribuut ontbreekt, vraagt Visio de gebruiker of koppelingen moeten worden vervangen bij kopiëren of knippen. |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | Koppelt een data‑recordset‑rij aan een vorm. RowID - Rij‑ID van de rij, uniek binnen de datarecordset. ShapeID - Vorm‑ID van de vorm die is gekoppeld aan data in de data‑recordset‑rij geïdentificeerd door RowID. PageID - Pagina‑ID van de vorm die is gekoppeld aan data in de data‑recordset‑rij geïdentificeerd door RowID. |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | Of de volgorde van de rijen in de datarecordset moet worden gebruikt als primaire sleutel. Waar (1) als rij‑ID’s worden bepaald door de rijvolgorde. Onwaar (0) als rij‑ID’s worden bepaald door waarden in de primaire‑sleutelkolom(men) van de datarecordset. |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | De datum en tijd waarop de gegevensrecordset voor het laatst is vernieuwd. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | Voert de query‑string uit die is gekoppeld aan de verbonden (niet‑XML‑gebaseerde) DataRecordset en werkt gekoppelde vormen bij met nieuwe gegevens uit de gegevensbron die door de query wordt geretourneerd. |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | Voert de query‑string uit die is gekoppeld aan de verbonden (niet‑XML‑gebaseerde) DataRecordset en werkt gekoppelde vormen bij met nieuwe gegevens uit de gegevensbron die door de query wordt geretourneerd. |

### Zie ook

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


