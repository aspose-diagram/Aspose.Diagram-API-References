---
title: "クラス Window"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Window クラス。Microsoft Visio インスタンス内の開いているウィンドウを表します。この要素は、DatadiagramML ファイルが Visio によって最初に開かれたときに、アプリケーションの作業領域でユーザーインターフェイスウィンドウを正確に再現するために必要な情報を含みます。"
type: docs
url: /ja/net/aspose.diagram/window/
---
## Window class

Microsoft Visio インスタンス内の開いているウィンドウを表します。この要素は、DatadiagramML ファイルが Visio によって最初に開かれたときに、アプリケーションの作業領域でユーザーインターフェイスウィンドウを正確に再作成するために必要な情報を含みます。

```csharp
public class Window
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Window](window/)() | コンストラクタ。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | コンテナの ID：Page、Sheet、または Master。ContainerType が指定されている場合にのみ関連し、必要です。 |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | 次のいずれかの値になる可能性があります: Document、Page、または Master。WindowType が Drawing または Sheet に指定されている場合にのみ関連します。 |
| [Document](../../aspose.diagram/window/document/) { get; set; } | このウィンドウに表示されるドキュメントのファイルパス。この属性は WindowType が Stencil と指定されたウィンドウに関連します。 |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | ドキュメントまたはウィンドウで動的グリッド機能が有効かどうかを指定します。 |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | 文書で接着が有効な場合に、シェイプが接着するオブジェクトを指定します。 |
| [ID](../../aspose.diagram/window/id/) { get; set; } | 親要素内での要素の一意の ID です。 |
| [Master](../../aspose.diagram/window/master/) { get; set; } | このウィンドウがマスターを表示している場合のマスター ID。 |
| [Page](../../aspose.diagram/window/page/) { get; set; } | このウィンドウがページを表示している場合のページ ID。WindowType が Drawing、ContainerType が Page と指定されている場合にのみ関連します。 |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | このステンシルウィンドウが含まれるウィンドウの ID。WindowType が Stencil と指定されている場合にのみ関連します。 |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | このステンシルがドキュメントステンシルでない場合の読み取り専用フラグです。 |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | コンテナ内のシートのIDです。Container が Sheet と指定されている場合にのみ関連します。 |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | ウィンドウに接続ポイントを表示するかどうかを指定します。 |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | 描画ウィンドウにグリッドを表示するかどうかを指定します。 |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | 描画ウィンドウにガイドを表示するかどうかを指定します。 |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | ウィンドウに改ページ記号を表示するかどうかを指定します。 |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | 描画ウィンドウに定規を表示するかどうかを指定します。 |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | SnapAngle 要素のコレクションを含みます。 |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | アクティブウィンドウに対して特定のスナップ拡張設定が有効か無効かを指定します。値は以下の表の値の合計になる場合があります。 |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | ウィンドウでスナップが有効なときに図形がスナップする対象オブジェクトを指定します。値は以下の表の値の合計になる場合があります。 |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | ウィンドウが所属する結合されたステンシルウィンドウのグループを指定します。この属性は WindowType 属性が Stencil の Window 要素にのみ関連し、かつステンシルウィンドウがステンシルウィンドウの結合グループの一部である場合にのみ適用されます。同じ結合グループに属するすべてのステンシルウィンドウは同じ StencilGroup 要素値を持ちます。 |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | ウィンドウ内のグループ内でステンシルの相対位置を指定する整数を含みます。 |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | 描画ウィンドウのページタブコントロールの幅を指定します（描画ウィンドウ全体の幅に対する割合として）。 |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | オプションの double 型です。 |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | オプションの double 型です。 |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | オプションの double 型です。 |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | ウィンドウ矩形の高さです。 |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | ウィンドウ矩形の左座標です。 |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | この属性は以下の値の合計になる場合があります。 |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | ウィンドウ矩形の上座標です。 |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | 列挙値で、次のいずれかになる可能性があります：Drawing、Sheet、Stencil、または Icon。WindowType='Stencil' の Window 要素は、親の描画ウィンドウ (WindowType='Drawing') の後、他の描画ウィンドウ要素の前に配置する必要があります。 |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | ウィンドウ矩形の幅です。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


