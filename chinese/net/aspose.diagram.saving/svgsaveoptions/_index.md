---
title: "类 SVGSaveOptions"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Saving.SVGSaveOptions 类。允许在将图表页面渲染为 SVG 时指定额外选项"
type: docs
url: /zh/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

允许在将图表页面渲染为 SVG 时指定附加选项。

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | 初始化此类的新实例，可用于以 [`XPS`](../../aspose.diagram/savefileformat/) 格式保存文档。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 获取或设置将要保存的形状区域。 |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | 用户自定义的路径（URL）会保存在生成的 SVG 文件中用于图像。如果用户未定义，则使用当前目录。 |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 当图表中的字符是 Unicode 且未设置正确的字体值或本地未安装该字体时，它们可能在 PDF、图像或 XPS 中显示为方块。将 DefaultFont 设置为如 MingLiu 或 MS Gothic 等字体即可显示这些字符。 |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | 用于渲染 EMF 元文件的设置。 |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | 指定是否放大页面。 |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | 定义是否需要将矩形元素导出为 rect 标签。 |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | 定义是否需要导出参考线形状。 |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | 定义是否需要导出隐藏页面。 |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | 定义是否需要导出注释。 |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | 定义是否需要在矩阵中导出比例。 |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | 定义是否保存自定义线型模式。 |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | 定义是否单独保存图像。 |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | 获取或设置要渲染的页面的基于 0 的索引。默认值为 0。 |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 获取或设置生成图像的页面大小。可以是 [`PageSize`](../pagesize/) 或 null。 |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | 获取或设置一个值，用于确定生成图像的质量，仅在将页面保存为 `Jpeg` 格式时应用。默认值为 100 |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | 指定使用此保存选项对象时文档将保存的格式。 |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | 获取或设置要渲染的形状。默认计数为 0。 |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | 如果此属性为 true，生成的 SVG 将适配视口。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 获取或设置警告回调。 |

### 另请参阅

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


