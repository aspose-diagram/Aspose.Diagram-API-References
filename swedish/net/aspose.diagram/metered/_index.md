---
title: "Klass Metered"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Metered klass. Tillhandahåller metoder för att ange mätt nyckel"
type: docs
url: /sv/net/aspose.diagram/metered/
---
## Metered class

Tillhandahåller metoder för att ställa in en mätt nyckel.

```csharp
public class Metered
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Metered](metered/)() | Initierar en ny instans av denna klass. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | Hämtar produktnamn |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | Ställer in mätt offentlig och privat nyckel. Om du köper en mätt licens, bör detta API anropas när applikationen startas; normalt räcker detta. Men om uppladdning av konsumtionsdata alltid misslyckas och överstiger 24 timmar, kommer licensen att sättas till utvärderingsstatus. För att undvika detta bör du regelbundet kontrollera licensstatusen; om den är i utvärderingsstatus, anropa detta API igen. |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | Hämtar konsumtionskredit |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | Hämtar konsumtionsfilens storlek |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | Kontrollera om mätt är licensierad |

## Exempel

I det här exemplet kommer ett försök att ställa in mätt offentlig och privat nyckel att göras

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

komponentens jar-fil:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Se även

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


