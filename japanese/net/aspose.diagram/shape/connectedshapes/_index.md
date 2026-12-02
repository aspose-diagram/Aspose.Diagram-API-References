---
title: "Shape.ConnectedShapes"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Shape method. 接続されているシェイプの識別子 ID を含む配列を返します。"
type: docs
url: /ja/net/aspose.diagram/shape/connectedshapes/
---
## Shape.ConnectedShapes method

シェイプに接続されているシェイプの識別子（ID）を含む配列を返します。

```csharp
public long[] ConnectedShapes(ConnectedShapesFlags flag, string categoryFilter)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| flag | ConnectedShapesFlags | コネクタの方向性で返されたシェイプ ID の配列をフィルタリングします。可能な値については Remarks を参照してください[`ConnectedShapesFlags`](../../connectedshapesflags/)。 |
| categoryFilter | String | 返された形状IDの配列を、指定された categoryString と一致する形状のIDに限定してフィルタリングします。 |

### 戻り値

ID の Int64 配列。

### 関連項目

* enum [ConnectedShapesFlags](../../connectedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


