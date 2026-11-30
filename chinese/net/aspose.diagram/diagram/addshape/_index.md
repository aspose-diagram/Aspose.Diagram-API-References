---
title: "Diagram.AddShape"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Diagram 方法。将由母版创建的 shape 添加到指定页面"
type: docs
url: /zh/net/aspose.diagram/diagram/addshape/
---
## AddShape(Shape, string, int) {#addshape}

将由母版创建的形状添加到特定页面。

```csharp
public long AddShape(Shape newShape, string masterName, int pageNumber)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| newShape | Shape | 新形状对象[`Shape`](../../shape/)。 |
| masterName | String | 母版名称。 |
| pageNumber | Int32 | 页面索引。 |

### 返回值

指定页面上形状集合中形状的唯一 ID。

### 另请参阅

* class [Shape](../../shape/)
* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, string, int) {#addshape_2}

在页面上添加由母版创建且具有定义的 PinX 和 PinY 的形状。

```csharp
public long AddShape(double pinX, double pinY, string masterName, int pageNumber)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| pinX | Double | 指定相对于页面的形状针（旋转中心）的 x 坐标。 |
| pinY | Double | 指定相对于页面的形状针（旋转中心）的 y 坐标。 |
| masterName | String | 母版名称。 |
| pageNumber | Int32 | 页面索引。 |

### 返回值

指定页面上形状集合中形状的唯一 ID。

### 另请参阅

* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, double, double, string, int) {#addshape_1}

在页面上添加由母版创建且具有定义的 PinX、PinY、宽度和高度的形状。

```csharp
public long AddShape(double pinX, double pinY, double width, double height, string masterName, 
    int pageNumber)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| pinX | Double | 指定相对于页面的形状针（旋转中心）的 x 坐标。 |
| pinY | Double | 指定相对于页面的形状针（旋转中心）的 y 坐标。 |
| 宽度 | Double | 指定形状的宽度（英寸）。 |
| 高度 | Double | 指定形状的高度（英寸）。 |
| masterName | String | 母版名称。 |
| pageNumber | Int32 | 页面索引。 |

### 返回值

指定页面上形状集合中形状的唯一 ID。

### 另请参阅

* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)


