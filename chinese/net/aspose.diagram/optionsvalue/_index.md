---
title: "枚举 OptionsValue"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.OptionsValue 枚举。可选的无符号整数。用于应用于数据记录集的选项。可能的值可以是下表中所示的一个或多个值的任意组合。"
type: docs
url: /zh/net/aspose.diagram/optionsvalue/
---
## OptionsValue enumeration

可选无符号整数。应用于数据记录集的选项。可能的值可以是下表中所示的一个或多个值的任意组合。

```csharp
[Flags]
public enum OptionsValue
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NoExternalDataUI | `1` | 阻止数据记录集中的数据在“外部数据”窗口中显示。 |
| NoAdvConfig | `4` | 限制用户对数据记录集在“配置刷新”对话框中刷新方式的控制。具体而言，用户不能更改主键或指定何时覆盖形状数据；但用户可以设置刷新间隔并可以更改数据源。 |
| NoRefreshUI | `2` | 阻止数据记录集在“刷新数据”对话框中显示。 |
| NoLinkOnPaste | `10` | 在复制或剪切形状时，不会将形状数据链接复制到剪贴板。 |
| DelayQuery | `8` | 在下次刷新数据记录集之前，不会执行命令字符串查询。 |
| Undefined | `FFFFFFFF80000000` | 未定义。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


