---
title: "Classe XAMLSaveOptions"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.Saving.XAMLSaveOptions. Permet de spécifier des options supplémentaires lors du rendu des pages de diagramme en XAML"
type: docs
url: /fr/net/aspose.diagram.saving/xamlsaveoptions/
---
## XAMLSaveOptions class

Permet de spécifier des options supplémentaires lors du rendu des pages de diagramme en XAML.

```csharp
public class XAMLSaveOptions : SaveOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [XAMLSaveOptions](xamlsaveoptions/)() | Initialise une nouvelle instance de cette classe qui peut être utilisée pour enregistrer un document au format [`XAML`](../../aspose.diagram/savefileformat/). |

## Propriétés

| Nom | Description |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Lorsque les caractères du diagramme sont Unicode et ne sont pas définis avec la bonne police ou que la police n'est pas installée localement, ils peuvent apparaître sous forme de blocs dans le PDF, l'image ou le XPS. Définissez la propriété DefaultFont, par exemple MingLiu ou MS Gothic, pour afficher ces caractères. |
| [PageCount](../../aspose.diagram.saving/xamlsaveoptions/pagecount/) { get; set; } | Obtient ou définit le nombre de pages à rendre en XAML. La valeur par défaut est MaxValue, ce qui signifie que toutes les pages du diagramme seront rendues. |
| [PageIndex](../../aspose.diagram.saving/xamlsaveoptions/pageindex/) { get; set; } | Obtient ou définit l'index basé sur 0 de la première page à rendre. La valeur par défaut est 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xamlsaveoptions/saveforegroundpagesonly/) { get; set; } | Spécifie si toutes les pages seront enregistrées en image ou uniquement au premier plan. |
| override [SaveFormat](../../aspose.diagram.saving/xamlsaveoptions/saveformat/) { get; set; } | Spécifie le format dans lequel les pages de diagramme rendues seront enregistrées si cet objet d’options d’enregistrement est utilisé. Peut être uniquement [`XAML`](../../aspose.diagram/savefileformat/). |
| [StreamProvider](../../aspose.diagram.saving/xamlsaveoptions/streamprovider/) { get; set; } | Obtient ou définit le IStreamProvider pour l'exportation des objets. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Obtient ou définit le rappel d'avertissement. |

### Voir aussi

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


