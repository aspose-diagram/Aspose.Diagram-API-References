---
title: "类 SaveOptions"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Saving.SaveOptions 类。这是一个抽象基类，供允许用户在将图表保存为特定格式时指定其他选项的类使用"
type: docs
url: /zh/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

这是一个抽象基类，供允许用户在将图表保存为特定格式时指定附加选项的类使用。

```csharp
public abstract class SaveOptions
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 当图表中的字符是 Unicode 且未设置正确的字体值或本地未安装该字体时，它们可能在 PDF、图像或 XPS 中显示为方块。将 DefaultFont 设置为如 MingLiu 或 MS Gothic 等字体即可显示这些字符。 |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | 指定使用此保存选项对象时文档将保存的格式。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 获取或设置警告回调。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | 创建适用于指定保存格式的类的保存选项对象。 |

## 备注

SaveOptions 类的实例或任何派生类的实例会传递给流 Save 或字符串 Save 重载，以便用户在保存文档时定义自定义选项。

### 另请参阅

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


