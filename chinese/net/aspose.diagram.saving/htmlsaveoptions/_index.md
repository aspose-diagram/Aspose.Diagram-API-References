---
title: "类 HTMLSaveOptions"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Saving.HTMLSaveOptions 类。允许在将图表页面渲染为 HTML 时指定其他选项"
type: docs
url: /zh/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

允许在将图表页面渲染为 HTML 时指定附加选项。

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | 初始化此类的新实例，可用于以 [`HTML`](../../aspose.diagram/savefileformat/) 格式保存文档。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 获取或设置将要保存的形状区域。 |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 当图表中的字符是 Unicode 且未设置正确的字体值或本地未安装该字体时，它们可能在 PDF、图像或 XPS 中显示为方块。将 DefaultFont 设置为如 MingLiu 或 MS Gothic 等字体即可显示这些字符。 |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | 用于渲染 EMF 元文件的设置。 |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | 指定是否放大页面。 |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | 定义是否需要导出参考线形状。 |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | 定义是否需要导出隐藏页面。 |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | 定义是否需要导出注释。 |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | 获取或设置在 HTML 中渲染的页面数量。默认值为 MaxValue，表示将渲染图表的所有页面。 |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | 获取或设置要渲染的第一页的基于 0 的索引。默认值为 0。 |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 获取或设置生成图像的页面大小。可以是 [`PageSize`](../pagesize/) 或 null。 |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | 获取或设置生成的 HTML 的分辨率，单位为每英寸点数（dpi）。 |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | 指示是否将 HTML 保存为单个文件。默认值为 false。 |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | 指定是否将所有页面保存为图像或仅保存前景。 |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | 指定在使用此保存选项对象时渲染的图表页面将以何种格式保存。只能是[`HTML`](../../aspose.diagram/savefileformat/)。 |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | 定义是否需要导出标题。 |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | 指定是否保存工具栏，默认值为 true。 |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | 获取或设置要渲染的形状。默认计数为 0。 |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | 获取或设置用于导出对象的 IStreamProvider。 |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | 获取或设置在 HTML 中渲染的图表标题。如果 Title 为 null，则使用 Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) 作为标题。如果 Diagram.DocumentProperties.Title 为 null 或为空，则使用 Diagram 的文件名作为标题。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 获取或设置警告回调。 |

### 另请参阅

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


