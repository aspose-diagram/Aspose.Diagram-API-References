---
title: "类 CoordinateCollection"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.CoordinateCollection 类。坐标集合"
type: docs
url: /zh/net/aspose.diagram/coordinatecollection/
---
## CoordinateCollection class

Coordinate 集合。

```csharp
public class CoordinateCollection : Collection<Coordinate>
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [ArcToCol](../../aspose.diagram/coordinatecollection/arctocol/) { get; } | 包含圆弧的 x 和 y 坐标以及弧度，分别由 X、Y 和 A 元素表示。 |
| [Capacity](../../aspose.diagram/collection-1/capacity/) { get; set; } |  |
| [Count](../../aspose.diagram/collection-1/count/) { get; } |  |
| [EllipseCol](../../aspose.diagram/coordinatecollection/ellipsecol/) { get; } | 包含指定椭圆中心点以及椭圆上两点的 x、y 坐标的元素。 |
| [EllipticalArcToCol](../../aspose.diagram/coordinatecollection/ellipticalarctocol/) { get; } | 包含指定椭圆弧信息的元素。 |
| [InfiniteLineCol](../../aspose.diagram/coordinatecollection/infinitelinecol/) { get; } | 包含指定无限直线上两点的 x 和 y 坐标的元素。X 和 Y 元素指定第一点的 x、y 坐标，A 和 B 元素指定第二点的 x、y 坐标。 |
| [Item](../../aspose.diagram/collection-1/item/) { get; set; } |  |
| [LineToCol](../../aspose.diagram/coordinatecollection/linetocol/) { get; } | 包含直线段结束顶点的 x 和 y 坐标。这些坐标分别包含在 X 和 Y 元素中。 |
| [MoveToCol](../../aspose.diagram/coordinatecollection/movetocol/) { get; } | 包含形状第一个顶点的 x 和 y 坐标，或在路径中断后第一个顶点的 x 和 y 坐标。 |
| [NURBSToCol](../../aspose.diagram/coordinatecollection/nurbstocol/) { get; } | 包含 x 和 y 坐标、倒数第二个节点的位置、最后一个权重的位置、第一个节点的位置、第一权重的位置，以及非均匀有理 B 样条 (NURBS) 的公式。这些信息分别在 X、Y、A、B、C、D 和 E 元素中指定。 |
| [PolylineToCol](../../aspose.diagram/coordinatecollection/polylinetocol/) { get; } | 包含折线最后一点的 x 和 y 坐标以及折线公式。坐标在 X 和 Y 元素中指定，公式在 A 元素中指定。 |
| [RelCubBezToCol](../../aspose.diagram/coordinatecollection/relcubbeztocol/) { get; } | 包含 RelCubBezTo 点的 x 和 y 坐标。坐标以相对坐标指定。 |
| [RelEllipticalArcToCol](../../aspose.diagram/coordinatecollection/relellipticalarctocol/) { get; } | 包含指定椭圆弧信息的元素。坐标以相对坐标的形式指定。 |
| [RelLineToCol](../../aspose.diagram/coordinatecollection/rellinetocol/) { get; } | 包含直线段结束顶点的 x 和 y 坐标。这些坐标分别位于 X 和 Y 元素中。坐标以相对坐标的形式指定。 |
| [RelMoveToCol](../../aspose.diagram/coordinatecollection/relmovetocol/) { get; } | 包含形状第一个顶点的 x 和 y 坐标，或包含路径中断后第一个顶点的 x 和 y 坐标。坐标指定为相对坐标。 |
| [RelQuadBezToCol](../../aspose.diagram/coordinatecollection/relquadbeztocol/) { get; } | 包含 RelQuadBezTo 点的 x 和 y 坐标。坐标以相对坐标指定。 |
| [SplineKnotCol](../../aspose.diagram/coordinatecollection/splineknotcol/) { get; } | 包含样条曲线控制点和节点的 x、y 坐标，分别由 X、Y 和 A 元素表示。 |
| [SplineStartCol](../../aspose.diagram/coordinatecollection/splinestartcol/) { get; } | 包含样条曲线第二控制点、第二节点、第一节点、最后节点的 x、y 坐标以及样条的阶数。这些信息分别存于 X、Y、A、B、C 和 D 元素中。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.diagram/coordinatecollection/add/#add)(ArcTo) | 在集合中添加 ArcTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_1)(Coordinate) | 在集合中添加 Coordinate 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_2)(Ellipse) | 在集合中添加 Ellipse 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_3)(EllipticalArcTo) | 在集合中添加 EllipticalArcTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_4)(InfiniteLine) | 在集合中添加 InfiniteLine 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_5)(LineTo) | 在集合中添加 LineTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_6)(MoveTo) | 在集合中添加 MoveTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_7)(NURBSTo) | 在集合中添加 NURBSTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_8)(PolylineTo) | 在集合中添加 PolylineTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_9)(RelCubBezTo) | 在集合中添加 RelCubBezTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_10)(RelEllipticalArcTo) | 在集合中添加 RelEllipticalArcTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_11)(RelLineTo) | 在集合中添加 RelLineTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_12)(RelMoveTo) | 在集合中添加 RelMoveTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_13)(RelQuadBezTo) | 在集合中添加 RelQuadBezTo 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_14)(SplineKnot) | 在集合中添加 SplineKnot 对象。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_15)(SplineStart) | 在集合中添加 SplineStart 对象。 |
| [BinarySearch](../../aspose.diagram/collection-1/binarysearch/)(Coordinate) |  |
| [BinarySearch](../../aspose.diagram/collection-1/binarysearch/)(Coordinate, IComparer&lt;Coordinate&gt;) |  |
| [BinarySearch](../../aspose.diagram/collection-1/binarysearch/)(int, int, Coordinate, IComparer&lt;Coordinate&gt;) |  |
| [Clear](../../aspose.diagram/collection-1/clear/)() |  |
| [Contains](../../aspose.diagram/collection-1/contains/)(Coordinate) |  |
| [CopyTo](../../aspose.diagram/collection-1/copyto/)(Coordinate[]) |  |
| [CopyTo](../../aspose.diagram/collection-1/copyto/)(Coordinate[], int) |  |
| [CopyTo](../../aspose.diagram/collection-1/copyto/)(int, Coordinate[], int, int) |  |
| [Exists](../../aspose.diagram/collection-1/exists/)(Predicate&lt;Coordinate&gt;) |  |
| [Find](../../aspose.diagram/collection-1/find/)(Predicate&lt;Coordinate&gt;) |  |
| [FindAll](../../aspose.diagram/collection-1/findall/)(Predicate&lt;Coordinate&gt;) |  |
| [FindIndex](../../aspose.diagram/collection-1/findindex/)(Predicate&lt;Coordinate&gt;) |  |
| [FindIndex](../../aspose.diagram/collection-1/findindex/)(int, Predicate&lt;Coordinate&gt;) |  |
| [FindIndex](../../aspose.diagram/collection-1/findindex/)(int, int, Predicate&lt;Coordinate&gt;) |  |
| [FindLast](../../aspose.diagram/collection-1/findlast/)(Predicate&lt;Coordinate&gt;) |  |
| [FindLastIndex](../../aspose.diagram/collection-1/findlastindex/)(Predicate&lt;Coordinate&gt;) |  |
| [FindLastIndex](../../aspose.diagram/collection-1/findlastindex/)(int, Predicate&lt;Coordinate&gt;) |  |
| [FindLastIndex](../../aspose.diagram/collection-1/findlastindex/)(int, int, Predicate&lt;Coordinate&gt;) |  |
| [GetEnumerator](../../aspose.diagram/collection-1/getenumerator/)() |  |
| [IndexOf](../../aspose.diagram/collection-1/indexof/)(Coordinate) |  |
| [IndexOf](../../aspose.diagram/collection-1/indexof/)(Coordinate, int) |  |
| [IndexOf](../../aspose.diagram/collection-1/indexof/)(Coordinate, int, int) |  |
| [LastIndexOf](../../aspose.diagram/collection-1/lastindexof/)(Coordinate) |  |
| [LastIndexOf](../../aspose.diagram/collection-1/lastindexof/)(Coordinate, int) |  |
| [LastIndexOf](../../aspose.diagram/collection-1/lastindexof/)(Coordinate, int, int) |  |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove)(ArcTo) | 从集合中移除 ArcTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_1)(Coordinate) | 从集合中移除 Coordinate 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_2)(Ellipse) | 从集合中移除 Ellipse 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_3)(EllipticalArcTo) | 从集合中移除 EllipticalArcTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_4)(InfiniteLine) | 从集合中移除 InfiniteLine 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_5)(LineTo) | 从集合中移除 LineTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_6)(MoveTo) | 从集合中移除 MoveTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_7)(NURBSTo) | 从集合中移除 NURBSTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_8)(PolylineTo) | 从集合中移除 PolylineTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_9)(RelCubBezTo) | 从集合中移除 RelCubBezTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_10)(RelEllipticalArcTo) | 从集合中移除 RelEllipticalArcTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_11)(RelLineTo) | 从集合中移除 RelLineTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_12)(RelMoveTo) | 从集合中移除 RelMoveTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_13)(RelQuadBezTo) | 从集合中移除 RelQuadBezTo 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_14)(SplineKnot) | 从集合中移除 SplineKnot 对象。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_15)(SplineStart) | 从集合中移除 SplineStart 对象。 |
| [RemoveAt](../../aspose.diagram/collection-1/removeat/)(int) |  |

### 另请参阅

* class [Collection&lt;T&gt;](../collection-1/)
* class [Coordinate](../coordinate/)
* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


