---
title: "Класс DigitalSignature"
second_title: "Справочник API Aspose.Diagram для .NET"
description: "Класс Aspose.Diagram.DigitalSignatures.DigitalSignature. Подпись в файле"
type: docs
url: /ru/net/aspose.diagram.digitalsignatures/digitalsignature/
---
## DigitalSignature class

Подпись в файле.

```csharp
public class DigitalSignature
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [DigitalSignature](digitalsignature/#constructor_1)(X509Certificate2, string, DateTime) | Конструктор digitalSignature. Использует реализацию .Net. |
| [DigitalSignature](digitalsignature/#constructor)(byte[], string, string, DateTime) | Конструктор digitalSignature. Использует реализацию Bouncy Castle. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Certificate](../../aspose.diagram.digitalsignatures/digitalsignature/certificate/) { get; set; } |  |
| [Comments](../../aspose.diagram.digitalsignatures/digitalsignature/comments/) { get; set; } | Назначение подписи. |
| [Id](../../aspose.diagram.digitalsignatures/digitalsignature/id/) { get; set; } | Указывает GUID, который может быть сопоставлен с GUID строки подписи, хранящейся в содержимом документа. Значение по умолчанию — Empty (все нули) Guid. |
| [Image](../../aspose.diagram.digitalsignatures/digitalsignature/image/) { get; set; } | Указывает изображение для цифровой подписи. Значение по умолчанию — null. |
| [IsValid](../../aspose.diagram.digitalsignatures/digitalsignature/isvalid/) { get; } | Если эта цифровая подпись действительна и документ не был изменён, это значение будет true. |
| [ProviderId](../../aspose.diagram.digitalsignatures/digitalsignature/providerid/) { get; set; } | Указывает идентификатор класса поставщика подписи. Значение по умолчанию — Empty (все нули) Guid. |
| [SignTime](../../aspose.diagram.digitalsignatures/digitalsignature/signtime/) { get; set; } | Время подписи документа. |
| [Text](../../aspose.diagram.digitalsignatures/digitalsignature/text/) { get; set; } | Указывает текст фактической подписи в цифровой подписи. Значение по умолчанию — Empty. |
| [XAdESType](../../aspose.diagram.digitalsignatures/digitalsignature/xadestype/) { get; set; } | Тип XAdES. Значение по умолчанию — None (XAdES отключён). |

### См. также

* namespace [Aspose.Diagram.DigitalSignatures](../../aspose.diagram.digitalsignatures/)
* assembly [Aspose.Diagram](../../)


