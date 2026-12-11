---
title: "Class Window"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.Window class. Representerar ett öppet fönster i en Microsoft Visio‑instans. Detta element innehåller information som behövs för att exakt återskapa ett användargränssnittsfönster i applikationsarbetsytan när DatadiagramML‑filen öppnas av Visio."
type: docs
url: /sv/net/aspose.diagram/window/
---
## Window class

Representerar ett öppet fönster i en Microsoft Visio‑instans. Detta element innehåller information som behövs för att exakt återskapa ett användargränssnittsfönster i applikationsarbetsytan när DatadiagramML‑filen först öppnas av Visio.

```csharp
public class Window
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Window](window/)() | Konstruktor. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | ID för behållare: Page, Sheet eller Master. Endast relevant och nödvändig om ContainerType är angivet. |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | Kan vara ett av följande värden: Document, Page eller Master. Endast relevant när WindowType anges som Drawing eller Sheet. |
| [Document](../../aspose.diagram/window/document/) { get; set; } | Filsökväg för dokumentet som visas i detta fönster. Detta attribut är relevant för fönster där WindowType är angivet som Stencil. |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | Anger om den dynamiska rutnätsfunktionen är aktiverad för ett dokument eller fönster. |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | Anger de objekt som former limmas till när lim är aktiverat i dokumentet. |
| [ID](../../aspose.diagram/window/id/) { get; set; } | Det unika ID:t för elementet inom dess överordnade element. |
| [Master](../../aspose.diagram/window/master/) { get; set; } | Master‑ID om detta fönster visar en master. |
| [Page](../../aspose.diagram/window/page/) { get; set; } | Sid‑ID om detta fönster visar en sida. Endast relevant när WindowType är angivet som Drawing och ContainerType är angivet som Page. |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | ID för fönster där detta stencil‑fönster är inbäddat. Endast relevant när WindowType är angivet som Stencil. |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | Skrivskyddsflagga om detta stencil inte är ett dokumentstencil. |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | ID för blad i behållare. Relevant endast när Container anges som Sheet. |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | Anger om anslutningspunkter visas i ett fönster. |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | Anger om ett rutnät visas i ritfönstret. |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | Anger om hjälplinjer visas i ritfönstret. |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | Anger om sidbrytningar visas i ett fönster. |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | Anger om linjaler visas i ritfönstret. |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | Innehåller en samling SnapAngle-element. |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | Anger om en specifik snap‑tilläggsinställning är aktiverad eller inaktiverad för det aktiva fönstret. Värdet kan vara en summa av värdena i följande tabell. |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | Anger de objekt som former fäster sig vid när fästning är aktiv i fönstret. Värdet kan vara en summa av värdena i följande tabell. |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | Anger gruppen av sammanslagna stencil-fönster som fönstret är medlem i. Detta attribut är endast relevant för Window-element vars WindowType-attribut är Stencil, och endast om stencil-fönstret är en del av en sammanslagen grupp av stencil-fönster. Alla stencil-fönster som är en del av samma sammanslagna grupp har samma StencilGroup-elementvärde. |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | Innehåller ett heltal som anger den relativa positionen för ett stencil inom en grupp i ett fönster. |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | Anger bredden på sidflikskontrollen i ett ritfönster (som en bråkdel av den totala bredden på ritfönstret). |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | Valfri dubbel. |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | Valfri dubbel. |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | Valfri dubbel. |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | Höjd på fönsterrektangeln. |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | Vänsterkoordinat för fönsterrektangeln. |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | Detta attribut kan vara en summa av följande värden. |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | Övre koordinat för fönsterrektangeln. |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | Ett uppräknat värde som kan vara ett av följande: Drawing, Sheet, Stencil eller Icon. Ett Window-element med WindowType='Stencil' måste förekomma efter dess överordnade ritfönster (WindowType='Drawing') och före alla andra ritfönsterelement. |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | Bredd på fönsterrektangeln. |

### Se även

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


