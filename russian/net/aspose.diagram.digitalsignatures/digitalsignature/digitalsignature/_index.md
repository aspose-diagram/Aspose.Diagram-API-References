---
title: "DigitalSignature.DigitalSignature"
second_title: "Справочник API Aspose.Diagram для .NET"
description: "Конструктор DigitalSignature. Конструктор digitalSignature. Использует реализацию .Net"
type: docs
url: /ru/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

Конструктор digitalSignature. Использует реализацию .Net.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parameter | Type | Описание |
| --- | --- | --- |
| сертификат | X509Certificate2 | Объект сертификата, который использовался для подписи документа. |
| комментарии | String | Назначение подписи. |
| signTime | DateTime | Время UTC, когда документ был подписан. |

## Examples

В следующем примере показано, как создать цифровую подпись.

```csharp
[C#]
//Коллекция подписей содержит одну или несколько подписей, необходимых для подписи.
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//Сертификат должен содержать закрытый ключ, его можно создать из файла сертификата или из коллекции сертификатов Windows.
//123456 — пароль сертификата
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//установить все подписи в книгу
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

### См. также

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

Конструктор digitalSignature. Использует реализацию Bouncy Castle.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parameter | Type | Описание |
| --- | --- | --- |
| rawData | Byte[] | Массив байтов, содержащий данные из сертификата X.509. |
| password | String | Пароль, необходимый для доступа к данным сертификата X.509. |
| комментарии | String | Назначение подписи. |
| signTime | DateTime | Время UTC, когда документ был подписан. |

### См. также

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


