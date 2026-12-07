---
title: "Page.ConnectShapesViaConnector"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Page メソッド。コネクタでシェイプを接続する"
type: docs
url: /ja/net/aspose.diagram/page/connectshapesviaconnector/
---
## ConnectShapesViaConnector(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) {#connectshapesviaconnector}

コネクタを使用してシェイプを接続します。

```csharp
public void ConnectShapesViaConnector(Shape shapeFrom, ConnectionPointPlace placeFrom, 
    Shape shapeTo, ConnectionPointPlace placeTo, Shape connector)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| shapeFrom | Shape | コネクタが開始するシェイプは [`Shape`](../../shape/) です。 |
| placeFrom | ConnectionPointPlace | コネクタが接続される最初のシェイプ上の位置は [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/) です。 |
| shapeTo | Shape | コネクタが終了するシェイプは [`Shape`](../../shape/) です。 |
| placeTo | ConnectionPointPlace | コネクタが接続される2番目のシェイプ上の位置は [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/) です。 |
| connector | Shape | タイプが Dynamic connector のシェイプは [`Shape`](../../shape/) です。 |

### 関連項目

* class [Shape](../../shape/)
* enum [ConnectionPointPlace](../../../aspose.diagram.manipulation/connectionpointplace/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnector(long, ConnectionPointPlace, long, ConnectionPointPlace, long) {#connectshapesviaconnector_1}

コネクタを使用してシェイプを接続します。

```csharp
public void ConnectShapesViaConnector(long shapeFromId, ConnectionPointPlace placeFrom, 
    long shapeToId, ConnectionPointPlace placeTo, long connectorId)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| shapeFromId | Int64 | コネクタが始まるシェイプの ID（[`Shape`](../../shape/)）。 |
| placeFrom | ConnectionPointPlace | コネクタが接続される最初のシェイプ上の位置は [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/) です。 |
| shapeToId | Int64 | コネクタが終了するシェイプの ID [`Shape`](../../shape/)。 |
| placeTo | ConnectionPointPlace | コネクタが接続される2番目のシェイプ上の位置は [`ConnectionPointPlace`](../../../aspose.diagram.manipulation/connectionpointplace/) です。 |
| connectorId | Int64 | タイプが Dynamic connector のシェイプの ID [`Shape`](../../shape/)。 |

### 関連項目

* enum [ConnectionPointPlace](../../../aspose.diagram.manipulation/connectionpointplace/)
* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)

---

## ConnectShapesViaConnector(long, string, long, string, long) {#connectshapesviaconnector_2}

コネクタを使用してシェイプを接続します。

```csharp
public void ConnectShapesViaConnector(long shapeFromId, string fromConnectionName, long shapeToId, 
    string toConnectionName, long connectorId)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| shapeFromId | Int64 | コネクタが始まるシェイプの ID（[`Shape`](../../shape/)）。 |
| fromConnectionName | String | コネクタが接続される最初のシェイプ上の接続名です。 |
| shapeToId | Int64 | コネクタが終了するシェイプの ID [`Shape`](../../shape/)。 |
| toConnectionName | String | コネクタが接続される2番目のシェイプ上の接続名。 |
| connectorId | Int64 | タイプが Dynamic connector のシェイプの ID [`Shape`](../../shape/)。 |

### 関連項目

* class [Page](../)
* namespace [Aspose.Diagram](../../page/)
* assembly [Aspose.Diagram](../../../)


