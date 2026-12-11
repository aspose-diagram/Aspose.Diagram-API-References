---
title: "Classe Metered"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.Metered. Fornisce metodi per impostare la chiave a consumo"
type: docs
url: /it/net/aspose.diagram/metered/
---
## Metered class

Fornisce metodi per impostare la chiave misurata.

```csharp
public class Metered
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Metered](metered/)() | Inizializza una nuova istanza di questa classe. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | Ottiene il nome del prodotto |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | Imposta la chiave pubblica e privata a consumo. Se acquisti una licenza a consumo, all'avvio dell'applicazione questa API dovrebbe essere chiamata; normalmente è sufficiente. Tuttavia, se il caricamento dei dati di consumo fallisce continuamente e supera le 24 ore, la licenza verrà impostata allo stato di valutazione; per evitare tale caso, dovresti controllare regolarmente lo stato della licenza e, se è in stato di valutazione, chiamare nuovamente questa API. |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | Ottiene il credito di consumo |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | Ottiene la dimensione del file di consumo |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | Verifica se il consumo è licenziato |

## Esempi

In questo esempio, verrà tentato di impostare la chiave pubblica e privata a consumo

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

il file jar del componente:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Vedi anche

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


