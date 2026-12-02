---
title: "クラス IssueTarget"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.IssueTarget クラス。親検証問題の対象に応じて、ページのみ、またはページとシェイプの両方を指定します。親検証問題の対象がドキュメントの場合、IssueTarget はページもシェイプも指定しません。"
type: docs
url: /ja/net/aspose.diagram/issuetarget/
---
## IssueTarget class

親検証問題の対象に応じて、親検証問題が関連付けられるページ、またはページとシェイプの両方を指定します。親検証問題の対象がドキュメントの場合、IssueTarget はページもシェイプも指定しません。

```csharp
public class IssueTarget
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [IssueTarget](issuetarget/)(long, long) | コンストラクタ。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [PageId](../../aspose.diagram/issuetarget/pageid/) { get; set; } | ページの一意の識別子を指定します。このページは親の検証問題に関連付けられています。対象がドキュメントの場合、PageID の値は 0xFFFFFFFF に設定できます。 |
| [ShapeId](../../aspose.diagram/issuetarget/shapeid/) { get; set; } | シェイプの一意の識別子を指定します。このシェイプは親の検証問題に関連付けられています。対象がドキュメントまたはページの場合、ShapeID の値は 0xFFFFFFFF に設定できます。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


