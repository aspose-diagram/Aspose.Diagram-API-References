---
title: "类 DiagramSaveOptions"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Saving.DiagramSaveOptions 类。可用于在将图表保存为 Visio VDXVSX 格式时指定其他选项。"
type: docs
url: /zh/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

可用于在将图表保存为 Visio (VDX\VSX) 格式时指定附加选项。

```csharp
public class DiagramSaveOptions : SaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | 初始化此类的新实例，可用于将图表保存为 VDX 格式。 |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | 初始化此类的新实例，可用于将图表保存为 VDX 或 VSX 格式。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | 定义是否需要放大页面以适应绘图内容。 |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 当图表中的字符是 Unicode 且未设置正确的字体值或本地未安装该字体时，它们可能在 PDF、图像或 XPS 中显示为方块。将 DefaultFont 设置为如 MingLiu 或 MS Gothic 等字体即可显示这些字符。 |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | 指定使用此保存选项对象时渲染的图表将保存的格式。可以是 [`VDX`](../../aspose.diagram/savefileformat/) 或 [`VSX`](../../aspose.diagram/savefileformat/)。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 获取或设置警告回调。 |

## 备注

目前仅提供 SaveFormat 属性，但未来将添加其他选项。

### 另请参阅

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


