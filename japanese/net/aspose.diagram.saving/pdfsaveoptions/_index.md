---
title: "クラス PdfSaveOptions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.PdfSaveOptions クラス。図のページを PDF にレンダリングする際に追加オプションを指定できます。"
type: docs
url: /ja/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

図ページを PDF にレンダリングする際に追加オプションを指定できるようにします。

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | このクラスの新しいインスタンスを初期化します。このインスタンスは [`Pdf`](../../aspose.diagram/savefileformat/) 形式でドキュメントを保存するために使用できます。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 保存される図形の領域を取得または設定します。 |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | [`PdfBookmarkEntry`](../pdfbookmarkentry/) オブジェクトを取得および設定します。 |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | 生成された PDF ドキュメントの希望する適合レベル。デフォルトは Pdf15 です。 |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 図面内の文字が Unicode で、正しいフォントが設定されていない、またはフォントがローカルにインストールされていない場合、PDF、画像、または XPS でブロックとして表示されることがあります。MingLiu や MS Gothic などの DefaultFont を設定してこれらの文字を表示してください。 |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | デジタル署名の詳細を取得または設定します。設定されていない場合、署名は行われません。 |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf メタファイルのレンダリング設定。 |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | 暗号化の詳細を取得または設定します。設定されていない場合、暗号化は行われません。 |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | ページを拡大するかどうかを指定します。 |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | ガイド形状をエクスポートするかどうかを定義します。 |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | 非表示ページをエクスポートするかどうかを定義します。 |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | 生成された画像の水平解像度（dpi）を取得または設定します。Emf 形式の画像を除く画像生成メソッドに適用されます。 |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | コメントをエクスポートするかどうかを定義します。 |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | 画像の JPEG 圧縮品質を指定します（JPEG 圧縮を使用する場合）。デフォルトは 95 です。 |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | PDF にレンダリングするページ数を取得または設定します。デフォルトは MaxValue で、これは図のすべてのページがレンダリングされることを意味します。 |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | レンダリングする最初のページの 0 ベースインデックスを取得または設定します。デフォルトは 0 です。 |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | ページ保存プロセスの進行状況を制御/表示します。 |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 生成された画像のページサイズを取得または設定します。[`PageSize`](../pagesize/) または null を指定できます。 |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | すべてのページを画像として保存するか、前景のみを保存するかを指定します。 |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | この保存オプションオブジェクトが使用される場合に、レンダリングされた図ページが保存される形式を指定します。[`PDF`](../../aspose.diagram/savefileformat/) のみが使用可能です。 |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | レンダリングするシェイプを取得または設定します。デフォルトの数は 0 です。 |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | ページ設定に従って図を複数ページに分割するかどうかを定義します。 |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | 画像を除くすべてのコンテンツストリームに使用される圧縮タイプを指定します。デフォルトは Flate です。 |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | 生成された画像の垂直解像度（dpi）を取得または設定します。Emf 形式の画像を除く画像生成メソッドに適用されます。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 警告コールバックを取得または設定します。 |

### 関連項目

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


