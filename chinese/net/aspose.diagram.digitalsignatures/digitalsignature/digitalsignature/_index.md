---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "DigitalSignature 构造函数。digitalSignature 的构造函数。使用 .Net 实现"
type: docs
url: /zh/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

digitalSignature 的构造函数。使用 .Net 实现。

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| 证书 | X509Certificate2 | 用于签署文档的证书对象。 |
| 注释 | String | 签名的目的 |
| signTime | DateTime | 文档签署时的 UTC 时间。 |

## 示例

以下示例展示了如何创建数字签名。

```csharp
[C#]
//签名集合包含一个或多个签名，用于签署。
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//证书必须包含私钥，可以从证书文件或 Windows 证书集合构造。
//123456 是证书的密码
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//将所有签名设置到工作簿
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

### 另请参阅

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

digitalSignature 的构造函数。使用 Bouncy Castle 实现。

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| rawData | Byte[] | 包含 X.509 证书数据的字节数组。 |
| password | String | 访问 X.509 证书数据所需的密码。 |
| 注释 | String | 签名的目的 |
| signTime | DateTime | 文档签署时的 UTC 时间。 |

### 另请参阅

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


