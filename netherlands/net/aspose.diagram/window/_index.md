---
title: "Class Window"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Aspose.Diagram.Window class. Vertegenwoordigt een geopend venster in een Microsoft Visio‑instantie. Dit element bevat de informatie die nodig is om een gebruikersinterface‑venster precies te reproduceren in de toepassingswerkruimte wanneer het DatadiagramML‑bestand voor het eerst door Visio wordt geopend."
type: docs
url: /nl/net/aspose.diagram/window/
---
## Window class

Stelt een geopend venster voor in een Microsoft Visio‑instantie. Dit element bevat de informatie die nodig is om een gebruikersinterface‑venster precies opnieuw te creëren in de toepassingswerkruimte wanneer het DatadiagramML‑bestand voor het eerst door Visio wordt geopend.

```csharp
public class Window
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Window](window/)() | Constructor. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | ID van container: Page, Sheet of Master. Alleen relevant en noodzakelijk als ContainerType is gespecificeerd. |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | Kan een van de volgende waarden zijn: Document, Page of Master. Alleen relevant wanneer WindowType is opgegeven als Drawing of Sheet. |
| [Document](../../aspose.diagram/window/document/) { get; set; } | Bestandspad van het document dat in dit venster wordt weergegeven. Dit attribuut is relevant voor vensters waarvan WindowType is gespecificeerd als Stencil. |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | Specificeert of de dynamische rasterfunctie is ingeschakeld voor een document of venster. |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | Specificeert de objecten waaraan vormen worden gehecht wanneer lijmen is ingeschakeld in het document. |
| [ID](../../aspose.diagram/window/id/) { get; set; } | De unieke ID van het element binnen het bovenliggende element. |
| [Master](../../aspose.diagram/window/master/) { get; set; } | Master‑ID als dit venster een master weergeeft. |
| [Page](../../aspose.diagram/window/page/) { get; set; } | Pagina‑ID als dit venster een pagina weergeeft. Alleen relevant wanneer WindowType is gespecificeerd als Drawing en ContainerType als Page. |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | ID van het venster waarin dit stencil‑venster zich bevindt. Alleen relevant wanneer WindowType is gespecificeerd als Stencil. |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | Alleen-lezen vlag als deze stencil geen documentstencil is. |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | ID van blad in container. Alleen relevant wanneer Container is gespecificeerd als Blad. |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | Geeft aan of verbindingspunten worden weergegeven in een venster. |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | Geeft aan of een raster wordt weergegeven in het tekenvenster. |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | Geeft aan of hulplijnen worden weergegeven in het tekenvenster. |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | Geeft aan of pagina-einden worden weergegeven in een venster. |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | Geeft aan of linialen worden weergegeven in het tekenvenster. |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | Bevat een verzameling SnapAngle-elementen. |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | Specificeert of een specifieke snap-extensie-instelling is ingeschakeld of uitgeschakeld voor het actieve venster. De waarde kan een som van de waarden in de volgende tabel zijn. |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | Geeft de objecten aan waar vormen aan vastklikken wanneer vastklikken actief is in het venster. De waarde kan een som zijn van de waarden in de volgende tabel. |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | Geeft de groep van samengevoegde stencil-vensters aan waarvan het venster lid is. Dit attribuut is alleen relevant voor Window-elementen waarvan het WindowType-attribuut Stencil is, en alleen als het stencil-venster deel uitmaakt van een samengevoegde groep stencil-vensters. Alle stencil-vensters die deel uitmaken van dezelfde samengevoegde groep hebben dezelfde StencilGroup-elementwaarde. |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | Bevat een geheel getal dat de relatieve positie van een stencil binnen een groep in een venster aangeeft. |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | Geeft de breedte van de paginatabbladbesturing van een tekenvenster aan (als een fractie van de totale breedte van het tekenvenster). |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | Optionele double. |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | Optionele double. |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | Optionele double. |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | Hoogte van de vensterrechthoek. |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | Linker coördinaat van de vensterrechthoek. |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | Dit attribuut kan een som zijn van de volgende waarden. |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | Bovenste coördinaat van de vensterrechthoek. |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | Een genummerde waarde die een van de volgende kan zijn: Drawing, Sheet, Stencil, of Icon. Een Window-element met WindowType='Stencil' moet verschijnen na zijn bovenliggende tekenvenster (WindowType='Drawing') en vóór alle andere tekenvenster-elementen. |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | Breedte van de vensterrechthoek. |

### Zie ook

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


