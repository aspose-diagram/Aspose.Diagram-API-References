---
title: "クラス Page"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Page クラス。ドキュメント内のページを定義する要素を含みます"
type: docs
url: /ja/net/aspose.diagram/page/
---
## Page class

ドキュメント内のページを定義する要素を含みます。

```csharp
public class Page : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Page](page/#constructor)() | コンストラクタ。 |
| [Page](page/#constructor_1)(int) | コンストラクタ。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | 描画のレビュアーが別々のマークアップオーバーレイでマークアップした元の図面ページの ID。 |
| [Background](../../aspose.diagram/page/background/) { get; set; } | ページが背景ページかどうかを示すフラグ。 |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | ページの背景ページ。 |
| [Connects](../../aspose.diagram/page/connects/) { get; } | 図面内の 2 つの形状間の各接続に対して Connect 要素を含みます。 |
| [ID](../../aspose.diagram/page/id/) { get; set; } | 親要素内での要素の一意の ID です。 |
| [Name](../../aspose.diagram/page/name/) { get; set; } | 要素の名前です。 |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | 要素のユニバーサル名です。 |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Page コレクション。 |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Page または Master 要素のページシートを定義する要素を含みます。 |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | このページにプリセットテーマを適用する |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | このページにプリセットテーマバリアントのクイックスタイルを適用する |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | このページにプリセットテーマバリアントを適用する |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | マークアップオーバーレイに関連付けられたレビュアーの ID。 |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | シェイプコレクション。 |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX と ViewCenterY は、ページ上の中心点を指定し、新しいビュー（ウィンドウ）が最初に開かれるときにその点を基準とします。 |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX と ViewCenterY は、ページ上の中心点を指定し、新しいビュー（ウィンドウ）が最初に開かれるときにその点を基準とします。 |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | ページの新しいビュー（ウィンドウ）が開かれる際に使用するデフォルトの拡大率です。例：1 = 100%；1.5 = 150% など。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Activex コントロールを作成します。 |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | シェイプの ID を使用してシェイプにコメントを追加します。 |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | シェイプにコメントを追加します。 |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | 定義された PinX と PinY を使用してコメントを追加します。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | マスターで作成されたシェイプを特定のページに追加します。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | 定義された PinX と PinY を持つページ上にマスターで作成されたシェイプを追加します。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | 定義された PinX と PinY を持つページ上にマスターで作成されたシェイプを追加します。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | 定義された PinX、PinY、幅、そして高さを持つページ上にマスターで作成されたシェイプを追加します。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | 定義された PinX と PinY を持つページ上にマスターで作成されたシェイプを追加します。 |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | 定義された PinX と PinY を使用してテキストを追加します。 |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | 定義された PinX と PinY を使用してテキストを追加します。 |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | ページ全体にスタイルを適用します。 |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | シェイプの自動間隔調整 |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | ID で定義されたシェイプを Z オーダーで1つ前に移動します。 |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | ID で定義されたシェイプを Z オーダーの最前面に移動します。 |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | ページの範囲に対してページ上のシェイプを中央揃えします。シェイプの中央揃えは、シェイプ同士の相対位置は変更しません。 |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | コネクタを使用してシェイプを接続します。 |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | コネクタを使用してシェイプを接続します。 |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | コネクタを使用してシェイプを接続します。 |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | コネクタインデックスを使用してシェイプを接続します。 |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | コネクタインデックスを使用してシェイプを接続します。 |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | アンマネージド リソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | ベジェ曲線を描画するプロセスです。ポイントの数は 3 以上である必要があります。 |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | 単一の直線を描画するプロセスです。 |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | 線を描画するプロセスです。 |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | 線を描画するプロセスです。 |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | 楕円を描画するプロセスです。 |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | ポリラインを描画するプロセスです。 |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | ポリラインを描画するプロセスです。 |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | 矩形を描画するプロセスです。 |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | スプラインを描画するプロセスです。 |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | コンテナを作成するプロセスです。 |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | シェイプを接続する |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | シェイプを接続する。 |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | コンテナ内のシェイプを接続する |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | 接続名を使用してコンテナ内のシェイプを接続する |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | コンテナ内で接続IDによりシェイプを接続する |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | シェイプを Connector の BeginX に接続する |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | シェイプを Connector の EndX に接続する |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | ページのシェイプを配置し、またはコネクタの経路を再設定します。 |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | ページをページ内の別の場所に移動します。 |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | IDで定義されたシェイプを Z オーダーで1つ前の位置に移動します。 |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | IDで定義されたシェイプを Z オーダーの最背面に移動します。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


