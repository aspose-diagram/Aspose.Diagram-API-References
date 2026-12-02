---
title: "列挙体 OptionsValue"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.OptionsValue 列挙体。オプションの符号なし整数。データレコードセットに適用するオプション。可能な値は、以下の表に示すものの1つ以上の組み合わせにすることができます。"
type: docs
url: /ja/net/aspose.diagram/optionsvalue/
---
## OptionsValue enumeration

オプションの符号なし整数。データレコードセットに適用するオプションです。可能な値は、以下の表に示されたものの1つ以上の組み合わせです。

```csharp
[Flags]
public enum OptionsValue
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| NoExternalDataUI | `1` | データレコードセット内のデータが外部データ ウィンドウに表示されるのを防止します。 |
| NoAdvConfig | `4` | データレコードセットの「リフレッシュの構成」ダイアログ ボックスにおけるデータレコードセットの更新方法に対するユーザーの制御を制限します。特に、ユーザーは主キーを変更したり、シェイプ データの上書きタイミングを指定したりできませんが、リフレッシュ間隔を設定したり、データ ソースを変更したりすることは可能です。 |
| NoRefreshUI | `2` | データレコードセットが「データのリフレッシュ」ダイアログ ボックスに表示されるのを防止します。 |
| NoLinkOnPaste | `10` | シェイプをコピーまたはカットしたときに、シェイプ データ リンクをクリップボードにコピーしません。 |
| DelayQuery | `8` | データレコードセットが次にリフレッシュされるまで、コマンド文字列クエリを実行しません。 |
| Undefined | `FFFFFFFF80000000` | 未定義。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


