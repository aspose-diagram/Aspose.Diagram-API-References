---
title: "DataRecordSet"
second_title: "Aspose.Diagram per Java Riferimento API"
description: "Memorizza formati, aggiornamenti e espone i dati interrogati da un database in Microsoft Visio."
type: docs
weight: 118
url: /it/java/com.aspose.diagram/datarecordset/
---

**Inheritance:**
java.lang.Object
```
public class DataRecordSet
```

Memorizza, formatta, aggiorna e rende disponibili i dati interrogati da un database in Microsoft Visio.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [DataRecordSet()](#DataRecordSet--) | Costruttore. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getADOData()](#getADOData--) | Contiene XML che conforma allo schema XML classico ADO per un recordset ADO e che descrive i dati nel data recordset. |
| [getAutoLinkComparison()](#getAutoLinkComparison--) | Definisce una regola che confronta una colonna nell'elemento DataRecordset genitore con un elemento dati di forma dell'ultima azione di collegamento automatico riuscita eseguita nell'interfaccia utente. |
| [getChecksum()](#getChecksum--) | Un valore di checksum, generato da Visio, basato sulle proprietà del data-recordset. |
| [getClass()](#getClass--) |  |
| [getCommand()](#getCommand--) | La stringa di comando utilizzata per interrogare i dati dalla fonte dati. |
| [getConnectionID()](#getConnectionID--) | L'ID di connessione per l'oggetto DataConnection associato. |
| [getDataColumns()](#getDataColumns--) | Contiene tutti gli elementi DataColumn in un data recordset. |
| [getID()](#getID--) | L'ID del data recordset, unico all'interno del documento. |
| [getName()](#getName--) | Il nome visualizzato (o \"friendly\") del data recordset. |
| [getNextRowID()](#getNextRowID--) | Il prossimo ID riga Visio disponibile. |
| [getOptions()](#getOptions--) | Opzioni da applicare al data recordset. |
| [getPrimaryKeys()](#getPrimaryKeys--) | Identifica una o più colonne primary-key nel data recordset. |
| [getRefreshConflicts()](#getRefreshConflicts--) | Indica una riga nel data recordset collegata a una forma che è in conflitto dopo che il data recordset è stato aggiornato. |
| [getRefreshInterval()](#getRefreshInterval--) | Quanto spesso (in minuti) Visio aggiorna automaticamente il data recordset. |
| [getRefreshNoReconciliationUI()](#getRefreshNoReconciliationUI--) | Indica se l'interfaccia utente di data-reconciliation deve essere disabilitata. |
| [getRefreshOverwriteAll()](#getRefreshOverwriteAll--) | Indica se sovrascrivere le modifiche dell'utente agli elementi di dati della forma nelle forme collegate ai dati quando il data recordset è aggiornato. |
| [getReplaceLinks()](#getReplaceLinks--) | Definisce come i collegamenti shape-data sono trattati quando le forme sono copiate o tagliate. 1 per sostituire i collegamenti esistenti nella forma di destinazione. 0 per mantenere i collegamenti esistenti nella forma di destinazione. |
| [getRowMaps()](#getRowMaps--) | Mappa una riga del data-recordset a una forma. |
| [getRowOrder()](#getRowOrder--) | Indica se utilizzare l'ordine delle righe nel data recordset come chiave primaria. |
| [getTimeRefreshed()](#getTimeRefreshed--) | La data e l'ora in cui il data recordset è stato aggiornato l'ultima volta. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refresh(int connectionType)](#refresh-int-) | Esegue la stringa di query associata al DataRecordset connesso (non basato su XML) e aggiorna le forme collegate con i nuovi dati dalla fonte dati restituiti dalla query. |
| [setADOData(String value)](#setADOData-java.lang.String-) | Per la descrizione di questa proprietà, vedere [getADOData()](../../com.aspose.diagram/datarecordset\#getADOData--) |
| [setChecksum(long value)](#setChecksum-long-) | Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getChecksum() & 0xFFFFFFFFL)\} |
| [setCommand(String value)](#setCommand-java.lang.String-) | Per la descrizione di questa proprietà, vedere [getCommand()](../../com.aspose.diagram/datarecordset\#getCommand--) |
| [setConnectionID(long value)](#setConnectionID-long-) | Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getConnectionID() & 0xFFFFFFFFL)\} |
| [setID(long value)](#setID-long-) | Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getID() & 0xFFFFFFFFL)\} |
| [setName(String value)](#setName-java.lang.String-) | Per la descrizione di questa proprietà, vedere [getName()](../../com.aspose.diagram/datarecordset\#getName--) |
| [setNextRowID(long value)](#setNextRowID-long-) | Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getNextRowID() & 0xFFFFFFFFL)\} |
| [setOptions(int value)](#setOptions-int-) | Per la descrizione di questa proprietà, vedere [getOptions()](../../com.aspose.diagram/datarecordset\#getOptions--) |
| [setRefreshInterval(long value)](#setRefreshInterval-long-) | Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getRefreshInterval() & 0xFFFFFFFFL)\} |
| [setRefreshNoReconciliationUI(int value)](#setRefreshNoReconciliationUI-int-) | Per la descrizione di questa proprietà, vedere [getRefreshNoReconciliationUI()](../../com.aspose.diagram/datarecordset\#getRefreshNoReconciliationUI--) |
| [setRefreshOverwriteAll(int value)](#setRefreshOverwriteAll-int-) | Per la descrizione di questa proprietà, vedere [getRefreshOverwriteAll()](../../com.aspose.diagram/datarecordset\#getRefreshOverwriteAll--) |
| [setReplaceLinks(int value)](#setReplaceLinks-int-) | Per la descrizione di questa proprietà, vedere [getReplaceLinks()](../../com.aspose.diagram/datarecordset\#getReplaceLinks--) |
| [setRowOrder(int value)](#setRowOrder-int-) | Per la descrizione di questa proprietà, vedere [getRowOrder()](../../com.aspose.diagram/datarecordset\#getRowOrder--) |
| [setTimeRefreshed(DateTime value)](#setTimeRefreshed-com.aspose.diagram.DateTime-) | Per la descrizione di questa proprietà, vedere [getTimeRefreshed()](../../com.aspose.diagram/datarecordset\#getTimeRefreshed--) |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DataRecordSet() {#DataRecordSet--}
```
public DataRecordSet()
```


Costruttore.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getADOData() {#getADOData--}
```
public String getADOData()
```


Contiene XML che conforma allo schema XML classico ADO per un recordset ADO e che descrive i dati nel data recordset.

**Returns:**
java.lang.String
### getAutoLinkComparison() {#getAutoLinkComparison--}
```
public AutoLinkComparison getAutoLinkComparison()
```


Definisce una regola che confronta una colonna nell'elemento DataRecordset genitore con un elemento dati di forma dell'ultima azione di collegamento automatico riuscita eseguita nell'interfaccia utente.

**Returns:**
[AutoLinkComparison](../../com.aspose.diagram/autolinkcomparison)
### getChecksum() {#getChecksum--}
```
public long getChecksum()
```


Un valore di checksum, generato da Visio e basato sulle proprietà del data-recordset. Impostare questo attributo a 0; Visio ricalcola questo valore a runtime.

**Returns:**
long
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCommand() {#getCommand--}
```
public String getCommand()
```


La stringa di comando utilizzata per interrogare i dati dalla fonte dati.

**Returns:**
java.lang.String
### getConnectionID() {#getConnectionID--}
```
public long getConnectionID()
```


L'ID di connessione per l'oggetto DataConnection associato. Non esiste per le origini dati XML.

**Returns:**
long
### getDataColumns() {#getDataColumns--}
```
public DataColumnCollection getDataColumns()
```


Contiene tutti gli elementi DataColumn in un data recordset.

**Returns:**
[DataColumnCollection](../../com.aspose.diagram/datacolumncollection)
### getID() {#getID--}
```
public long getID()
```


L'ID del data recordset, unico all'interno del documento.

**Returns:**
long
### getName() {#getName--}
```
public String getName()
```


Il nome visualizzato (o \"friendly\") del data recordset.

**Returns:**
java.lang.String
### getNextRowID() {#getNextRowID--}
```
public long getNextRowID()
```


Il prossimo ID riga Visio disponibile.

**Returns:**
long
### getOptions() {#getOptions--}
```
public int getOptions()
```


Opzioni da applicare al data recordset. I valori possibili possono essere qualsiasi combinazione di uno o più di quelli mostrati nella tabella seguente.

**Returns:**
int
### getPrimaryKeys() {#getPrimaryKeys--}
```
public ArrayList<String> getPrimaryKeys()
```


Identifica una o più colonne primary-key nel data recordset.

**Returns:**
java.util.ArrayList<java.lang.String>
### getRefreshConflicts() {#getRefreshConflicts--}
```
public RowCollection getRefreshConflicts()
```


Indica una riga nel data recordset collegata a una forma che è in conflitto dopo che il data recordset è stato aggiornato. RowID - Indica una riga nel data recordset collegata a una forma che è in conflitto dopo che il data recordset è stato aggiornato. ShapeID - ID della forma coinvolta nel conflitto. PageID - ID della pagina della forma coinvolta nel conflitto.

**Returns:**
[RowCollection](../../com.aspose.diagram/rowcollection)
### getRefreshInterval() {#getRefreshInterval--}
```
public long getRefreshInterval()
```


Frequenza (in minuti) con cui Visio aggiorna automaticamente il data recordset. Questo valore deve essere 1 o più.

**Returns:**
long
### getRefreshNoReconciliationUI() {#getRefreshNoReconciliationUI--}
```
public int getRefreshNoReconciliationUI()
```


Indica se l'interfaccia utente di riconciliazione dati deve essere disabilitata. True (1) per disabilitare l'interfaccia utente (UI). False (0) per abilitare l'UI.

**Returns:**
int
### getRefreshOverwriteAll() {#getRefreshOverwriteAll--}
```
public int getRefreshOverwriteAll()
```


Indica se sovrascrivere le modifiche dell'utente agli elementi di dati della forma nelle forme collegate ai dati quando il data recordset è aggiornato.

**Returns:**
int
### getReplaceLinks() {#getReplaceLinks--}
```
public int getReplaceLinks()
```


Definisce come i collegamenti shape-data vengono gestiti quando le forme vengono copiate o tagliate. 1 per sostituire i collegamenti esistenti nella forma di destinazione. 0 per mantenere i collegamenti esistenti nella forma di destinazione. Se questo attributo è assente, Visio chiede all'utente se sostituire i collegamenti durante la copia o il taglio.

**Returns:**
int
### getRowMaps() {#getRowMaps--}
```
public RowCollection getRowMaps()
```


Mappa una riga del data-recordset a una forma. RowID - ID della riga, unico all'interno del data recordset. ShapeID - ID della forma collegata ai dati nella riga del data-recordset identificata da RowID. PageID - ID della pagina della forma collegata ai dati nella riga del data-recordset identificata da RowID.

**Returns:**
[RowCollection](../../com.aspose.diagram/rowcollection)
### getRowOrder() {#getRowOrder--}
```
public int getRowOrder()
```


Indica se utilizzare l'ordine delle righe nel data recordset come chiave primaria. True (1) se gli ID delle righe sono determinati dall'ordine delle righe. False (0) se gli ID delle righe sono determinati dai valori nelle colonne della chiave primaria del data recordset.

**Returns:**
int
### getTimeRefreshed() {#getTimeRefreshed--}
```
public DateTime getTimeRefreshed()
```


La data e l'ora in cui il data recordset è stato aggiornato l'ultima volta.

**Returns:**
[DateTime](../../com.aspose.diagram/datetime)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### refresh(int connectionType) {#refresh-int-}
```
public void refresh(int connectionType)
```


Esegue la stringa di query associata al DataRecordset connesso (non basato su XML) e aggiorna le forme collegate con i nuovi dati dalla fonte dati restituiti dalla query.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| connectionType | int | Il tipo di provider che verrà utilizzato per connectionAspose.Diagram.Manipulation.DataConnectionType. |

### setADOData(String value) {#setADOData-java.lang.String-}
```
public void setADOData(String value)
```


Per la descrizione di questa proprietà, vedere [getADOData()](../../com.aspose.diagram/datarecordset\#getADOData--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setChecksum(long value) {#setChecksum-long-}
```
public void setChecksum(long value)
```


Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getChecksum() & 0xFFFFFFFFL)\}

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | long |  |

### setCommand(String value) {#setCommand-java.lang.String-}
```
public void setCommand(String value)
```


Per la descrizione di questa proprietà, vedere [getCommand()](../../com.aspose.diagram/datarecordset\#getCommand--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setConnectionID(long value) {#setConnectionID-long-}
```
public void setConnectionID(long value)
```


Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getConnectionID() & 0xFFFFFFFFL)\}

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | long |  |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getID() & 0xFFFFFFFFL)\}

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | long |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Per la descrizione di questa proprietà, vedere [getName()](../../com.aspose.diagram/datarecordset\#getName--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setNextRowID(long value) {#setNextRowID-long-}
```
public void setNextRowID(long value)
```


Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getNextRowID() & 0xFFFFFFFFL)\}

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | long |  |

### setOptions(int value) {#setOptions-int-}
```
public void setOptions(int value)
```


Per la descrizione di questa proprietà, vedere [getOptions()](../../com.aspose.diagram/datarecordset\#getOptions--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setRefreshInterval(long value) {#setRefreshInterval-long-}
```
public void setRefreshInterval(long value)
```


Per la descrizione di questa proprietà, vedere \{@link DataRecordSet\#(getRefreshInterval() & 0xFFFFFFFFL)\}

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | long |  |

### setRefreshNoReconciliationUI(int value) {#setRefreshNoReconciliationUI-int-}
```
public void setRefreshNoReconciliationUI(int value)
```


Per la descrizione di questa proprietà, vedere [getRefreshNoReconciliationUI()](../../com.aspose.diagram/datarecordset\#getRefreshNoReconciliationUI--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setRefreshOverwriteAll(int value) {#setRefreshOverwriteAll-int-}
```
public void setRefreshOverwriteAll(int value)
```


Per la descrizione di questa proprietà, vedere [getRefreshOverwriteAll()](../../com.aspose.diagram/datarecordset\#getRefreshOverwriteAll--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setReplaceLinks(int value) {#setReplaceLinks-int-}
```
public void setReplaceLinks(int value)
```


Per la descrizione di questa proprietà, vedere [getReplaceLinks()](../../com.aspose.diagram/datarecordset\#getReplaceLinks--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setRowOrder(int value) {#setRowOrder-int-}
```
public void setRowOrder(int value)
```


Per la descrizione di questa proprietà, vedere [getRowOrder()](../../com.aspose.diagram/datarecordset\#getRowOrder--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setTimeRefreshed(DateTime value) {#setTimeRefreshed-com.aspose.diagram.DateTime-}
```
public void setTimeRefreshed(DateTime value)
```


Per la descrizione di questa proprietà, vedere [getTimeRefreshed()](../../com.aspose.diagram/datarecordset\#getTimeRefreshed--)

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [DateTime](../../com.aspose.diagram/datetime) |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

