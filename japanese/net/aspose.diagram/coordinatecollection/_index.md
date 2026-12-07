---
title: "クラス CoordinateCollection"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.CoordinateCollection クラス。座標コレクション"
type: docs
url: /ja/net/aspose.diagram/coordinatecollection/
---
## CoordinateCollection class

Coordinate コレクション。

```csharp
public class CoordinateCollection : Collection<Coordinate>
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [ArcToCol](../../aspose.diagram/coordinatecollection/arctocol/) { get; } | 円弧の x 座標、y 座標、および弓度がそれぞれ X、Y、A 要素で表されます。 |
| [Capacity](../../aspose.diagram/collection-1/capacity/) { get; set; } |  |
| [Count](../../aspose.diagram/collection-1/count/) { get; } |  |
| [EllipseCol](../../aspose.diagram/coordinatecollection/ellipsecol/) { get; } | 楕円の中心点および楕円上の2点の x 座標と y 座標を指定する要素を含みます。 |
| [EllipticalArcToCol](../../aspose.diagram/coordinatecollection/ellipticalarctocol/) { get; } | 楕円弧に関する情報を指定する要素を含みます。 |
| [InfiniteLineCol](../../aspose.diagram/coordinatecollection/infinitelinecol/) { get; } | 無限直線上の2点の x 座標と y 座標を指定する要素を含みます。X および Y 要素は最初の点の x 座標と y 座標を指定し、A および B 要素は2番目の点の x 座標と y 座標を指定します。 |
| [Item](../../aspose.diagram/collection-1/item/) { get; set; } |  |
| [LineToCol](../../aspose.diagram/coordinatecollection/linetocol/) { get; } | 直線セグメントの終端頂点の x および y 座標を含みます。これらの座標はそれぞれ X 要素と Y 要素に格納されています。 |
| [MoveToCol](../../aspose.diagram/coordinatecollection/movetocol/) { get; } | シェイプの最初の頂点の x および y 座標、またはパスの途中で切れた後の最初の頂点の x および y 座標を含みます。 |
| [NURBSToCol](../../aspose.diagram/coordinatecollection/nurbstocol/) { get; } | x および y 座標、2 番目から最後のノットの位置、最後のウェイトの位置、最初のノットの位置、最初のウェイトの位置、そして非一様有理 B スプライン (NURBS) の式を含みます。この情報はそれぞれ X、Y、A、B、C、D、E 要素で指定されます。 |
| [PolylineToCol](../../aspose.diagram/coordinatecollection/polylinetocol/) { get; } | ポリラインの最後の点の x および y 座標とポリラインの数式を含みます。座標は X 要素と Y 要素で指定され、数式は A 要素で指定されます。 |
| [RelCubBezToCol](../../aspose.diagram/coordinatecollection/relcubbeztocol/) { get; } | RelCubBezTo のポイントの x および y 座標を含みます。座標は相対座標として指定されます。 |
| [RelEllipticalArcToCol](../../aspose.diagram/coordinatecollection/relellipticalarctocol/) { get; } | 楕円弧に関する情報を指定する要素を含みます。座標は相対座標として指定されます。 |
| [RelLineToCol](../../aspose.diagram/coordinatecollection/rellinetocol/) { get; } | 直線セグメントの終端頂点の x および y 座標を含みます。これらの座標はそれぞれ X 要素と Y 要素に格納されます。座標は相対座標として指定されます。 |
| [RelMoveToCol](../../aspose.diagram/coordinatecollection/relmovetocol/) { get; } | 形状の最初の頂点の x および y 座標、またはパスの途中でのブレーク後の最初の頂点の x および y 座標を含みます。座標は相対座標として指定されます。 |
| [RelQuadBezToCol](../../aspose.diagram/coordinatecollection/relquadbeztocol/) { get; } | RelQuadBezTo のポイントの x および y 座標を含みます。座標は相対座標として指定されます。 |
| [SplineKnotCol](../../aspose.diagram/coordinatecollection/splineknotcol/) { get; } | スプラインの制御点とノットの x および y 座標がそれぞれ X、Y、A 要素で表されます。 |
| [SplineStartCol](../../aspose.diagram/coordinatecollection/splinestartcol/) { get; } | スプラインの第2制御点、その第2ノット、第1ノット、最後のノット、およびスプラインの次数の x と y 座標が含まれます。この情報はそれぞれ X、Y、A、B、C、D 要素に格納されています。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Add](../../aspose.diagram/coordinatecollection/add/#add)(ArcTo) | コレクションに ArcTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_1)(Coordinate) | コレクションに Coordinate オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_2)(Ellipse) | コレクションに Ellipse オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_3)(EllipticalArcTo) | コレクションに EllipticalArcTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_4)(InfiniteLine) | コレクションに InfiniteLine オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_5)(LineTo) | コレクションに LineTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_6)(MoveTo) | コレクションに MoveTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_7)(NURBSTo) | コレクションに NURBSTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_8)(PolylineTo) | コレクションに PolylineTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_9)(RelCubBezTo) | コレクションに RelCubBezTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_10)(RelEllipticalArcTo) | コレクションに RelEllipticalArcTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_11)(RelLineTo) | コレクションに RelLineTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_12)(RelMoveTo) | コレクションに RelMoveTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_13)(RelQuadBezTo) | コレクションに RelQuadBezTo オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_14)(SplineKnot) | コレクションに SplineKnot オブジェクトを追加します。 |
| [Add](../../aspose.diagram/coordinatecollection/add/#add_15)(SplineStart) | コレクションに SplineStart オブジェクトを追加します。 |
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
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove)(ArcTo) | コレクションから ArcTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_1)(Coordinate) | コレクションから Coordinate オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_2)(Ellipse) | コレクションから Ellipse オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_3)(EllipticalArcTo) | コレクションから EllipticalArcTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_4)(InfiniteLine) | コレクションから InfiniteLine オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_5)(LineTo) | コレクションから LineTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_6)(MoveTo) | コレクションから MoveTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_7)(NURBSTo) | コレクションから NURBSTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_8)(PolylineTo) | コレクションから PolylineTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_9)(RelCubBezTo) | コレクションから RelCubBezTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_10)(RelEllipticalArcTo) | コレクションから RelEllipticalArcTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_11)(RelLineTo) | コレクションから RelLineTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_12)(RelMoveTo) | コレクションから RelMoveTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_13)(RelQuadBezTo) | コレクションから RelQuadBezTo オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_14)(SplineKnot) | コレクションから SplineKnot オブジェクトを削除します。 |
| [Remove](../../aspose.diagram/coordinatecollection/remove/#remove_15)(SplineStart) | コレクションから SplineStart オブジェクトを削除します。 |
| [RemoveAt](../../aspose.diagram/collection-1/removeat/)(int) |  |

### 関連項目

* class [Collection&lt;T&gt;](../collection-1/)
* class [Coordinate](../coordinate/)
* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


