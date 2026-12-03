---
title: "Klass RelEllipticalArcTo"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.RelEllipticalArcTo-klass. Innehåller element som specificerar information om en elliptisk båge. Koordinater anges som relativa koordinater"
type: docs
url: /sv/net/aspose.diagram/relellipticalarcto/
---
## RelEllipticalArcTo class

Innehåller element som specificerar information om en elliptisk båge.Koordinater anges som relativa koordinater.

```csharp
public class RelEllipticalArcTo : Coordinate
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [RelEllipticalArcTo](relellipticalarcto/)() | Skapar en instans av klassen [`EllipticalArcTo`](../ellipticalarcto/). |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [A](../../aspose.diagram/relellipticalarcto/a/) { get; set; } | x-koordinaten för bågens kontrollpunkt. Kontrollpunkten bör placeras ungefär halvvägs mellan bågens start- och slutvertexer. Annars kan bågen växa till en extrem storlek för att passera genom kontrollpunkten, med oförutsägbara resultat. |
| [B](../../aspose.diagram/relellipticalarcto/b/) { get; set; } | y-koordinaten för en bågs kontrollpunkt. |
| [C](../../aspose.diagram/relellipticalarcto/c/) { get; set; } | Vinkeln på en bågs huvudaxel i förhållande till förälderns x-axel. |
| [D](../../aspose.diagram/relellipticalarcto/d/) { get; set; } | Förhållandet mellan en bågs huvudaxel och dess sekundära axel. Trots den vanliga betydelsen av dessa ord behöver huvudaxeln inte vara större än den sekundära axeln, så detta förhållande behöver inte vara större än 1. Att sätta detta element till ett värde mindre än eller lika med 0 eller större än 1000 kan leda till oförutsägbara resultat. |
| override [Del](../../aspose.diagram/relellipticalarcto/del/) { get; set; } | En flagga som indikerar om elementet har raderats lokalt. Ett värde på 1 indikerar att elementet raderades lokalt. |
| override [IX](../../aspose.diagram/relellipticalarcto/ix/) { get; set; } | Det nollbaserade indexet för elementet inom dess förälderelement. |
| [X](../../aspose.diagram/relellipticalarcto/x/) { get; set; } | X-koordinaten för den avslutande vertexen av en elliptisk båge. |
| [Y](../../aspose.diagram/relellipticalarcto/y/) { get; set; } | Y-koordinaten för den avslutande vertexen av en elliptisk båge. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../aspose.diagram/coordinate/clone/)() | Skapar en djup kopia av detta objekt. |

### Se även

* class [Coordinate](../coordinate/)
* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


