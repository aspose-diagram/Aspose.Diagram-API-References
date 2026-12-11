---
title: "类 EventItem"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.EventItem 类。封装事件代码。EventItem 元素可以触发两种操作：运行插件或向调用程序发送事件通知"
type: docs
url: /zh/net/aspose.diagram/eventitem/
---
## EventItem class

封装事件代码。EventItem 元素可以触发两种操作：运行插件，或向调用程序发送事件通知。

```csharp
public class EventItem
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EventItem](eventitem/)() | 构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Action](../../aspose.diagram/eventitem/action/) { get; set; } | 指定父 EventItem 元素的操作代码。要将 EventItem 元素保存到 DatadiagramML 文件中，它必须是可持久化的。目前，可持久化事件唯一有效的操作代码是 1（ONEVENT_ACT_RUNADDON）。 |
| [Enabled](../../aspose.diagram/eventitem/enabled/) { get; set; } | 表示指示事件是启用还是禁用的标志。 |
| [EventCode](../../aspose.diagram/eventitem/eventcode/) { get; set; } | 指示触发插件的事件的代码。有关事件代码的更多信息，请参阅 Microsoft Visio 2007 自动化参考中的 Event Codes。 |
| [ID](../../aspose.diagram/eventitem/id/) { get; set; } | 事件的 ID。 |
| [Target](../../aspose.diagram/eventitem/target/) { get; set; } | 指定事件的目标。 |
| [TargetArgs](../../aspose.diagram/eventitem/targetargs/) { get; set; } | 指定包含要发送给事件目标的参数的字符串。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


