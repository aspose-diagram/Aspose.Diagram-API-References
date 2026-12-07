---
title: "クラス DigitalSignature"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.DigitalSignatures.DigitalSignature クラス。ファイル内の署名"
type: docs
url: /ja/net/aspose.diagram.digitalsignatures/digitalsignature/
---
## DigitalSignature class

ファイル内の署名。

```csharp
public class DigitalSignature
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [DigitalSignature](digitalsignature/#constructor_1)(X509Certificate2, string, DateTime) | digitalSignature のコンストラクタ。.Net 実装を使用します。 |
| [DigitalSignature](digitalsignature/#constructor)(byte[], string, string, DateTime) | digitalSignature のコンストラクタ。Bouncy Castle 実装を使用します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Certificate](../../aspose.diagram.digitalsignatures/digitalsignature/certificate/) { get; set; } |  |
| [Comments](../../aspose.diagram.digitalsignatures/digitalsignature/comments/) { get; set; } | 署名の目的。 |
| [Id](../../aspose.diagram.digitalsignatures/digitalsignature/id/) { get; set; } | ドキュメント内容に保存されている署名行の GUID と照合できる GUID を指定します。デフォルト値は Empty（すべてゼロ）Guid です。 |
| [Image](../../aspose.diagram.digitalsignatures/digitalsignature/image/) { get; set; } | デジタル署名の画像を指定します。デフォルト値は null です。 |
| [IsValid](../../aspose.diagram.digitalsignatures/digitalsignature/isvalid/) { get; } | このデジタル署名が有効で、ドキュメントが改ざんされていない場合、この値は true になります。 |
| [ProviderId](../../aspose.diagram.digitalsignatures/digitalsignature/providerid/) { get; set; } | 署名プロバイダーのクラス ID を指定します。デフォルト値は Empty（すべてゼロ）Guid です。 |
| [SignTime](../../aspose.diagram.digitalsignatures/digitalsignature/signtime/) { get; set; } | ドキュメントが署名された時刻。 |
| [Text](../../aspose.diagram.digitalsignatures/digitalsignature/text/) { get; set; } | デジタル署名内の実際の署名テキストを指定します。デフォルト値は Empty です。 |
| [XAdESType](../../aspose.diagram.digitalsignatures/digitalsignature/xadestype/) { get; set; } | XAdES タイプ。デフォルト値は None（XAdES はオフ）。 |

### 関連項目

* namespace [Aspose.Diagram.DigitalSignatures](../../aspose.diagram.digitalsignatures/)
* assembly [Aspose.Diagram](../../)


