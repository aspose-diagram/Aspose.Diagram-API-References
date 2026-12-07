---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "DigitalSignature コンストラクタ。digitalSignature のコンストラクタです。.Net 実装を使用します。"
type: docs
url: /ja/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

digitalSignature のコンストラクタ。.Net 実装を使用します。

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| 証明書 | X509Certificate2 | ドキュメントの署名に使用された証明書オブジェクトです。 |
| コメント | String | 署名の目的。 |
| signTime | DateTime | ドキュメントが署名された UTC 時間です。 |

## 例

以下の例はデジタル署名の作成方法を示しています。

```csharp
[C#]
//署名コレクションには署名に必要な 1 つ以上の署名が含まれています。
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//証明書にはプライベートキーが含まれている必要があり、証明書ファイルまたは Windows 証明書コレクションから構築できます。
//123456 は証明書のパスワードです。
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//すべての署名をワークブックに設定する
wb.SetDigitalSignature(dsc);
wb.Save(@"newfile.xlsx");


[Visual Basic]
'signature collection contains one or more signature needed to sign
Dim dsc As DigitalSignatureCollection = New DigitalSignatureCollection()
'The cert must contain private key, it can be contructed from cert file or windows certificate collection.
Dim cert As X509Certificate2 = New X509Certificate2("mykey2.pfx", "123456")
'create a signature with certificate, sign purpose and sign time
Dim ds As DigitalSignature = New DigitalSignature(cert, "test for sign", DateTime.Now)
dsc.Add(ds)
Dim wb As Workbook = New Workbook()
'set all signatures to workbook
wb.SetDigitalSignature(dsc)
wb.Save("newfile.xlsx")
```

### 関連項目

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

digitalSignature のコンストラクタ。Bouncy Castle 実装を使用します。

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| rawData | Byte[] | X.509 証明書からのデータを含むバイト配列です。 |
| password | String | X.509 証明書データにアクセスするために必要なパスワードです。 |
| コメント | String | 署名の目的。 |
| signTime | DateTime | ドキュメントが署名された UTC 時間です。 |

### 関連項目

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


