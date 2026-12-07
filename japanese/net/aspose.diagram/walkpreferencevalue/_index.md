---
title: "列挙型 WalkPreferenceValue"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.WalkPreferenceValue 列挙型。1 次元シェイプの端点が、動的接着で曖昧な位置に移動したときに、接着先シェイプの水平接続点または垂直接続点のどちらに移動するかを指定します。"
type: docs
url: /ja/net/aspose.diagram/walkpreferencevalue/
---
## WalkPreferenceValue enumeration

1 次元シェイプの端点が、動的グルーを使用して、シェイプが曖昧な位置に移動したときに、接着されたシェイプ上の水平または垂直の接続点に移動するかどうかを指定します。

```csharp
public enum WalkPreferenceValue
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| SideToSideConnections | `0` | デフォルト。1 次元シェイプの両端点が水平接続点（側面同士の接続）に移動します。 |
| TopToSideOrBottomToSideConnections | `1` | 1 次元シェイプの開始点が垂直接続点に、終了点が水平接続点に移動します（上部から側面、または下部から側面への接続）。 |
| SideToTopOrSideToBottomConnections | `2` | 1 次元シェイプの開始点が水平接続点に、終了点が垂直接続点に移動します（側面から上部、または側面から下部への接続）。 |
| TopToBottomConnections | `3` | 1 次元シェイプの両端点が垂直接続点に移動します（上部から下部への接続）。 |
| Undefined | `-2147483648` | 未定義。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


