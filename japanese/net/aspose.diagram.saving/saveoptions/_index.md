---
title: "クラス SaveOptions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.SaveOptions クラス。これは、特定の形式で図を保存する際にユーザーが追加オプションを指定できるクラスの抽象基底クラスです。"
type: docs
url: /ja/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

これは、特定の形式で図を保存する際にユーザーが追加オプションを指定できるようにするクラスの抽象基底クラスです。

```csharp
public abstract class SaveOptions
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 図面内の文字が Unicode で、正しいフォントが設定されていない、またはフォントがローカルにインストールされていない場合、PDF、画像、または XPS でブロックとして表示されることがあります。MingLiu や MS Gothic などの DefaultFont を設定してこれらの文字を表示してください。 |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | この保存オプションオブジェクトが使用される場合、ドキュメントが保存される形式を指定します。 |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 警告コールバックを取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | 指定された保存形式に適したクラスの保存オプションオブジェクトを作成します。 |

## 備考

SaveOptions クラスまたはそれから派生したクラスのインスタンスが、ストリーム Save または文字列 Save のオーバーロードに渡され、ドキュメントを保存する際にユーザーがカスタムオプションを定義できるようにします。

### 関連項目

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


