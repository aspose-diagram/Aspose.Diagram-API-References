---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram لـ .NET مرجع API"
description: "منشئ DigitalSignature. منشئ digitalSignature. يستخدم تنفيذ .Net"
type: docs
url: /ar/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

منشئ digitalSignature. يستخدم تنفيذ .Net.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| شهادة | X509Certificate2 | كائن الشهادة الذي تم استخدامه لتوقيع المستند. |
| تعليقات | String | الغرض من التوقيع. |
| signTime | DateTime | وقت UTC عندما تم توقيع المستند. |

## الأمثلة

المثال التالي يوضح كيفية إنشاء توقيع رقمي.

```csharp
[C#]
//مجموعة التوقيع تحتوي على توقيع واحد أو أكثر مطلوب للتوقيع
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//يجب أن تحتوي الشهادة على مفتاح خاص، ويمكن إنشاؤها من ملف شهادة أو من مجموعة شهادات Windows.
//123456 هو كلمة مرور الشهادة
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//تعيين جميع التوقيعات إلى دفتر العمل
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

### انظر أيضًا

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

منشئ digitalSignature. يستخدم تنفيذ Bouncy Castle.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rawData | Byte[] | مصفوفة بايت تحتوي على بيانات من شهادة X.509. |
| كلمة المرور | String | كلمة المرور المطلوبة للوصول إلى بيانات شهادة X.509. |
| تعليقات | String | الغرض من التوقيع. |
| signTime | DateTime | وقت UTC عندما تم توقيع المستند. |

### انظر أيضًا

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


