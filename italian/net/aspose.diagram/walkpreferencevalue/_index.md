---
title: "Enum WalkPreferenceValue"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Aspose.Diagram.WalkPreferenceValue enum. Specifica se un'estremità di una forma 1D si sposta verso un punto di connessione orizzontale o verticale sulla forma a cui è incollata usando colla dinamica quando la forma viene spostata in una posizione ambigua"
type: docs
url: /it/net/aspose.diagram/walkpreferencevalue/
---
## WalkPreferenceValue enumeration

Specifica se un'estremità di una forma 1-D si sposta verso un punto di connessione orizzontale o verticale sulla forma a cui è incollata, usando colla dinamica, quando la forma viene spostata in una posizione ambigua.

```csharp
public enum WalkPreferenceValue
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| SideToSideConnections | `0` | Predefinito. Entrambe le estremità della forma 1-D si spostano verso punti di connessione orizzontali (connessioni laterali). |
| TopToSideOrBottomToSideConnections | `1` | Il punto iniziale della forma 1-D si sposta verso un punto di connessione verticale, e il punto finale si sposta verso un punto di connessione orizzontale (connessioni dall'alto al lato o dal basso al lato). |
| SideToTopOrSideToBottomConnections | `2` | Il punto iniziale della forma 1-D si sposta verso un punto di connessione orizzontale, e il punto finale si sposta verso un punto di connessione verticale (connessioni dal lato all'alto o dal lato al basso). |
| TopToBottomConnections | `3` | Entrambe le estremità della forma 1-D si spostano verso punti di connessione verticali (connessioni dall'alto al basso). |
| Undefined | `-2147483648` | Non definito. |

### Vedi anche

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


