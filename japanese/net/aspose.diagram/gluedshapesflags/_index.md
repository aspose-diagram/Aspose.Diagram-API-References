---
title: "列挙体 GluedShapesFlags"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.GluedShapesFlags 列挙体。接続ポイントが特定のシェイプに接着された際の次元性と方向性に基づいて、Shape.GluedShapes メソッドに渡されるシェイプを返すかどうかを識別する定数を指定します"
type: docs
url: /ja/net/aspose.diagram/gluedshapesflags/
---
## GluedShapesFlags enumeration

特定のシェイプに貼り付けられた接続ポイントの次元性と方向性に基づいて、返すシェイプを識別する定数を指定します。これらは Shape.GluedShapes メソッドに渡されます。

```csharp
public enum GluedShapesFlags
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| GluedShapesAll1D | `0` | このシェイプに接着されているすべての 1-D シェイプの ID を返します。 |
| GluedShapesIncoming1D | `1` | このシェイプに終点が接着されている 1-D シェイプの ID を返します。 |
| GluedShapesOutgoing1D | `2` | このシェイプに始点が接着されている 1-D シェイプの ID を返します。 |
| GluedShapesAll2D | `3` | このシェイプに接着されているすべての 2-D シェイプと、このシェイプが接着されているすべての 2-D シェイプの ID を返します。 |
| GluedShapesIncoming2D | `4` | ソースオブジェクトが 1-D シェイプの場合、始点が接着されている 2-D シェイプの ID を返します。ソースオブジェクトが 2-D シェイプの場合、このシェイプに接着されている 2-D シェイプの ID を返します。 |
| GluedShapesOutgoing2D | `5` | ソースオブジェクトが 1-D シェイプの場合、終点が接着されている 2-D シェイプの ID を返します。ソースオブジェクトが 2-D シェイプの場合、このシェイプが接着されている 2-D シェイプの ID を返します。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


