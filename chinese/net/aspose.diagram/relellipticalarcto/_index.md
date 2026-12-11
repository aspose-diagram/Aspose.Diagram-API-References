---
title: "类 RelEllipticalArcTo"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.RelEllipticalArcTo 类。包含指定椭圆弧信息的元素。坐标以相对坐标指定。"
type: docs
url: /zh/net/aspose.diagram/relellipticalarcto/
---
## RelEllipticalArcTo class

包含指定椭圆弧信息的元素。坐标以相对坐标的形式指定。

```csharp
public class RelEllipticalArcTo : Coordinate
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [RelEllipticalArcTo](relellipticalarcto/)() | 创建 [`EllipticalArcTo`](../ellipticalarcto/) 类的实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [A](../../aspose.diagram/relellipticalarcto/a/) { get; set; } | 弧的控制点的 x 坐标。控制点最好位于弧的起始和结束顶点之间的大约中点处。否则，为了通过控制点，弧可能会增长到极大的尺寸，导致不可预测的结果。 |
| [B](../../aspose.diagram/relellipticalarcto/b/) { get; set; } | 弧的控制点的 y 坐标。 |
| [C](../../aspose.diagram/relellipticalarcto/c/) { get; set; } | 弧的主轴相对于其父级 x 轴的角度。 |
| [D](../../aspose.diagram/relellipticalarcto/d/) { get; set; } | 弧的长轴与短轴的比例。尽管这些词的常规含义，长轴不一定大于短轴，因此该比例不一定大于 1。将此元素设置为小于或等于 0 或大于 1000 的值可能导致不可预测的结果。 |
| override [Del](../../aspose.diagram/relellipticalarcto/del/) { get; set; } | 指示元素是否已在本地删除的标志。值为 1 表示该元素已在本地删除。 |
| override [IX](../../aspose.diagram/relellipticalarcto/ix/) { get; set; } | 元素在其父元素中的零基索引。 |
| [X](../../aspose.diagram/relellipticalarcto/x/) { get; set; } | 椭圆弧结束顶点的 x 坐标。 |
| [Y](../../aspose.diagram/relellipticalarcto/y/) { get; set; } | 椭圆弧结束顶点的 y 坐标。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.diagram/coordinate/clone/)() | 创建此实例的深拷贝。 |

### 另请参阅

* class [Coordinate](../coordinate/)
* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


