---
title: "クラス EventItem"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.EventItem クラス。イベントコードをカプセル化します。EventItem 要素は、アドオンを実行するか、イベントの通知を呼び出し元プログラムに送信するという 2 種類のアクションをトリガーできます。"
type: docs
url: /ja/net/aspose.diagram/eventitem/
---
## EventItem class

イベント コードをカプセル化します。EventItem 要素は 2 種類のアクションをトリガーできます：アドオンを実行するか、またはイベントの通知を呼び出し元プログラムに送信するかです。

```csharp
public class EventItem
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [EventItem](eventitem/)() | コンストラクタ。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Action](../../aspose.diagram/eventitem/action/) { get; set; } | 親 EventItem 要素のアクションコードを指定します。EventItem 要素を DatadiagramML ファイルに保存するには、永続可能である必要があります。現在、永続可能なイベントが持つことのできる唯一の有効なアクションコードは 1（ONEVENT_ACT_RUNADDON）です。 |
| [Enabled](../../aspose.diagram/eventitem/enabled/) { get; set; } | イベントが有効か無効かを示すフラグを表します。 |
| [EventCode](../../aspose.diagram/eventitem/eventcode/) { get; set; } | アドオンをトリガーするイベントを示すコードです。イベントコードの詳細については、Microsoft Visio 2007 Automation Reference の「Event Codes」を参照してください。 |
| [ID](../../aspose.diagram/eventitem/id/) { get; set; } | イベントの ID。 |
| [Target](../../aspose.diagram/eventitem/target/) { get; set; } | イベントのターゲットを指定します。 |
| [TargetArgs](../../aspose.diagram/eventitem/targetargs/) { get; set; } | イベントのターゲットに送信される引数を含む文字列を指定します。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


