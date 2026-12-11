---
title: "类 XPSSaveOptions"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Saving.XPSSaveOptions 类。允许在将图表页面渲染为 XPS 时指定其他选项"
type: docs
url: /zh/net/aspose.diagram.saving/xpssaveoptions/
---
## XPSSaveOptions class

允许在将图表页面渲染为 XPS 时指定其他选项。

```csharp
public class XPSSaveOptions : SaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [XPSSaveOptions](xpssaveoptions/)() | 初始化此类的新实例，可用于以 [`XPS`](../../aspose.diagram/savefileformat/) 格式保存文档。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 当图表中的字符是 Unicode 且未设置正确的字体值或本地未安装该字体时，它们可能在 PDF、图像或 XPS 中显示为方块。将 DefaultFont 设置为如 MingLiu 或 MS Gothic 等字体即可显示这些字符。 |
| [ExportHiddenPage](../../aspose.diagram.saving/xpssaveoptions/exporthiddenpage/) { get; set; } | 定义是否需要导出隐藏页面。 |
| [PageCount](../../aspose.diagram.saving/xpssaveoptions/pagecount/) { get; set; } | 获取或设置在 XPS 中渲染的页面数量。默认值为 MaxValue，表示将渲染图表的所有页面。 |
| [PageIndex](../../aspose.diagram.saving/xpssaveoptions/pageindex/) { get; set; } | 获取或设置要渲染的第一页的基于 0 的索引。默认值为 0。 |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xpssaveoptions/saveforegroundpagesonly/) { get; set; } | 指定是否将所有页面保存为图像或仅保存前景。 |
| override [SaveFormat](../../aspose.diagram.saving/xpssaveoptions/saveformat/) { get; set; } | 指定使用此保存选项对象时渲染的图表页面将保存的格式。只能是 [`XPS`](../../aspose.diagram/savefileformat/)。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 获取或设置警告回调。 |

### 另请参阅

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


