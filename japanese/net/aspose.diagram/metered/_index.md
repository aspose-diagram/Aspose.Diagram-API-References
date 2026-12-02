---
title: "クラス Metered"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Metered クラス。メータキーを設定するメソッドを提供します"
type: docs
url: /ja/net/aspose.diagram/metered/
---
## Metered class

メーターキーを設定するメソッドを提供します。

```csharp
public class Metered
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Metered](metered/)() | このクラスの新しいインスタンスを初期化します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | 製品名を取得します |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | メーターパブリックキーとプライベートキーを設定します。メータライセンスを購入した場合、アプリケーション起動時にこの API を呼び出す必要があります。通常、これだけで十分です。ただし、消費データのアップロードが常に失敗し、24 時間を超えると、ライセンスが評価ステータスに設定されます。そのような事態を回避するために、ライセンスステータスを定期的に確認し、評価ステータスである場合は再度この API を呼び出す必要があります。 |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | 消費クレジットを取得します |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | 消費ファイルサイズを取得します |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | メーターがライセンスされているか確認します |

## 例

この例では、メーターパブリックキーとプライベートキーを設定しようとします

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

コンポーネント JAR ファイル：

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


