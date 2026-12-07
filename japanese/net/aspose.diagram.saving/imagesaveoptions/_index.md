---
title: "クラス ImageSaveOptions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.ImageSaveOptions クラス。図ページを画像にレンダリングする際に追加オプションを指定できます。"
type: docs
url: /ja/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

図ページを画像にレンダリングする際に追加オプションを指定できるようにします。

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | このクラスの新しいインスタンスを初期化します。このインスタンスは、レンダリングされた画像を [`Tiff`](../../aspose.diagram/savefileformat/)、[`Png`](../../aspose.diagram/savefileformat/)、[`Bmp`](../../aspose.diagram/savefileformat/)、[`Emf`](../../aspose.diagram/savefileformat/) または [`Jpeg`](../../aspose.diagram/savefileformat/) 形式で保存するために使用できます。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 保存される図形の領域を取得または設定します。 |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | 合成中に使用する品質レベルを指定します。 |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | このパラメータは scale と似ていますが、生成された画像サイズには影響しません。 |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 図面内の文字が Unicode で、正しいフォントが設定されていない、またはフォントがローカルにインストールされていない場合、PDF、画像、または XPS でブロックとして表示されることがあります。MingLiu や MS Gothic などの DefaultFont を設定してこれらの文字を表示してください。 |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf メタファイルのレンダリング設定。 |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | ページを拡大するかどうかを指定します。 |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | ガイド形状をエクスポートするかどうかを定義します。 |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | 非表示ページをエクスポートするかどうかを定義します。 |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | 生成された画像の明るさを取得または設定します。 |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | 生成された画像のカラーモードを取得または設定します。 |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | 生成された画像のコントラストを取得または設定します。 |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | 画像が拡大縮小または回転される際に使用されるアルゴリズムを指定します。 |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | コメントをエクスポートするかどうかを定義します。 |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | 生成された JPEG 画像の品質を決定する値を取得または設定します。 |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | マルチページ TIFF ファイルに保存する際にレンダリングするページ数を取得または設定します。デフォルトは MaxValue で、これは図のすべてのページがレンダリングされることを意味します。 |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | レンダリングする最初のページの 0 ベースインデックスを取得または設定します。デフォルトは 0 です。 |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 生成された画像のページサイズを取得または設定します。[`PageSize`](../pagesize/) または null を指定できます。 |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | レンダリング中にピクセルがどのようにオフセットされるかを指定する値を取得または設定します。 |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | 生成された画像の解像度（dpi）を取得または設定します。 |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | 保存領域が PDF と同じかどうかを指定します。 |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | すべてのページを画像として保存するか、前景のみを保存するかを指定します。 |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | この保存オプションオブジェクトが使用される場合に、レンダリングされた図ページが保存される形式を指定します。[`Tiff`](../../aspose.diagram/savefileformat/)、[`Png`](../../aspose.diagram/savefileformat/)、[`Bmp`](../../aspose.diagram/savefileformat/)、[`Emf`](../../aspose.diagram/savefileformat/) または [`Jpeg`](../../aspose.diagram/savefileformat/) が使用可能です。 |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | 生成された画像のズーム係数を取得または設定します。 |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | レンダリングするシェイプを取得または設定します。デフォルトの数は 0 です。 |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | 線や曲線、塗りつぶし領域のエッジに平滑化（アンチエイリアス）が適用されるかどうかを指定します。 |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | 生成された画像を TIFF 形式で保存する際に適用する圧縮タイプを取得または設定します。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 警告コールバックを取得または設定します。 |

### 関連項目

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


