---
title: "Page.ConnectShapesViaConnectorIndex"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Page 方法。通过连接器索引连接形状"
type: docs
url: /zh/net/aspose.diagram/page/connectshapesviaconnectorindex/
---
## ConnectShapesViaConnectorIndex(long, int, long, int, long) {#connectshapesviaconnectorindex_1}

通过连接器索引连接形状。

```csharp
public void ConnectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, 
    int toIndex, long connectorId)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| shapeFromId | Int64 | 连接器开始处的形状 ID [`Shape`](../../shape/)。 |
| fromIndex | Int32 | 第一个形状上连接的索引 |
| shapeToId | Int64 | 连接器结束处的形状 ID [`Shape`](../../shape/)。 |
| toIndex | Int32 | 第二个形状上连接的索引 |
| connectorId | Int64 | 类型为 Dynamic connector 的形状 ID [`Shape`](../../shape/)。 |

### 另请参阅

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnectorIndex(Shape, int, Shape, int, Shape) {#connectshapesviaconnectorindex}

通过连接器索引连接形状。

```csharp
public void ConnectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, 
    int toIndex, Shape connector)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| shapeFrom | Shape | 连接器开始的形状 [`Shape`](../../shape/)。 |
| fromIndex | Int32 | 第一个形状上连接的索引 |
| shapeTo | Shape | 连接器结束的形状 [`Shape`](../../shape/)。 |
| toIndex | Int32 | 第二个形状上连接的索引 |
| connector | Shape | 类型为动态连接器的形状 [`Shape`](../../shape/)。 |

### 另请参阅

* class [Shape](../../shape/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)


