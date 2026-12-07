---
title: "SnapSettings 列挙体"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.SnapSettings 列挙体。ウィンドウでスナップが有効なときにシェイプがスナップする対象オブジェクトを指定します。値は複数の値の合計になる場合があります。"
type: docs
url: /ja/net/aspose.diagram/snapsettings/
---
## SnapSettings enumeration

ウィンドウでスナップが有効なときにシェイプがスナップするオブジェクトを指定します。値は複数の値の合計になる場合があります。

```csharp
[Flags]
public enum SnapSettings
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| None | `0` | 何もスナップしません。 |
| RulerSubdivisions | `1` | 定規の細分にスナップします。 |
| Grid | `2` | グリッドにスナップします。 |
| Guides | `4` | ガイドにスナップします。 |
| Handles | `8` | 選択ハンドルにスナップします。 |
| Vertices | `10` | 頂点にスナップします。 |
| ConnectionPoints | `20` | 接続ポイントにスナップします。 |
| Geometry | `100` | シェイプの表示エッジにスナップします。 |
| AlignmentBox | `200` | 配置ボックスにスナップします。 |
| Extensions | `400` | シェイプ拡張オプションにスナップします。 |
| Disabled | `8000` | スナップが無効です。 |
| Intersections | `10000` | 交点にスナップします。 |
| Undefined | `FFFFFFFF80000000` | 未定義。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


