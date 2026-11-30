---
title: "类 Master"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Master 类。包含定义文档 master 的元素。master 是模板（stencil）上的一种形状，您可以重复使用它来创建图纸。当您将形状从模板拖动到绘图页面时，该形状成为该 master 的实例，并且该 master 的本地副本会包含在文档中。"
type: docs
url: /zh/net/aspose.diagram/master/
---
## Master class

包含定义文档主控的元素。主控是您在模板上重复使用以创建图形的形状。当您将形状从模板拖动到绘图页面时，该形状成为该主控的实例，并且文档中会包含该主控的本地副本。

```csharp
public class Master : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Master](master/)() | 构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AlignName](../../aspose.diagram/master/alignname/) { get; set; } | 指定 stencil 窗口中 master 的文本是左对齐、右对齐还是居中。 |
| [BaseID](../../aspose.diagram/master/baseid/) { get; set; } | GUID（全局唯一标识符），用于跨文档标识该 master。 |
| [Connects](../../aspose.diagram/master/connects/) { get; } | 包含每两个形状之间连接的 Connect 元素。 |
| [Hidden](../../aspose.diagram/master/hidden/) { get; set; } | 指定 master 在用户界面中是否隐藏。 |
| [Icon](../../aspose.diagram/master/icon/) { get; set; } | 指定文档中 Master 或 MasterShortcut 元素的 MIME（多用途互联网邮件扩展）编码二进制图标（.ico 格式）。 |
| [IconSize](../../aspose.diagram/master/iconsize/) { get; set; } | 元素图标的大小。 |
| [IconUpdate](../../aspose.diagram/master/iconupdate/) { get; set; } | 指定图标是否自动从 master 本身生成。 |
| [ID](../../aspose.diagram/master/id/) { get; set; } | 元素在其父元素中的唯一 ID。 |
| [MatchByName](../../aspose.diagram/master/matchbyname/) { get; set; } | MatchByName 属性决定 Microsoft Visio 在将 master 实例拖放到绘图页面时，如何判断文档中是否已经存在该 master。它允许对文档 master 所做的更改应用于该 master 的新实例，即使这些实例是从独立的 stencil 文件中拖动的。 |
| [Name](../../aspose.diagram/master/name/) { get; set; } | 元素的名称。 |
| [NameU](../../aspose.diagram/master/nameu/) { get; set; } | 元素的通用名称。 |
| [PageSheet](../../aspose.diagram/master/pagesheet/) { get; } | 包含定义页面工作表的元素，适用于 Page 或 Master 元素。 |
| [PatternFlags](../../aspose.diagram/master/patternflags/) { get; set; } | PatternFlags 属性决定 master 是否表现为自定义模式。 |
| [Prompt](../../aspose.diagram/master/prompt/) { get; set; } | 元素的状态栏和工具提示提示。 |
| [Shapes](../../aspose.diagram/master/shapes/) { get; } | Shape 对象的集合。 |
| [UniqueID](../../aspose.diagram/master/uniqueid/) { get; set; } | 标识文档中母版的 GUID。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.diagram/master/clone/)() | 创建此实例的深拷贝。 |
| [Dispose](../../aspose.diagram/master/dispose/)() | 执行应用程序定义的任务，涉及释放、释放或重置非托管资源。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


