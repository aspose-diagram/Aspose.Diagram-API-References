---
title: "クラス SVGSaveOptions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.SVGSaveOptions クラス。図面ページを SVG にレンダリングする際に追加オプションを指定できます。"
type: docs
url: /ja/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

図ページを SVG にレンダリングする際に追加オプションを指定できるようにします。

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | このクラスの新しいインスタンスを初期化します。このインスタンスは、[`XPS`](../../aspose.diagram/savefileformat/) 形式でドキュメントを保存するために使用できます。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 保存される図形の領域を取得または設定します。 |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | ユーザーがカスタムパス（URL）を指定して生成された SVG ファイルに画像が保存されます。ユーザーが指定しない場合は、現在のディレクトリが使用されます。 |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 図面内の文字が Unicode で、正しいフォントが設定されていない、またはフォントがローカルにインストールされていない場合、PDF、画像、または XPS でブロックとして表示されることがあります。MingLiu や MS Gothic などの DefaultFont を設定してこれらの文字を表示してください。 |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf メタファイルのレンダリング設定。 |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | ページを拡大するかどうかを指定します。 |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | 矩形要素を rect タグとしてエクスポートするかどうかを定義します。 |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | ガイド形状をエクスポートするかどうかを定義します。 |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | 非表示ページをエクスポートするかどうかを定義します。 |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | コメントをエクスポートするかどうかを定義します。 |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | スケールを行列としてエクスポートするかどうかを定義します。 |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | カスタムラインパターンを保存するかどうかを定義します。 |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | 画像を個別に保存するかどうかを定義します。 |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | レンダリングするページの 0 ベースインデックスを取得または設定します。デフォルトは 0 です。 |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 生成された画像のページサイズを取得または設定します。[`PageSize`](../pagesize/) または null を指定できます。 |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | ページを `Jpeg` 形式で保存する際にのみ適用される、生成された画像の品質を決定する値を取得または設定します。デフォルト値は 100 です。 |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | この保存オプションオブジェクトが使用される場合、ドキュメントが保存される形式を指定します。 |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | レンダリングするシェイプを取得または設定します。デフォルトの数は 0 です。 |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | このプロパティが true の場合、生成された SVG はビューポートに合わせてサイズが調整されます。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 警告コールバックを取得または設定します。 |

### 関連項目

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


