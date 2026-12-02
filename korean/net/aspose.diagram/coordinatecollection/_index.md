---
title: "클래스 CoordinateCollection"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.CoordinateCollection 클래스. 좌표 컬렉션"
type: docs
url: /ko/net/aspose.diagram/coordinatecollection/
---
## CoordinateCollection class

Coordinate 컬렉션.

```csharp
public class CoordinateCollection : Collection<Coordinate>
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [ArcToCol](../../aspose.diagram/coordinatecollection/arctocol/) { get; } | 원호의 x 및 y 좌표와 활을 각각 X, Y, A 요소로 나타낸 값을 포함합니다. |
| [Capacity](../../aspose.diagram/collection-1/capacity/) { get; set; } |  |
| [Count](../../aspose.diagram/collection-1/count/) { get; } |  |
| [EllipseCol](../../aspose.diagram/coordinatecollection/ellipsecol/) { get; } | 타원의 중심점 및 타원 위의 두 점의 x 및 y 좌표를 지정하는 요소를 포함합니다. |
| [EllipticalArcToCol](../../aspose.diagram/coordinatecollection/ellipticalarctocol/) { get; } | 타원 호에 대한 정보를 지정하는 요소를 포함합니다. |
| [InfiniteLineCol](../../aspose.diagram/coordinatecollection/infinitelinecol/) { get; } | 무한선상의 두 점에 대한 x 및 y 좌표를 지정하는 요소를 포함합니다. X 및 Y 요소는 첫 번째 점의 x와 y 좌표를 지정하고, A 및 B 요소는 두 번째 점의 x와 y 좌표를 지정합니다. |
| [Item](../../aspose.diagram/collection-1/item/) { get; set; } |  |
| [LineToCol](../../aspose.diagram/coordinatecollection/linetocol/) { get; } | 직선 세그먼트의 끝 정점의 x 및 y 좌표를 포함합니다. 이러한 좌표는 각각 X 및 Y 요소에 포함됩니다. |
| [MoveToCol](../../aspose.diagram/coordinatecollection/movetocol/) { get; } | 도형의 첫 번째 정점의 x 및 y 좌표를 포함하거나, 경로가 끊긴 후 첫 번째 정점의 x 및 y 좌표를 포함합니다. |
| [NURBSToCol](../../aspose.diagram/coordinatecollection/nurbstocol/) { get; } | x 및 y 좌표, 두 번째 마지막 매듭의 위치, 마지막 가중치의 위치, 첫 번째 매듭의 위치, 첫 번째 가중치의 위치 및 비균일 유리 B-스플라인(NURBS)의 수식을 포함합니다. 이 정보는 각각 X, Y, A, B, C, D, E 요소에 지정됩니다. |
| [PolylineToCol](../../aspose.diagram/coordinatecollection/polylinetocol/) { get; } | 폴리라인의 마지막 점과 폴리라인 수식의 x 및 y 좌표를 포함합니다. 좌표는 X 및 Y 요소에 지정되고, 수식은 A 요소에 지정됩니다. |
| [RelCubBezToCol](../../aspose.diagram/coordinatecollection/relcubbeztocol/) { get; } | RelCubBezTo 포인트에 대한 x 및 y 좌표를 포함합니다. 좌표는 상대 좌표로 지정됩니다. |
| [RelEllipticalArcToCol](../../aspose.diagram/coordinatecollection/relellipticalarctocol/) { get; } | 타원 호에 대한 정보를 지정하는 요소를 포함합니다.좌표는 상대 좌표로 지정됩니다. |
| [RelLineToCol](../../aspose.diagram/coordinatecollection/rellinetocol/) { get; } | 직선 세그먼트의 끝 정점에 대한 x 및 y 좌표를 포함합니다. 이러한 좌표는 각각 X 및 Y 요소에 포함됩니다.좌표는 상대 좌표로 지정됩니다. |
| [RelMoveToCol](../../aspose.diagram/coordinatecollection/relmovetocol/) { get; } | 도형의 첫 번째 정점의 x 및 y 좌표를 포함하거나, 경로에서 끊김 후 첫 번째 정점의 x 및 y 좌표를 포함합니다. 좌표는 상대 좌표로 지정됩니다. |
| [RelQuadBezToCol](../../aspose.diagram/coordinatecollection/relquadbeztocol/) { get; } | RelQuadBezTo 포인트에 대한 x 및 y 좌표를 포함합니다. 좌표는 상대 좌표로 지정됩니다. |
| [SplineKnotCol](../../aspose.diagram/coordinatecollection/splineknotcol/) { get; } | 스플라인의 제어점 및 스플라인의 매듭에 대한 x 및 y 좌표를 포함하며, 각각 X, Y, A 요소로 표시됩니다. |
| [SplineStartCol](../../aspose.diagram/coordinatecollection/splinestartcol/) { get; } | 스플라인의 두 번째 제어점, 두 번째 매듭, 첫 번째 매듭, 마지막 매듭 및 스플라인 차수에 대한 x 및 y 좌표를 포함합니다. 이 정보는 각각 X, Y, A, B, C, D 요소에 들어 있습니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Add](../../aspose.diagram/coordinatecollection/add/#add)(ArcTo) | 컬렉션에 ArcTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_1)(Coordinate) | 컬렉션에 Coordinate 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_2)(Ellipse) | 컬렉션에 Ellipse 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_3)(EllipticalArcTo) | 컬렉션에 EllipticalArcTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_4)(InfiniteLine) | 컬렉션에 InfiniteLine 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_5)(LineTo) | 컬렉션에 LineTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_6)(MoveTo) | 컬렉션에 MoveTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_7)(NURBSTo) | 컬렉션에 NURBSTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_8)(PolylineTo) | 컬렉션에 PolylineTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_9)(RelCubBezTo) | 컬렉션에 RelCubBezTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_10)(RelEllipticalArcTo) | 컬렉션에 RelEllipticalArcTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_11)(RelLineTo) | 컬렉션에 RelLineTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_12)(RelMoveTo) | 컬렉션에 RelMoveTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_13)(RelQuadBezTo) | 컬렉션에 RelQuadBezTo 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_14)(SplineKnot) | 컬렉션에 SplineKnot 객체를 추가합니다. |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_15)(SplineStart) | 컬렉션에 SplineStart 객체를 추가합니다. |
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
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove)(ArcTo) | 컬렉션에서 ArcTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_1)(Coordinate) | 컬렉션에서 Coordinate 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_2)(Ellipse) | 컬렉션에서 Ellipse 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_3)(EllipticalArcTo) | 컬렉션에서 EllipticalArcTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_4)(InfiniteLine) | 컬렉션에서 InfiniteLine 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_5)(LineTo) | 컬렉션에서 LineTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_6)(MoveTo) | 컬렉션에서 MoveTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_7)(NURBSTo) | 컬렉션에서 NURBSTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_8)(PolylineTo) | 컬렉션에서 PolylineTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_9)(RelCubBezTo) | 컬렉션에서 RelCubBezTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_10)(RelEllipticalArcTo) | 컬렉션에서 RelEllipticalArcTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_11)(RelLineTo) | 컬렉션에서 RelLineTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_12)(RelMoveTo) | 컬렉션에서 RelMoveTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_13)(RelQuadBezTo) | 컬렉션에서 RelQuadBezTo 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_14)(SplineKnot) | 컬렉션에서 SplineKnot 객체를 제거합니다. |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_15)(SplineStart) | 컬렉션에서 SplineStart 객체를 제거합니다. |
| [RemoveAt](../../aspose.diagram/collection-1/removeat/)(int) |  |

### 또 보기

* class [Collection&lt;T&gt;](../collection-1/)
* class [Coordinate](../coordinate/)
* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


