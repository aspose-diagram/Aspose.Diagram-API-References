---
title: "Shape.GluedShapes"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Shape 方法。返回一个数组，其中包含粘贴到形状上的形状标识符"
type: docs
url: /zh/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

返回一个数组，其中包含粘贴到某形状上的形状标识符。

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| flag | GluedShapesFlags | 返回的形状连接点的维度和方向性。有关可能的值，请参阅备注[`GluedShapesFlags`](../../gluedshapesflags/)。 |
| categoryFilter | String | 通过将返回的形状 ID 数组限制为匹配指定 categoryString 的形状 ID 来过滤该数组。 |
| otherShape | Shape | 可选：返回的形状必须也粘贴到的额外形状，可以是[`Shape`](../)或 null。 |

### 返回值

IDs arrayInt64。

### 另请参阅

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


