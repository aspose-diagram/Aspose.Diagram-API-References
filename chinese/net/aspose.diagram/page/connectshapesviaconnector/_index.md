---
title: "Page.ConnectShapesViaConnector"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Page 方法。通过连接器连接形状"
type: docs
url: /zh/net/aspose.diagram/page/connectshapesviaconnector/
---
## ConnectShapesViaConnector(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) {#connectshapesviaconnector}

通过连接器连接形状。

```csharp
public void ConnectShapesViaConnector(Shape shapeFrom, ConnectionPointPlace placeFrom, 
    Shape shapeTo, ConnectionPointPlace placeTo, Shape connector)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| shapeFrom | Shape | 连接器开始的形状 [`Shape`](../../shape/)。 |
| placeFrom | ConnectionPointPlace | 在第一个形状上连接器将被连接的位置 [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/)。 |
| shapeTo | Shape | 连接器结束的形状 [`Shape`](../../shape/)。 |
| placeTo | ConnectionPointPlace | 在第二个形状上连接器将被连接的位置 [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/)。 |
| connector | Shape | 类型为动态连接器的形状 [`Shape`](../../shape/)。 |

### 另请参阅

* class [Shape](../../shape/)
* enum [ConnectionPointPlace](../../../aspose.diagram.manipulation/connectionpointplace/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnector(long, ConnectionPointPlace, long, ConnectionPointPlace, long) {#connectshapesviaconnector_1}

通过连接器连接形状。

```csharp
public void ConnectShapesViaConnector(long shapeFromId, ConnectionPointPlace placeFrom, 
    long shapeToId, ConnectionPointPlace placeTo, long connectorId)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| shapeFromId | Int64 | 连接器开始处的形状 ID [`Shape`](../../shape/)。 |
| placeFrom | ConnectionPointPlace | 在第一个形状上连接器将被连接的位置 [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/)。 |
| shapeToId | Int64 | 连接器结束处的形状 ID [`Shape`](../../shape/)。 |
| placeTo | ConnectionPointPlace | 在第二个形状上连接器将被连接的位置 [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/)。 |
| connectorId | Int64 | 类型为 Dynamic connector 的形状 ID [`Shape`](../../shape/)。 |

### 另请参阅

* enum [ConnectionPointPlace](../../../aspose.diagram.manipulation/connectionpointplace/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnector(long, string, long, string, long) {#connectshapesviaconnector_2}

通过连接器连接形状。

```csharp
public void ConnectShapesViaConnector(long shapeFromId, string fromConnectionName, long shapeToId, 
    string toConnectionName, long connectorId)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| shapeFromId | Int64 | 连接器开始处的形状 ID [`Shape`](../../shape/)。 |
| fromConnectionName | String | 第一个形状上连接器将被连接的连接名称。 |
| shapeToId | Int64 | 连接器结束处的形状 ID [`Shape`](../../shape/)。 |
| toConnectionName | String | 第二个形状上连接器将连接的连接名称。 |
| connectorId | Int64 | 类型为 Dynamic connector 的形状 ID [`Shape`](../../shape/)。 |

### 另请参阅

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)


