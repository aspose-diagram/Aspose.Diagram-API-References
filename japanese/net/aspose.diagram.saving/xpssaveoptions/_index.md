---
title: "クラス XPSSaveOptions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.XPSSaveOptions クラス。XPS に図ページをレンダリングする際に追加オプションを指定できます"
type: docs
url: /ja/net/aspose.diagram.saving/xpssaveoptions/
---
## XPSSaveOptions class

図ページを XPS にレンダリングする際に追加オプションを指定できるようにします。

```csharp
public class XPSSaveOptions : SaveOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [XPSSaveOptions](xpssaveoptions/)() | このクラスの新しいインスタンスを初期化します。このインスタンスは、[`XPS`](../../aspose.diagram/savefileformat/) 形式でドキュメントを保存するために使用できます。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 図面内の文字が Unicode で、正しいフォントが設定されていない、またはフォントがローカルにインストールされていない場合、PDF、画像、または XPS でブロックとして表示されることがあります。MingLiu や MS Gothic などの DefaultFont を設定してこれらの文字を表示してください。 |
| [ExportHiddenPage](../../aspose.diagram.saving/xpssaveoptions/exporthiddenpage/) { get; set; } | 非表示ページをエクスポートするかどうかを定義します。 |
| [PageCount](../../aspose.diagram.saving/xpssaveoptions/pagecount/) { get; set; } | XPS でレンダリングするページ数を取得または設定します。デフォルトは MaxValue で、これは図のすべてのページがレンダリングされることを意味します。 |
| [PageIndex](../../aspose.diagram.saving/xpssaveoptions/pageindex/) { get; set; } | レンダリングする最初のページの 0 ベースインデックスを取得または設定します。デフォルトは 0 です。 |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xpssaveoptions/saveforegroundpagesonly/) { get; set; } | すべてのページを画像として保存するか、前景のみを保存するかを指定します。 |
| override [SaveFormat](../../aspose.diagram.saving/xpssaveoptions/saveformat/) { get; set; } | この保存オプションオブジェクトが使用される場合、レンダリングされた図ページが保存される形式を指定します。[`XPS`](../../aspose.diagram/savefileformat/) のみが使用可能です。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 警告コールバックを取得または設定します。 |

### 関連項目

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


