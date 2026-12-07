---
title: "クラス RenderingSaveOptions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.RenderingSaveOptions クラス。これは、ユーザーが特定の形式で図を保存する際に追加オプションを指定できるクラスの抽象基底クラスです。"
type: docs
url: /ja/net/aspose.diagram.saving/renderingsaveoptions/
---
## RenderingSaveOptions class

これは、特定の形式で図を保存する際にユーザーが追加オプションを指定できるようにするクラスの抽象基底クラスです。

```csharp
public abstract class RenderingSaveOptions : SaveOptions
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 保存される図形の領域を取得または設定します。 |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 図面内の文字が Unicode で、正しいフォントが設定されていない、またはフォントがローカルにインストールされていない場合、PDF、画像、または XPS でブロックとして表示されることがあります。MingLiu や MS Gothic などの DefaultFont を設定してこれらの文字を表示してください。 |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf メタファイルのレンダリング設定。 |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | ページを拡大するかどうかを指定します。 |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | ガイド形状をエクスポートするかどうかを定義します。 |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | コメントをエクスポートするかどうかを定義します。 |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 生成された画像のページサイズを取得または設定します。[`PageSize`](../pagesize/) または null を指定できます。 |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | この保存オプションオブジェクトが使用される場合、ドキュメントが保存される形式を指定します。 |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | レンダリングするシェイプを取得または設定します。デフォルトの数は 0 です。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 警告コールバックを取得または設定します。 |

### 関連項目

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


