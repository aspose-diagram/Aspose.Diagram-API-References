---
title: "类 Metered"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Metered 类。提供设置计量密钥的方法"
type: docs
url: /zh/net/aspose.diagram/metered/
---
## Metered class

提供设置计量密钥的方法。

```csharp
public class Metered
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Metered](metered/)() | 初始化此类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | 获取产品名称 |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | 设置计量公钥和私钥。如果您购买了计量许可证，在启动应用程序时应调用此 API，通常这就足够了。然而，如果始终未能上传消耗数据且超过 24 小时，许可证将被设置为评估状态，为避免这种情况，您应定期检查许可证状态，如果是评估状态，请再次调用此 API。 |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | 获取消耗积分 |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | 获取消耗文件大小 |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | 检查计量是否已授权 |

## 示例

在此示例中，将尝试设置计量公钥和私钥

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

组件 jar 文件：

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


