---
title: "Classe RelEllipticalArcTo"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.RelEllipticalArcTo. Contiene elementi che specificano informazioni su un arco ellittico. Le coordinate sono specificate come coordinate relative."
type: docs
url: /it/net/aspose.diagram/relellipticalarcto/
---
## RelEllipticalArcTo class

Contiene elementi che specificano informazioni su un arco ellittico.Coordinate sono specificate come coordinate relative.

```csharp
public class RelEllipticalArcTo : Coordinate
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [RelEllipticalArcTo](relellipticalarcto/)() | Crea un'istanza della classe [`EllipticalArcTo`](../ellipticalarcto/). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [A](../../aspose.diagram/relellipticalarcto/a/) { get; set; } | La coordinata x del punto di controllo dell'arco. Il punto di controllo è posizionato idealmente a circa metà strada tra i vertici iniziale e finale dell'arco. Altrimenti, l'arco potrebbe ingrandirsi in modo estremo per passare attraverso il punto di controllo, con risultati imprevedibili. |
| [B](../../aspose.diagram/relellipticalarcto/b/) { get; set; } | La coordinata y del punto di controllo di un arco. |
| [C](../../aspose.diagram/relellipticalarcto/c/) { get; set; } | L'angolo dell'asse maggiore di un arco rispetto all'asse x del suo genitore. |
| [D](../../aspose.diagram/relellipticalarcto/d/) { get; set; } | Il rapporto dell'asse maggiore di un arco rispetto al suo asse minore. Nonostante il significato usuale di queste parole, l'asse maggiore non deve necessariamente essere maggiore dell'asse minore, quindi questo rapporto non deve necessariamente essere maggiore di 1. Impostare questo elemento a un valore minore o uguale a 0 o maggiore di 1000 può portare a risultati imprevedibili. |
| override [Del](../../aspose.diagram/relellipticalarcto/del/) { get; set; } | Un flag che indica se l'elemento è stato eliminato localmente. Un valore di 1 indica che l'elemento è stato eliminato localmente. |
| override [IX](../../aspose.diagram/relellipticalarcto/ix/) { get; set; } | L'indice basato su zero dell'elemento all'interno del suo elemento padre. |
| [X](../../aspose.diagram/relellipticalarcto/x/) { get; set; } | La coordinata x del vertice finale di un arco ellittico. |
| [Y](../../aspose.diagram/relellipticalarcto/y/) { get; set; } | La coordinata y del vertice finale di un arco ellittico. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../aspose.diagram/coordinate/clone/)() | Crea una copia profonda di questa istanza. |

### Vedi anche

* class [Coordinate](../coordinate/)
* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


