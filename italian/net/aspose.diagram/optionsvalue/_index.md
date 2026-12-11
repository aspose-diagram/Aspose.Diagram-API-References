---
title: "Enum OptionsValue"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Aspose.Diagram.OptionsValue enum. Intero senza segno opzionale. Opzioni da applicare al recordset dei dati. I valori possibili possono essere qualsiasi combinazione di uno o più di quelli mostrati nella tabella seguente."
type: docs
url: /it/net/aspose.diagram/optionsvalue/
---
## OptionsValue enumeration

Intero senza segno opzionale. Opzioni da applicare al set di record dei dati. I valori possibili possono essere qualsiasi combinazione di uno o più di quelli mostrati nella tabella seguente.

```csharp
[Flags]
public enum OptionsValue
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| NoExternalDataUI | `1` | Impedisce che i dati nel recordset dei dati vengano visualizzati nella finestra Dati esterni. |
| NoAdvConfig | `4` | Limita il controllo che gli utenti hanno su come il recordset dei dati viene aggiornato nella finestra di dialogo Configura aggiornamento per il recordset dei dati. In particolare, gli utenti non possono modificare la chiave primaria né specificare quando i dati della forma devono essere sovrascritti; tuttavia, gli utenti possono impostare l'intervallo di aggiornamento e possono modificare l'origine dati. |
| NoRefreshUI | `2` | Impedisce che il recordset dei dati venga visualizzato nella finestra di dialogo Aggiorna dati. |
| NoLinkOnPaste | `10` | Non copia i collegamenti forma-dati negli Appunti quando le forme vengono copiate o tagliate. |
| DelayQuery | `8` | Non esegue la query stringa di comando fino alla prossima volta che il recordset dei dati viene aggiornato. |
| Undefined | `FFFFFFFF80000000` | Non definito. |

### Vedi anche

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


