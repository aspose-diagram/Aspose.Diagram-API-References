---
title: "Enum GluedShapesFlags"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Aspose.Diagram.GluedShapesFlags enum. Specifica le costanti che identificano quali forme restituire in base alla dimensionalità e alla direzionalità dei punti di connessione incollati a una forma particolare passata al metodo Shape.GluedShapes"
type: docs
url: /it/net/aspose.diagram/gluedshapesflags/
---
## GluedShapesFlags enumeration

Specifica le costanti che identificano quali forme restituire, in base alla dimensionalità e alla direzionalità dei punti di connessione incollati a una forma particolare; passate al metodo Shape.GluedShapes.

```csharp
public enum GluedShapesFlags
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| GluedShapesAll1D | `0` | Restituisce gli ID di tutte le forme 1-D incollate a questa forma. |
| GluedShapesIncoming1D | `1` | Restituisce gli ID delle forme 1-D i cui punti finali sono incollati a questa forma. |
| GluedShapesOutgoing1D | `2` | Restituisce gli ID delle forme 1-D i cui punti iniziali sono incollati a questa forma. |
| GluedShapesAll2D | `3` | Restituisce tutte le forme 2-D incollate a questa forma e tutte le forme 2-D a cui questa forma è incollata. |
| GluedShapesIncoming2D | `4` | Se l'oggetto sorgente è una forma 1-D, restituisce gli ID della forma 2-D a cui è incollato il punto iniziale. Se l'oggetto sorgente è una forma 2-D, restituisce gli ID delle forme 2-D incollate a questa forma. |
| GluedShapesOutgoing2D | `5` | Se l'oggetto sorgente è una forma 1-D, restituisce gli ID della forma 2-D a cui è incollato il punto finale. Se l'oggetto sorgente è una forma 2-D, restituisce gli ID delle forme 2-D a cui questa forma è incollata. |

### Vedi anche

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


