---
title: Class DXFSaveOptions
second_title: Aspose.Diagram for .NET API Reference
description: Aspose.Diagram.Saving.DXFSaveOptions class. Allows to specify additional options when rendering diagram pages to DXF
type: docs
url: /net/aspose.diagram.saving/dxfsaveoptions/
---
## DXFSaveOptions class

Allows to specify additional options when rendering diagram pages to DXF.

```csharp
public class DXFSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [DXFSaveOptions](dxfsaveoptions/)() | Initializes a new instance of this class that can be used to save a document in the [`XPS`](../../aspose.diagram/savefileformat/) format. |

## Properties

| Name | Description |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | When characters in the diagram are unicode and not be set with correct font value or the font is not installed locally, they may appear as block in pdf, image or XPS. Set the DefaultFont such as MingLiu or MS Gothic to show these characters. |
| [PageCount](../../aspose.diagram.saving/dxfsaveoptions/pagecount/) { get; set; } | Gets or sets the number of pages to render in XPS. Default is MaxValue which means all pages of the diagram will be rendered. |
| [PageIndex](../../aspose.diagram.saving/dxfsaveoptions/pageindex/) { get; set; } | Gets or sets the 0-based index of the first page to render. Default is 0. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/dxfsaveoptions/saveforegroundpagesonly/) { get; set; } | Specifies whether all pages will be saved in image or only foreground. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | Specifies the format in which the document will be saved if this save options object is used. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | Gets or sets warning callback. |

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


