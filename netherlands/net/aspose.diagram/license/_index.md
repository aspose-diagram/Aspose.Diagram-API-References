---
title: "Klasse License"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.License-klasse. Biedt methoden om het component te licentiëren"
type: docs
url: /nl/net/aspose.diagram/license/
---
## License class

Biedt methoden om de component te licentiëren.

```csharp
public class License
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [License](license/)() | Initialiseert een nieuw exemplaar van deze klasse. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [SetLicense](../../aspose.diagram/license/setlicense/#setlicense)(Stream) | Licentieert het component. |
| [SetLicense](../../aspose.diagram/license/setlicense/#setlicense_1)(string) | Licentieert het component. |

## Voorbeelden

In dit voorbeeld wordt geprobeerd een licentiebestand met de naam MyLicense.lic te vinden in de map die de component bevat, in de map die de aanroepende assembly bevat, in de map van de entry-assembly en vervolgens in de ingebedde resources van de aanroepende assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

het component-jar-bestand:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Zie ook

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


