---
title: "Shape.GluedShapes"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Shape メソッド。形状に貼り付けられた形状の識別子を含む配列を返します"
type: docs
url: /ja/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

シェイプに貼り付けられているシェイプの識別子を含む配列を返します。

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| flag | GluedShapesFlags | 返される形状の接続ポイントの次元性と方向性です。可能な値については Remarks を参照してください[`GluedShapesFlags`](../../gluedshapesflags/)。 |
| categoryFilter | String | 返された形状IDの配列を、指定された categoryString と一致する形状のIDに限定してフィルタリングします。 |
| otherShape | Shape | オプション：返された形状がさらに貼り付けられる追加の形状で、[`Shape`](../) または null にできます。 |

### 戻り値

ID の Int64 配列。

### 関連項目

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


