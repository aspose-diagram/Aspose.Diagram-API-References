---
title: "Class Window"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Aspose.Diagram.Window class. Rappresenta una finestra aperta in un'istanza di Microsoft Visio. Questo elemento contiene le informazioni necessarie per ricreare esattamente una finestra dell'interfaccia utente nello spazio di lavoro dell'applicazione quando il file DatadiagramML viene aperto inizialmente da Visio."
type: docs
url: /it/net/aspose.diagram/window/
---
## Window class

Rappresenta una finestra aperta in un'istanza di Microsoft Visio. Questo elemento contiene le informazioni necessarie per ricreare esattamente una finestra dell'interfaccia utente nello spazio di lavoro dell'applicazione quando il file DatadiagramML viene aperto inizialmente da Visio.

```csharp
public class Window
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Window](window/)() | Costruttore. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | ID del contenitore: Pagina, Foglio o Master. Rilevante e necessario solo se è specificato ContainerType. |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | Può essere uno dei seguenti valori: Document, Page o Master. Rilevante solo quando WindowType è specificato come Drawing o Sheet. |
| [Document](../../aspose.diagram/window/document/) { get; set; } | Percorso file del documento visualizzato in questa finestra. Questo attributo è rilevante per le finestre il cui WindowType è specificato come Stencil. |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | Specificare se la funzionalità della griglia dinamica è abilitata per un documento o una finestra. |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | Specifica gli oggetti a cui le forme si incollano quando l'incollaggio è abilitato nel documento. |
| [ID](../../aspose.diagram/window/id/) { get; set; } | L'ID univoco dell'elemento all'interno del suo elemento genitore. |
| [Master](../../aspose.diagram/window/master/) { get; set; } | ID del master se questa finestra sta visualizzando un master. |
| [Page](../../aspose.diagram/window/page/) { get; set; } | ID della pagina se questa finestra sta visualizzando una pagina. Rilevante solo quando WindowType è specificato come Drawing e ContainerType è specificato come Page. |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | ID della finestra in cui è contenuta questa finestra stencil. Rilevante solo quando WindowType è specificato come Stencil. |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | Flag di sola lettura se questo stencil non è uno stencil documento. |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | ID del foglio nel contenitore. Rilevante solo quando Container è specificato come Sheet. |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | Specifica se i punti di connessione sono mostrati in una finestra. |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | Specifica se una griglia è mostrata nella finestra di disegno. |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | Specifica se le guide sono mostrate nella finestra di disegno. |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | Specifica se le interruzioni di pagina sono mostrate in una finestra. |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | Specifica se i righelli sono mostrati nella finestra di disegno. |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | Contiene una raccolta di elementi SnapAngle. |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | Specifica se un'impostazione specifica dell'estensione di aggancio è abilitata o disabilitata per la finestra attiva. Il valore può essere una somma dei valori nella tabella seguente. |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | Specifica gli oggetti a cui le forme si agganciano quando l'aggancio è attivo nella finestra. Il valore può essere una somma dei valori nella tabella seguente. |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | Specifica il gruppo di finestre stencil unite di cui la finestra è membro. Questo attributo è rilevante solo per gli elementi Window il cui attributo WindowType è Stencil, e solo se la finestra stencil fa parte di un gruppo unito di finestre stencil. Tutte le finestre stencil che fanno parte dello stesso gruppo unito hanno lo stesso valore dell'elemento StencilGroup. |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | Contiene un intero che specifica la posizione relativa di uno stencil all'interno di un gruppo in una finestra. |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | Specifica la larghezza del controllo della scheda pagina di una finestra di disegno (come frazione della larghezza totale della finestra di disegno). |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | Double opzionale. |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | Double opzionale. |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | Double opzionale. |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | Altezza del rettangolo della finestra. |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | Coordinata sinistra del rettangolo della finestra. |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | Questo attributo può essere una somma dei seguenti valori. |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | Coordinata superiore del rettangolo della finestra. |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | Un valore enumerato che può essere uno dei seguenti: Drawing, Sheet, Stencil o Icon. Un elemento Window con WindowType='Stencil' deve apparire dopo la sua finestra di disegno padre (WindowType='Drawing') e prima di qualsiasi altro elemento finestra di disegno. |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | Larghezza del rettangolo della finestra. |

### Vedi anche

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


