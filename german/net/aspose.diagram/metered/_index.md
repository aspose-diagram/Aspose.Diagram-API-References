---
title: "Klasse Metered"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Metered Klasse. Stellt Methoden zum Festlegen des gemessenen Schlüssels bereit"
type: docs
url: /de/net/aspose.diagram/metered/
---
## Metered class

Stellt Methoden zum Festlegen des gemessenen Schlüssels bereit.

```csharp
public class Metered
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Metered](metered/)() | Initialisiert eine neue Instanz dieser Klasse. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | Liefert den Produktnamen |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | Setzt den öffentlichen und privaten gemessenen Schlüssel. Wenn Sie eine gemessene Lizenz erwerben, sollte diese API beim Start der Anwendung aufgerufen werden; normalerweise reicht das aus. Wenn jedoch das Hochladen der Verbrauchsdaten ständig fehlschlägt und 24 Stunden überschreitet, wird die Lizenz auf den Evaluierungsstatus gesetzt. Um einen solchen Fall zu vermeiden, sollten Sie regelmäßig den Lizenzstatus prüfen; ist er im Evaluierungsstatus, rufen Sie diese API erneut auf. |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | Liefert das Verbrauchsguthaben |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | Liefert die Dateigröße des Verbrauchs |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | Überprüft, ob gemessen lizenziert ist |

## Beispiele

In diesem Beispiel wird versucht, den öffentlichen und privaten gemessenen Schlüssel zu setzen

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

die Komponenten‑Jar‑Datei:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Siehe auch

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


