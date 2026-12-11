---
title: "Sınıf Metered"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.Metered sınıfı. Metreli anahtarı ayarlamak için yöntemler sağlar"
type: docs
url: /tr/net/aspose.diagram/metered/
---
## Metered class

Ölçülen anahtarı ayarlamak için yöntemler sağlar.

```csharp
public class Metered
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Metered](metered/)() | Bu sınıfın yeni bir örneğini başlatır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [GetProductName](../../aspose.diagram/metered/getproductname/)() | Ürün adını alır |
| [SetMeteredKey](../../aspose.diagram/metered/setmeteredkey/)(string, string) | Metreli genel ve özel anahtarı ayarlar. Metreli lisansı satın alırsanız, uygulamayı başlattığınızda bu API çağrılmalıdır, genellikle bu yeterlidir. Ancak, tüketim verilerini yükleme sürekli başarısız olur ve 24 saati aşarsa, lisans değerlendirme durumuna ayarlanır; böyle bir durumu önlemek için lisans durumunu düzenli olarak kontrol etmelisiniz, eğer değerlendirme durumundaysa, bu API'yi tekrar çağırın. |
| static [GetConsumptionCredit](../../aspose.diagram/metered/getconsumptioncredit/)() | Tüketim kredisini alır |
| static [GetConsumptionQuantity](../../aspose.diagram/metered/getconsumptionquantity/)() | Tüketim dosya boyutunu alır |
| static [IsMeteredLicensed](../../aspose.diagram/metered/ismeteredlicensed/)() | Metreli lisanslı olup olmadığını kontrol edin |

## Örnekler

Bu örnekte, metreli genel ve özel anahtarı ayarlamaya çalışılacaktır

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

bileşen jar dosyası:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Ayrıca Bakınız

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


