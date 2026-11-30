---
title: "Shape.ConnectedShapes"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Shape 方法。返回一个数组，其中包含与该形状相连的形状的标识符 ID。"
type: docs
url: /zh/net/aspose.diagram/shape/connectedshapes/
---
## Shape.ConnectedShapes method

返回一个数组，其中包含连接到该形状的形状标识符 (ID)。

```csharp
public long[] ConnectedShapes(ConnectedShapesFlags flag, string categoryFilter)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| flag | ConnectedShapesFlags | 根据连接器的方向性过滤返回的形状 ID 数组。请参阅备注了解可能的值[`ConnectedShapesFlags`](../../connectedshapesflags/)。 |
| categoryFilter | String | 通过将返回的形状 ID 数组限制为匹配指定 categoryString 的形状 ID 来过滤该数组。 |

### 返回值

IDs arrayInt64。

### 另请参阅

* enum [ConnectedShapesFlags](../../connectedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


