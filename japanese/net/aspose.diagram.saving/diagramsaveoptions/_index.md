---
title: "クラス DiagramSaveOptions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.DiagramSaveOptions クラス。Visio VDXVSX 形式で図を保存する際に追加オプションを指定するために使用できます。"
type: docs
url: /ja/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

図を Visio (VDX\\VSX) 形式で保存する際に追加オプションを指定するために使用できます。

```csharp
public class DiagramSaveOptions : SaveOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | このクラスの新しいインスタンスを初期化します。このインスタンスは VDX 形式で図を保存するために使用できます。 |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | このクラスの新しいインスタンスを初期化します。このインスタンスは VDX または VSX 形式で図を保存するために使用できます。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | ページを拡大して描画内容に合わせる必要があるかどうかを定義します。 |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 図面内の文字が Unicode で、正しいフォントが設定されていない、またはフォントがローカルにインストールされていない場合、PDF、画像、または XPS でブロックとして表示されることがあります。MingLiu や MS Gothic などの DefaultFont を設定してこれらの文字を表示してください。 |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | この保存オプションオブジェクトが使用される場合に、レンダリングされた図が保存される形式を指定します。[`VDX`](../../aspose.diagram/savefileformat/) または [`VSX`](../../aspose.diagram/savefileformat/) にできます。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 警告コールバックを取得または設定します。 |

## 備考

現在は SaveFormat プロパティのみを提供していますが、将来的には他のオプションが追加される予定です。

### 関連項目

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


