---
title: "DigitalSignature 클래스"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.DigitalSignatures.DigitalSignature 클래스. 파일 내 서명"
type: docs
url: /ko/net/aspose.diagram.digitalsignatures/digitalsignature/
---
## DigitalSignature class

파일 내 서명.

```csharp
public class DigitalSignature
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [DigitalSignature](digitalsignature/#constructor_1)(X509Certificate2, string, DateTime) | digitalSignature 생성자. .Net 구현을 사용합니다. |
| [DigitalSignature](digitalsignature/#constructor)(byte[], string, string, DateTime) | digitalSignature 생성자. Bouncy Castle 구현을 사용합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Certificate](../../aspose.diagram.digitalsignatures/digitalsignature/certificate/) { get; set; } |  |
| [Comments](../../aspose.diagram.digitalsignatures/digitalsignature/comments/) { get; set; } | 서명의 목적. |
| [Id](../../aspose.diagram.digitalsignatures/digitalsignature/id/) { get; set; } | 문서 내용에 저장된 서명 라인의 GUID와 교차 참조할 수 있는 GUID를 지정합니다. 기본값은 Empty(모두 0인) Guid입니다. |
| [Image](../../aspose.diagram.digitalsignatures/digitalsignature/image/) { get; set; } | 디지털 서명을 위한 이미지를 지정합니다. 기본값은 null입니다. |
| [IsValid](../../aspose.diagram.digitalsignatures/digitalsignature/isvalid/) { get; } | 이 디지털 서명이 유효하고 문서가 변조되지 않은 경우, 이 값은 true가 됩니다. |
| [ProviderId](../../aspose.diagram.digitalsignatures/digitalsignature/providerid/) { get; set; } | 서명 제공자의 클래스 ID를 지정합니다. 기본값은 Empty(모두 0인) Guid입니다. |
| [SignTime](../../aspose.diagram.digitalsignatures/digitalsignature/signtime/) { get; set; } | 문서가 서명된 시간. |
| [Text](../../aspose.diagram.digitalsignatures/digitalsignature/text/) { get; set; } | 디지털 서명에 실제 서명의 텍스트를 지정합니다. 기본값은 Empty입니다. |
| [XAdESType](../../aspose.diagram.digitalsignatures/digitalsignature/xadestype/) { get; set; } | XAdES 유형. 기본값은 None(XAdES가 꺼져 있음)입니다. |

### 또 보기

* namespace [Aspose.Diagram.DigitalSignatures](../../aspose.diagram.digitalsignatures/)
* assembly [Aspose.Diagram](../../)


