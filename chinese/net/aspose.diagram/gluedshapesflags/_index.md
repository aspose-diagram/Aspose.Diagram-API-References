---
title: "枚举 GluedShapesFlags"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.GluedShapesFlags 枚举。指定常量，根据粘附到传递给 Shape.GluedShapes 方法的特定形状的连接点的维度和方向性来识别要返回的形状。"
type: docs
url: /zh/net/aspose.diagram/gluedshapesflags/
---
## GluedShapesFlags enumeration

指定常量，以根据粘附到特定形状的连接点的维度和方向性来识别要返回的形状；传递给 Shape.GluedShapes 方法。

```csharp
public enum GluedShapesFlags
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| GluedShapesAll1D | `0` | 返回粘附到此形状的所有 1-D 形状的 ID。 |
| GluedShapesIncoming1D | `1` | 返回端点粘附到此形状的 1-D 形状的 ID。 |
| GluedShapesOutgoing1D | `2` | 返回起点粘附到此形状的 1-D 形状的 ID。 |
| GluedShapesAll2D | `3` | 返回粘附到此形状的所有 2-D 形状以及此形状粘附的所有 2-D 形状的 ID。 |
| GluedShapesIncoming2D | `4` | 如果源对象是 1-D 形状，返回其起点粘附的 2-D 形状的 ID。如果源对象是 2-D 形状，返回粘附到此形状的 2-D 形状的 ID。 |
| GluedShapesOutgoing2D | `5` | 如果源对象是 1-D 形状，返回其端点粘附的 2-D 形状的 ID。如果源对象是 2-D 形状，返回此形状粘附的 2-D 形状的 ID。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


