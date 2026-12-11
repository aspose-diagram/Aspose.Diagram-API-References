---
title: "类 ImageSaveOptions"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Saving.ImageSaveOptions 类。允许在将图表页面渲染为图像时指定其他选项"
type: docs
url: /zh/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

允许在将图表页面渲染为图像时指定附加选项。

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | 初始化此类的新实例，可用于将渲染的图像保存为 [`Tiff`](../../aspose.diagram/savefileformat/)、[`Png`](../../aspose.diagram/savefileformat/)、[`Bmp`](../../aspose.diagram/savefileformat/)、[`Emf`](../../aspose.diagram/savefileformat/) 或 [`Jpeg`](../../aspose.diagram/savefileformat/) 格式。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 获取或设置将要保存的形状区域。 |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | 指定合成期间使用的质量级别。 |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | 此参数类似于 scale，但不影响生成图像的大小。 |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 当图表中的字符是 Unicode 且未设置正确的字体值或本地未安装该字体时，它们可能在 PDF、图像或 XPS 中显示为方块。将 DefaultFont 设置为如 MingLiu 或 MS Gothic 等字体即可显示这些字符。 |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | 用于渲染 EMF 元文件的设置。 |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | 指定是否放大页面。 |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | 定义是否需要导出参考线形状。 |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | 定义是否需要导出隐藏页面。 |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | 获取或设置生成图像的亮度。 |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | 获取或设置生成图像的颜色模式。 |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | 获取或设置生成图像的对比度。 |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | 指定在对图像进行缩放或旋转时使用的算法。 |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | 定义是否需要导出注释。 |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | 获取或设置决定生成 JPEG 图像质量的值。 |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | 获取或设置保存为多页 TIFF 文件时要渲染的页数。默认是 MaxValue，表示将渲染图表的所有页面。 |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | 获取或设置要渲染的第一页的基于 0 的索引。默认值为 0。 |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 获取或设置生成图像的页面大小。可以是 [`PageSize`](../pagesize/) 或 null。 |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | 获取或设置指定渲染过程中像素偏移方式的值。 |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | 获取或设置生成图像的分辨率，单位为每英寸点数。 |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | 指定保存区域是否与 PDF 相同。 |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | 指定是否将所有页面保存为图像或仅保存前景。 |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | 指定在使用此保存选项对象时渲染的图表页面将保存的格式。可以是 [`Tiff`](../../aspose.diagram/savefileformat/)、[`Png`](../../aspose.diagram/savefileformat/)、[`Bmp`](../../aspose.diagram/savefileformat/)、[`Emf`](../../aspose.diagram/savefileformat/) 或 [`Jpeg`](../../aspose.diagram/savefileformat/)。 |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | 获取或设置生成图像的缩放因子。 |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | 获取或设置要渲染的形状。默认计数为 0。 |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | 指定是否对线条、曲线以及填充区域的边缘应用平滑（抗锯齿）。 |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | 获取或设置保存生成图像为 TIFF 格式时使用的压缩类型。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 获取或设置警告回调。 |

### 另请参阅

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


