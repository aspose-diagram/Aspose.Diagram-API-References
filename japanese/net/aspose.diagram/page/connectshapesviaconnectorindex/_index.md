---
title: "Page.ConnectShapesViaConnectorIndex"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Page メソッド。コネクタインデックスでシェイプを接続します"
type: docs
url: /ja/net/aspose.diagram/page/connectshapesviaconnectorindex/
---
## ConnectShapesViaConnectorIndex(long, int, long, int, long) {#connectshapesviaconnectorindex_1}

コネクタインデックスを使用してシェイプを接続します。

```csharp
public void ConnectShapesViaConnectorIndex(long shapeFromId, int fromIndex, long shapeToId, 
    int toIndex, long connectorId)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| shapeFromId | Int64 | コネクタが始まるシェイプの ID（[`Shape`](../../shape/)）。 |
| fromIndex | Int32 | 最初のシェイプ上の接続インデックス |
| shapeToId | Int64 | コネクタが終了するシェイプの ID [`Shape`](../../shape/)。 |
| toIndex | Int32 | 2番目のシェイプ上の接続インデックス |
| connectorId | Int64 | タイプが Dynamic connector のシェイプの ID [`Shape`](../../shape/)。 |

### 関連項目

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnectorIndex(Shape, int, Shape, int, Shape) {#connectshapesviaconnectorindex}

コネクタインデックスを使用してシェイプを接続します。

```csharp
public void ConnectShapesViaConnectorIndex(Shape shapeFrom, int fromIndex, Shape shapeTo, 
    int toIndex, Shape connector)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| shapeFrom | Shape | コネクタが開始するシェイプは [`Shape`](../../shape/) です。 |
| fromIndex | Int32 | 最初のシェイプ上の接続インデックス |
| shapeTo | Shape | コネクタが終了するシェイプは [`Shape`](../../shape/) です。 |
| toIndex | Int32 | 2番目のシェイプ上の接続インデックス |
| connector | Shape | タイプが Dynamic connector のシェイプは [`Shape`](../../shape/) です。 |

### 関連項目

* class [Shape](../../shape/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)


