---
title: "クラス XAMLSaveOptions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.XAMLSaveOptions クラス。ダイアグラムページを XAML にレンダリングする際に追加オプションを指定できます"
type: docs
url: /ja/net/aspose.diagram.saving/xamlsaveoptions/
---
## XAMLSaveOptions class

図ページを XAML にレンダリングする際に追加オプションを指定できるようにします。

```csharp
public class XAMLSaveOptions : SaveOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [XAMLSaveOptions](xamlsaveoptions/)() | このクラスの新しいインスタンスを初期化します。このインスタンスは [`XAML`](../../aspose.diagram/savefileformat/) 形式でドキュメントを保存するために使用できます。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 図面内の文字が Unicode で、正しいフォントが設定されていない、またはフォントがローカルにインストールされていない場合、PDF、画像、または XPS でブロックとして表示されることがあります。MingLiu や MS Gothic などの DefaultFont を設定してこれらの文字を表示してください。 |
| [PageCount](../../aspose.diagram.saving/xamlsaveoptions/pagecount/) { get; set; } | XAML でレンダリングするページ数を取得または設定します。既定は MaxValue で、ダイアグラムのすべてのページがレンダリングされることを意味します。 |
| [PageIndex](../../aspose.diagram.saving/xamlsaveoptions/pageindex/) { get; set; } | レンダリングする最初のページの 0 ベースインデックスを取得または設定します。デフォルトは 0 です。 |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xamlsaveoptions/saveforegroundpagesonly/) { get; set; } | すべてのページを画像として保存するか、前景のみを保存するかを指定します。 |
| override [SaveFormat](../../aspose.diagram.saving/xamlsaveoptions/saveformat/) { get; set; } | この保存オプションオブジェクトが使用された場合、レンダリングされたダイアグラムページが保存される形式を指定します。[`XAML`](../../aspose.diagram/savefileformat/) のみが使用可能です。 |
| [StreamProvider](../../aspose.diagram.saving/xamlsaveoptions/streamprovider/) { get; set; } | オブジェクトのエクスポートに使用する IStreamProvider を取得または設定します。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 警告コールバックを取得または設定します。 |

### 関連項目

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


