---
title: "类 DigitalSignature"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.DigitalSignatures.DigitalSignature 类。文件中的签名"
type: docs
url: /zh/net/aspose.diagram.digitalsignatures/digitalsignature/
---
## DigitalSignature class

文件中的签名。

```csharp
public class DigitalSignature
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [DigitalSignature](digitalsignature/#constructor_1)(X509Certificate2, string, DateTime) | digitalSignature 的构造函数。使用 .Net 实现。 |
| [DigitalSignature](digitalsignature/#constructor)(byte[], string, string, DateTime) | digitalSignature 的构造函数。使用 Bouncy Castle 实现。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Certificate](../../aspose.diagram.digitalsignatures/digitalsignature/certificate/) { get; set; } |  |
| [Comments](../../aspose.diagram.digitalsignatures/digitalsignature/comments/) { get; set; } | 签名的目的 |
| [Id](../../aspose.diagram.digitalsignatures/digitalsignature/id/) { get; set; } | 指定一个 GUID，可与文档内容中存储的签名行的 GUID 进行交叉引用。默认值为 Empty（全为零）Guid。 |
| [Image](../../aspose.diagram.digitalsignatures/digitalsignature/image/) { get; set; } | 指定数字签名的图像。默认值为 null。 |
| [IsValid](../../aspose.diagram.digitalsignatures/digitalsignature/isvalid/) { get; } | 如果此数字签名有效且文档未被篡改，则此值为 true。 |
| [ProviderId](../../aspose.diagram.digitalsignatures/digitalsignature/providerid/) { get; set; } | 指定签名提供程序的类 ID。默认值为 Empty（全为零）Guid。 |
| [SignTime](../../aspose.diagram.digitalsignatures/digitalsignature/signtime/) { get; set; } | 文档签署的时间。 |
| [Text](../../aspose.diagram.digitalsignatures/digitalsignature/text/) { get; set; } | 指定数字签名中实际签名的文本。默认值为 Empty。 |
| [XAdESType](../../aspose.diagram.digitalsignatures/digitalsignature/xadestype/) { get; set; } | XAdES 类型。默认值为 None（XAdES 已关闭）。 |

### 另请参阅

* namespace [Aspose.Diagram.DigitalSignatures](../../aspose.diagram.digitalsignatures/)
* assembly [Aspose.Diagram](../../)


