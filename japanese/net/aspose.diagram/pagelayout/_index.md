---
title: "クラス PageLayout"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.PageLayout クラス。ページ上のすべての図形間の間隔、すべてのコネクタ間の間隔、ページ上のすべてのコネクタのルーティングスタイルなど、図形とコネクタのページレイアウト設定を制御するセルを含みます。"
type: docs
url: /ja/net/aspose.diagram/pagelayout/
---
## PageLayout class

ページ上のすべてのシェイプ間の間隔、すべてのコネクタ間の間隔、コネクタのルーティングスタイルなど、シェイプとコネクタのページレイアウト設定を制御するセルを含みます。

```csharp
public class PageLayout
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AvenueSizeX](../../aspose.diagram/pagelayout/avenuesizex/) { get; } | Microsoft Visio を使用して描画ページ上に図形を配置する際、図形間の垂直方向のスペース量を決定します。 |
| [AvenueSizeY](../../aspose.diagram/pagelayout/avenuesizey/) { get; } | Microsoft Visio を使用して描画ページ上に図形を配置する際、図形間の垂直方向のスペース量を決定します。 |
| [AvoidPageBreaks](../../aspose.diagram/pagelayout/avoidpagebreaks/) { get; } | ユーザーが「Lay Out Shapes」（シェイプメニュー）を選択したときに、シェイプがページ上に配置される方法を指定します。 |
| [BlockSizeX](../../aspose.diagram/pagelayout/blocksizex/) { get; } | Microsoft Visio を使用して描画ページ上に図形を配置する際、各図形が収まる必要がある垂直ブロックサイズ（領域）を決定します。 |
| [BlockSizeY](../../aspose.diagram/pagelayout/blocksizey/) { get; } | Microsoft Visio を使用して描画ページ上に図形を配置する際、図形間の水平方向のスペース量を決定します。 |
| [CtrlAsInput](../../aspose.diagram/pagelayout/ctrlasinput/) { get; } | コントロールハンドルで図形を使用する場合、どの図形が親になるかを決定します。この要素は描画ページ上のすべての図形の動作を設定します。 |
| [Del](../../aspose.diagram/pagelayout/del/) { get; set; } | 要素がローカルで削除されたかどうかを示すフラグです。値が 1 の場合、要素はローカルで削除されたことを示します。 |
| [DynamicsOff](../../aspose.diagram/pagelayout/dynamicsoff/) { get; } | 配置可能な図形が移動し、コネクタが描画ページ上の他の図形やコネクタの周りを再ルーティングするかどうかを指定します。 |
| [EnableGrid](../../aspose.diagram/pagelayout/enablegrid/) { get; } | ユーザーが [Lay Out Shapes]（シェイプ メニュー）を選択したとき、Microsoft Visio が内部ページグリッドに基づいて図形を配置するかどうかを指定します。 |
| [LineAdjustFrom](../../aspose.diagram/pagelayout/lineadjustfrom/) { get; } | 動的コネクタが互いに重なる場合に、どのコネクタを間隔を空けて配置するかを指定します。 |
| [LineAdjustTo](../../aspose.diagram/pagelayout/lineadjustto/) { get; } | 動的コネクタが互いに重なる場合に、どのコネクタを重ねて配置するかを指定します。 |
| [LineJumpCode](../../aspose.diagram/pagelayout/linejumpcode/) { get; } | ローカルのラインジャンプスタイルが設定されていない図面ページ上のすべてのコネクタのラインジャンプスタイルを指定します。 |
| [LineJumpFactorX](../../aspose.diagram/pagelayout/linejumpfactorx/) { get; } | ページ上の動的コネクタの水平セグメントにおけるラインジャンプのサイズを、LineToLineX 要素の値（描画ページ上のすべてのコネクタ間の水平間隔を指定）のパーセンテージで指定します。この要素の値は 0 から 10 の範囲です。 |
| [LineJumpFactorY](../../aspose.diagram/pagelayout/linejumpfactory/) { get; } | ページ上の動的コネクタの垂直セグメントにおけるラインジャンプのサイズを、LineToLineY 要素の値（描画ページ上のすべてのコネクタ間の垂直間隔を指定）のパーセンテージで指定します。この要素は 0 から 10 の値を含めることができます。 |
| [LineJumpStyle](../../aspose.diagram/pagelayout/linejumpstyle/) { get; } | 描画ページ上の動的コネクタの水平セグメントで、ローカルなジャンプ方向が設定されていない場合のラインジャンプの方向を指定します。 |
| [LineRouteExt](../../aspose.diagram/pagelayout/linerouteext/) { get; } | ページ上のすべてのコネクタのデフォルト外観を指定します。 |
| [LineToLineX](../../aspose.diagram/pagelayout/linetolinex/) { get; } | 図面ページ上の動的コネクタ間の最小水平間隔を指定します。 |
| [LineToLineY](../../aspose.diagram/pagelayout/linetoliney/) { get; } | 図面ページ上の動的コネクタ間の最小垂直間隔を指定します。 |
| [LineToNodeX](../../aspose.diagram/pagelayout/linetonodex/) { get; } | 図面ページ上の動的コネクタと図形間の最小垂直間隔を指定します。 |
| [LineToNodeY](../../aspose.diagram/pagelayout/linetonodey/) { get; } | Microsoft Visioで図面ページ上に図形を配置する際に、各図形が収まる必要がある領域である水平ブロックサイズを決定します。 |
| [PageLineJumpDirX](../../aspose.diagram/pagelayout/pagelinejumpdirx/) { get; } | ローカルのジャンプ方向が設定されていない描画ページ上の垂直動的コネクタのラインジャンプの方向を指定します。 |
| [PageLineJumpDirY](../../aspose.diagram/pagelayout/pagelinejumpdiry/) { get; } | 図面ページ上の動的コネクタと図形間の最小水平間隔を指定します。 |
| [PageShapeSplit](../../aspose.diagram/pagelayout/pageshapesplit/) { get; } | ページ上の図形が自動的に分割できるかどうかを示します。 |
| [PlaceDepth](../../aspose.diagram/pagelayout/placedepth/) { get; } | ユーザーが配置可能な図形を別の配置可能な図形の近くにドラッグしたときに、配置可能な図形が離れるかどうかを指定します。 |
| [PlaceFlip](../../aspose.diagram/pagelayout/placeflip/) { get; } | Microsoft Visio の「Lay Out Shapes」コマンドでシェイプを配置する際、配置可能なシェイプがページ上で反転または回転する方法を指定します。以下の十六進値が使用可能です。 |
| [PlaceStyle](../../aspose.diagram/pagelayout/placestyle/) { get; } | ローカルのルーティング スタイルが設定されていない描画ページ上のすべての動的コネクタのルーティング スタイルと方向を指定します。 |
| [PlowCode](../../aspose.diagram/pagelayout/plowcode/) { get; } | ジャンプを追加したい動的コネクタを決定します。 |
| [ResizePage](../../aspose.diagram/pagelayout/resizepage/) { get; } | ユーザーがLay Out Shapes (Shapes menu)を選択した後、図面を囲むようにページを拡大するかどうかを指定します。 |
| [RouteStyle](../../aspose.diagram/pagelayout/routestyle/) { get; } | 自動配置される図面に対し、レイアウト作成前に図面を解析する方法を指定し、レイアウトのタイプを決定します。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


