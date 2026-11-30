---
title: "Classe DiagramSaveOptions"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Classe Aspose.Diagram.Saving.DiagramSaveOptions. Peut être utilisée pour spécifier des options supplémentaires lors de l'enregistrement d'un diagramme au format Visio VDXVSX."
type: docs
url: /fr/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

Peut être utilisé pour spécifier des options supplémentaires lors de l'enregistrement d'un diagramme au format Visio (VDX\VSX).

```csharp
public class DiagramSaveOptions : SaveOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | Initialise une nouvelle instance de cette classe qui peut être utilisée pour enregistrer un diagramme au format VDX. |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | Initialise une nouvelle instance de cette classe qui peut être utilisée pour enregistrer un diagramme au format VDX ou VSX. |

## Propriétés

| Nom | Description |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | Définit s'il faut agrandir la page pour faire tenir le contenu du dessin ou non. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | Lorsque les caractères du diagramme sont Unicode et ne sont pas définis avec la bonne police ou que la police n'est pas installée localement, ils peuvent apparaître sous forme de blocs dans le PDF, l'image ou le XPS. Définissez la propriété DefaultFont, par exemple MingLiu ou MS Gothic, pour afficher ces caractères. |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | Spécifie le format dans lequel le diagramme rendu sera enregistré si cet objet d'options d'enregistrement est utilisé. Peut être [`VDX`](../../aspose.diagram/savefileformat/) ou [`VSX`](../../aspose.diagram/savefileformat/). |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Obtient ou définit le rappel d'avertissement. |

## Remarques

Pour le moment, ne fournit que la propriété SaveFormat, mais d'autres options seront ajoutées à l'avenir.

### Voir aussi

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


