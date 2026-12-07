---
title: "Diagram.AddShape"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Diagram メソッド。マスターで作成されたシェイプを特定のページに追加します。"
type: docs
url: /ja/net/aspose.diagram/diagram/addshape/
---
## AddShape(Shape, string, int) {#addshape}

マスターで作成されたシェイプを特定のページに追加します。

```csharp
public long AddShape(Shape newShape, string masterName, int pageNumber)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| newShape | Shape | 新しいシェイプオブジェクト[`Shape`](../../shape/)。 |
| masterName | String | マスターの名前です。 |
| pageNumber | Int32 | ページのインデックスです。 |

### 戻り値

指定されたページのシェイプコレクション内のシェイプの一意の IDです。

### 関連項目

* class [Shape](../../shape/)
* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, string, int) {#addshape_2}

定義された PinX と PinY を持つページ上にマスターで作成されたシェイプを追加します。

```csharp
public long AddShape(double pinX, double pinY, string masterName, int pageNumber)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| pinX | Double | ページに対するシェイプのピン（回転中心）の x 座標を指定します。 |
| pinY | Double | ページに対するシェイプのピン（回転中心）の y 座標を指定します。 |
| masterName | String | マスターの名前です。 |
| pageNumber | Int32 | ページのインデックスです。 |

### 戻り値

指定されたページのシェイプコレクション内のシェイプの一意の IDです。

### 関連項目

* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)

---

## AddShape(double, double, double, double, string, int) {#addshape_1}

定義された PinX、PinY、幅、そして高さを持つページ上にマスターで作成されたシェイプを追加します。

```csharp
public long AddShape(double pinX, double pinY, double width, double height, string masterName, 
    int pageNumber)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| pinX | Double | ページに対するシェイプのピン（回転中心）の x 座標を指定します。 |
| pinY | Double | ページに対するシェイプのピン（回転中心）の y 座標を指定します。 |
| width | Double | シェイプの幅をインチ単位で指定します。 |
| height | Double | シェイプの高さをインチ単位で指定します。 |
| masterName | String | マスターの名前です。 |
| pageNumber | Int32 | ページのインデックスです。 |

### 戻り値

指定されたページのシェイプコレクション内のシェイプの一意の IDです。

### 関連項目

* class [Diagram](../)
* namespace [Aspose.Diagram](../../diagram/)
* assembly [Aspose.Diagram](../../../)


