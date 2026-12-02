---
title: "クラス HTMLSaveOptions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.HTMLSaveOptions クラス。図面ページを HTML にレンダリングする際に追加オプションを指定できます"
type: docs
url: /ja/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

図ページを HTML にレンダリングする際に追加オプションを指定できるようにします。

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | このクラスの新しいインスタンスを初期化します。このインスタンスはドキュメントを [`HTML`](../../aspose.diagram/savefileformat/) 形式で保存するために使用できます。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 保存される図形の領域を取得または設定します。 |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 図面内の文字が Unicode で、正しいフォントが設定されていない、またはフォントがローカルにインストールされていない場合、PDF、画像、または XPS でブロックとして表示されることがあります。MingLiu や MS Gothic などの DefaultFont を設定してこれらの文字を表示してください。 |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf メタファイルのレンダリング設定。 |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | ページを拡大するかどうかを指定します。 |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | ガイド形状をエクスポートするかどうかを定義します。 |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | 非表示ページをエクスポートするかどうかを定義します。 |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | コメントをエクスポートするかどうかを定義します。 |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | HTML にレンダリングするページ数を取得または設定します。デフォルトは MaxValue で、図面のすべてのページがレンダリングされることを意味します。 |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | レンダリングする最初のページの 0 ベースインデックスを取得または設定します。デフォルトは 0 です。 |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 生成された画像のページサイズを取得または設定します。[`PageSize`](../pagesize/) または null を指定できます。 |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | 生成された HTML の解像度（dpi）を取得または設定します。 |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | HTML を単一ファイルとして保存するかどうかを示します。デフォルト値は false です。 |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | すべてのページを画像として保存するか、前景のみを保存するかを指定します。 |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | この保存オプションオブジェクトが使用された場合に、レンダリングされた図ページが保存される形式を指定します。[`HTML`](../../aspose.diagram/savefileformat/) のみが使用可能です。 |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | タイトルをエクスポートするかどうかを定義します。 |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | ツールバーの保存有無を指定します。デフォルト値は true です。 |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | レンダリングするシェイプを取得または設定します。デフォルトの数は 0 です。 |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | オブジェクトのエクスポートに使用する IStreamProvider を取得または設定します。 |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | HTML でレンダリングする図のタイトルを取得または設定します。Title が null の場合、Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/) がタイトルとして使用されます。Diagram.DocumentProperties.Title が null または空の場合、Diagram のファイル名がタイトルとして使用されます。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 警告コールバックを取得または設定します。 |

### 関連項目

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


