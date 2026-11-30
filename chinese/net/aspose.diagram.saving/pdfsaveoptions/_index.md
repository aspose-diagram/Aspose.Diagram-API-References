---
title: "类 PdfSaveOptions"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Saving.PdfSaveOptions 类。允许在将图表页面渲染为 PDF 时指定其他选项"
type: docs
url: /zh/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

允许在将图表页面渲染为 PDF 时指定附加选项。

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | 初始化此类的新实例，可用于将文档保存为 [`Pdf`](../../aspose.diagram/savefileformat/) 格式。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 获取或设置将要保存的形状区域。 |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | 获取并设置 [`PdfBookmarkEntry`](../pdfbookmarkentry/) 对象。 |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | 生成的 PDF 文档的期望符合级别。默认是 Pdf15。 |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 当图表中的字符是 Unicode 且未设置正确的字体值或本地未安装该字体时，它们可能在 PDF、图像或 XPS 中显示为方块。将 DefaultFont 设置为如 MingLiu 或 MS Gothic 等字体即可显示这些字符。 |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | 获取或设置数字签名详细信息。如果未设置，则不会执行签名。 |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | 用于渲染 EMF 元文件的设置。 |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | 获取或设置加密详细信息。如果未设置，则不会执行加密。 |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | 指定是否放大页面。 |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | 定义是否需要导出参考线形状。 |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | 定义是否需要导出隐藏页面。 |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | 获取或设置生成图像的水平分辨率（每英寸点数）。适用于除 Emf 格式图像之外的图像生成方法。 |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | 定义是否需要导出注释。 |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | 指定图像的 JPEG 压缩质量（如果使用 JPEG 压缩）。默认值为 95。 |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | 获取或设置在 PDF 中渲染的页数。默认是 MaxValue，表示将渲染图表的所有页。 |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | 获取或设置要渲染的第一页的基于 0 的索引。默认值为 0。 |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | 控制/指示页面保存过程的进度。 |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 获取或设置生成图像的页面大小。可以是 [`PageSize`](../pagesize/) 或 null。 |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | 指定是否将所有页面保存为图像或仅保存前景。 |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | 指定在使用此保存选项对象时渲染的图表页面将保存的格式。只能是[`PDF`](../../aspose.diagram/savefileformat/)。 |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | 获取或设置要渲染的形状。默认计数为 0。 |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | 定义是否根据页面设置将图表拆分为多页。 |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | 指定除图像之外所有内容流使用的压缩类型。默认是 Flate。 |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | 获取或设置生成图像的垂直分辨率，单位为每英寸点数。适用于除 Emf 格式图像之外的生成图像方法。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 获取或设置警告回调。 |

### 另请参阅

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


