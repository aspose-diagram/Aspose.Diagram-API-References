---
title: "Klasse SaveOptions"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Saving.SaveOptions klasse. Dit is een abstracte basisklasse voor klassen die de gebruiker in staat stellen extra opties op te geven bij het opslaan van een diagram in een specifiek formaat"
type: docs
url: /nl/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

Dit is een abstracte basisklasse voor klassen die de gebruiker toestaan extra opties op te geven bij het opslaan van een diagram in een specifiek formaat.

```csharp
public abstract class SaveOptions
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Wanneer tekens in het diagram Unicode zijn en niet met de juiste lettertypewaarde zijn ingesteld of het lettertype niet lokaal is geïnstalleerd, kunnen ze als blok verschijnen in pdf, afbeelding of XPS. Stel het DefaultFont in, zoals MingLiu of MS Gothic, om deze tekens weer te geven. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Specificeert het formaat waarin het document wordt opgeslagen als dit opslaanopties‑object wordt gebruikt. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Haalt op of stelt de waarschuwingscallback in. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | Maakt een opslaanopties‑object aan van een klasse die geschikt is voor het opgegeven opslaanformaat. |

## Opmerkingen

Een instantie van de SaveOptions‑klasse of een afgeleide klasse wordt doorgegeven aan de stream‑Save‑ of string‑Save‑overloads zodat de gebruiker aangepaste opties kan definiëren bij het opslaan van een document.

### Zie ook

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


