---
title: "枚举 WalkPreferenceValue"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.WalkPreferenceValue 枚举。指定当形状移动到模糊位置时，使用动态粘连时 1D 形状的端点是移动到水平还是垂直连接点"
type: docs
url: /zh/net/aspose.diagram/walkpreferencevalue/
---
## WalkPreferenceValue enumeration

指定当形状移动到模糊位置时，使用动态粘连时，1-D 形状的端点是否移动到其粘连形状的水平或垂直连接点。

```csharp
public enum WalkPreferenceValue
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| SideToSideConnections | `0` | 默认。1-D 形状的两个端点都移动到水平连接点（侧对侧连接）。 |
| TopToSideOrBottomToSideConnections | `1` | 1-D 形状的起始点移动到垂直连接点，结束点移动到水平连接点（顶部对侧或底部对侧连接）。 |
| SideToTopOrSideToBottomConnections | `2` | 1-D 形状的起始点移动到水平连接点，结束点移动到垂直连接点（侧对顶部或侧对底部连接）。 |
| TopToBottomConnections | `3` | 1-D 形状的两个端点都移动到垂直连接点（顶部对底部连接）。 |
| Undefined | `-2147483648` | 未定义。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


