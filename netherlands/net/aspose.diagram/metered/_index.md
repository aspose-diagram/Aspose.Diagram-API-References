---
title: "Klasse Metered"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Metered klasse. Biedt methoden om de metered-sleutel in te stellen"
type: docs
url: /nl/net/aspose.diagram/metered/
---
## Metered class

Biedt methoden om een gemeten sleutel in te stellen.

```csharp
public class Metered
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Metered](metered/)() | Initialiseert een nieuw exemplaar van deze klasse. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | Haalt productnaam op |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | Stelt de metered publieke en private sleutel in. Als u een metered-licentie aanschaft, moet deze API worden aangeroepen bij het starten van de applicatie; normaal gesproken is dit voldoende. Echter, als het steeds mislukt om verbruiksgegevens te uploaden en 24 uur wordt overschreden, wordt de licentie op evaluatiestatus gezet. Om zo'n geval te voorkomen, dient u regelmatig de licentiestatus te controleren; als deze op evaluatiestatus staat, roept u deze API opnieuw aan. |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | Haalt verbruikskrediet op |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | Haalt bestandsgrootte van verbruik op |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | Controleer of metered gelicentieerd is |

## Voorbeelden

In dit voorbeeld wordt geprobeerd de metered publieke en private sleutel in te stellen

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

het component-jar-bestand:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Zie ook

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


