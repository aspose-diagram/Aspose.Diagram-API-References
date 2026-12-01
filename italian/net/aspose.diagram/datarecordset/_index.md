---
title: "Classe DataRecordSet"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.DataRecordSet. Memorizza formati, aggiorna e espone i dati interrogati da un database in Microsoft Visio"
type: docs
url: /it/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Memorizza, formatta, aggiorna e rende disponibili i dati interrogati da un database in Microsoft Visio.

```csharp
public class DataRecordSet
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [DataRecordSet](datarecordset/)() | Costruttore. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | Contiene XML che conforma allo schema XML classico ADO per un recordset ADO e che descrive i dati nel recordset di dati. |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | Definisce una regola che confronta una colonna nell'elemento DataRecordset padre con un elemento dati della forma dall'ultima operazione di collegamento automatico riuscita eseguita nell'interfaccia utente. |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Un valore di checksum, generato da Visio, basato sulle proprietà del recordset di dati. Imposta questo attributo a 0; Visio ricalcola questo valore durante l'esecuzione. |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | La stringa di comando utilizzata per interrogare i dati dalla fonte dati. |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | L'ID di connessione per l'oggetto DataConnection associato. Non esiste per le fonti dati XML. |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | Contiene tutti gli elementi DataColumn in un recordset di dati. |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | L'ID del recordset di dati, unico all'interno del documento. |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | Il nome visualizzato (o \"amichevole\") del recordset di dati. |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | Il successivo ID riga Visio disponibile. |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | Opzioni da applicare al recordset di dati. I valori possibili possono essere qualsiasi combinazione di uno o più di quelli mostrati nella tabella seguente. |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | Identifica una o più colonne chiave primaria nel recordset di dati. |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | Indica una riga nel recordset di dati collegata a una forma che è in conflitto dopo che il recordset di dati è stato aggiornato. RowID - Indica una riga nel recordset di dati collegata a una forma che è in conflitto dopo che il recordset di dati è stato aggiornato. ShapeID - ID della forma coinvolta nel conflitto. PageID - ID della pagina della forma coinvolta nel conflitto. |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Quanto spesso (in minuti) Visio aggiorna automaticamente il recordset di dati. Questo valore deve essere 1 o più. |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | Indica se l'interfaccia utente di riconciliazione dati deve essere disabilitata. True (1) per disabilitare l'interfaccia utente (UI). False (0) per abilitare l'UI. |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | Indica se sovrascrivere le modifiche dell'utente agli elementi di dati forma nelle forme collegate ai dati quando il recordset di dati è aggiornato. |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | Definisce come i collegamenti forma-dati sono trattati quando le forme vengono copiate o tagliate. 1 per sostituire i collegamenti esistenti nella forma di destinazione. 0 per mantenere i collegamenti esistenti nella forma di destinazione. Se questo attributo è assente, Visio chiede all'utente se sostituire i collegamenti durante la copia o il taglio. |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | Mappa una riga del recordset di dati a una forma. RowID - ID della riga, unico all'interno del recordset di dati. ShapeID - ID della forma collegata ai dati nella riga del recordset di dati identificata da RowID. PageID - ID della pagina della forma collegata ai dati nella riga del recordset di dati identificata da RowID. |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | Indica se utilizzare l'ordine delle righe nel recordset di dati come chiave primaria. True (1) se gli ID delle righe sono determinati dall'ordine delle righe. False (0) se gli ID delle righe sono determinati dai valori nelle colonne chiave primaria del recordset di dati. |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | La data e l'ora in cui il recordset di dati è stato aggiornato l'ultima volta. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | Esegue la stringa di query associata al DataRecordset connesso (non basato su XML) e aggiorna le forme collegate con i nuovi dati dalla fonte dati restituita dalla query. |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | Esegue la stringa di query associata al DataRecordset connesso (non basato su XML) e aggiorna le forme collegate con i nuovi dati dalla fonte dati restituita dalla query. |

### Vedi anche

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


