---
title: "Page.AddShape"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Page 方法。添加由母版在页面上创建的形状，使用定义的 PinX 和 PinY。"
type: docs
url: /zh/net/aspose.diagram/page/addshape/
---
## AddShape(double, double, string, bool) {#addshape_6}

在页面上添加由母版创建且具有定义的 PinX 和 PinY 的形状。

```csharp
public long AddShape(double pinX, double pinY, string masterName, bool isCalculate)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| pinX | Double | 指定相对于页面的形状针（旋转中心）的 x 坐标。 |
| pinY | Double | 指定相对于页面的形状针（旋转中心）的 y 坐标。 |
| masterName | String | 母版名称。 |
| isCalculate | Boolean | 是否为计算形状。 |

### 返回值

指定页面上形状集合中形状的唯一 ID。

### 另请参阅

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, double, double, string, bool) {#addshape_4}

在页面上添加由母版创建且具有定义的 PinX 和 PinY 的形状。

```csharp
public long AddShape(double pinX, double pinY, double width, double height, string masterName, 
    bool isCalculate)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| pinX | Double | 指定相对于页面的形状针（旋转中心）的 x 坐标。 |
| pinY | Double | 指定相对于页面的形状针（旋转中心）的 y 坐标。 |
| 宽度 | Double | 指定形状的宽度（英寸）。 |
| 高度 | Double | 指定形状的高度（英寸）。 |
| masterName | String | 母版名称。 |
| isCalculate | Boolean | 是否为计算形状。 |

### 返回值

指定页面上形状集合中形状的唯一 ID。

### 另请参阅

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, string) {#addshape_5}

在页面上添加由母版创建且具有定义的 PinX 和 PinY 的形状。

```csharp
public long AddShape(double pinX, double pinY, string masterName)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| pinX | Double | 指定相对于页面的形状针（旋转中心）的 x 坐标。 |
| pinY | Double | 指定相对于页面的形状针（旋转中心）的 y 坐标。 |
| masterName | String | 母版名称。 |

### 返回值

指定页面上形状集合中形状的唯一 ID。

### 另请参阅

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, double, double, string) {#addshape_3}

在页面上添加由母版创建且具有定义的 PinX、PinY、宽度和高度的形状。

```csharp
public long AddShape(double pinX, double pinY, double width, double height, string masterName)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| pinX | Double | 指定相对于页面的形状针（旋转中心）的 x 坐标。 |
| pinY | Double | 指定相对于页面的形状针（旋转中心）的 y 坐标。 |
| 宽度 | Double | 指定形状的宽度（英寸）。 |
| 高度 | Double | 指定形状的高度（英寸）。 |
| masterName | String | 母版名称。 |

### 返回值

指定页面上形状集合中形状的唯一 ID。

### 另请参阅

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, double, double, Stream, Stream) {#addshape_2}

```csharp
public long AddShape(double pinX, double pinY, double width, double height, Stream imageStream, 
    Stream objectDataStream)
```

### 另请参阅

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, double, double, Stream) {#addshape_1}

```csharp
public long AddShape(double pinX, double pinY, double width, double height, Stream stream)
```

### 另请参阅

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(Shape, string) {#addshape}

将由母版创建的形状添加到特定页面。

```csharp
public long AddShape(Shape newShape, string masterName)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| newShape | Shape | 新形状对象[`Shape`](../../shape/)。 |
| masterName | String | 母版名称。 |

### 返回值

指定页面上形状集合中形状的唯一 ID。

### 另请参阅

* class [Shape](../../shape/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)


