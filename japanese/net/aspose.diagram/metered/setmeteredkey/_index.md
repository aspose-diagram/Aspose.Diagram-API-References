---
title: "Metered.SetMeteredKey"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Metered メソッド。metered public と private key を設定します。アプリケーション起動時に metered ライセンスを購入した場合、この API を通常通り呼び出すだけで十分です。ただし、消費データのアップロードが常に失敗し、24 時間を超えるとライセンスが評価ステータスに設定されます。そのようなケースを防ぐため、ライセンスステータスを定期的に確認し、評価ステータスの場合は再度この API を呼び出す必要があります"
type: docs
url: /ja/net/aspose.diagram/metered/setmeteredkey/
---
## Metered.SetMeteredKey method

メーターパブリックキーとプライベートキーを設定します。メータライセンスを購入した場合、アプリケーション起動時にこの API を呼び出す必要があります。通常、これだけで十分です。ただし、消費データのアップロードが常に失敗し、24 時間を超えると、ライセンスが評価ステータスに設定されます。そのような事態を回避するために、ライセンスステータスを定期的に確認し、評価ステータスである場合は再度この API を呼び出す必要があります。

```csharp
public void SetMeteredKey(string publicKey, string privateKey)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| publicKey | String | 公開キー |
| privateKey | String | 秘密キー |

### 関連項目

* class [Metered](../)
* namespace [Aspose.Diagram](../../metered/)
* assembly [Aspose.Diagram](../../../)


