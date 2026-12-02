---
title: "列挙型 InterpolationMode"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.InterpolationMode 列挙型。InterpolationMode 列挙体は、画像が拡大縮小または回転される際に使用されるアルゴリズムを指定します。"
type: docs
url: /ja/net/aspose.diagram.saving/interpolationmode/
---
## InterpolationMode enumeration

InterpolationMode 列挙体は、画像が拡大縮小または回転される際に使用されるアルゴリズムを指定します。

```csharp
public enum InterpolationMode
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| Invalid | `-1` | QualityMode 列挙体の Invalid 要素に相当します。 |
| Default | `0` | デフォルトモードを指定します。 |
| Low | `1` | 低品質の補間を指定します。 |
| High | `2` | 高品質の補間を指定します。 |
| Bilinear | `3` | 双一次補間を指定します。事前フィルタリングは行われません。このモードは画像を元のサイズの 50% 未満に縮小する場合には適しません。 |
| Bicubic | `4` | 双三次補間を指定します。事前フィルタリングは行われません。このモードは画像を元のサイズの 25% 未満に縮小する場合には適しません。 |
| NearestNeighbor | `5` | 最近傍補間を指定します。 |
| HighQualityBilinear | `6` | 高品質の双一次補間を指定します。高品質な縮小を保証するために事前フィルタリングが実行されます。 |
| HighQualityBicubic | `7` | 高品質の双三次補間を指定します。高品質な縮小を保証するために事前フィルタリングが実行されます。このモードは最高品質の変換画像を生成します。 |

### 関連項目

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


