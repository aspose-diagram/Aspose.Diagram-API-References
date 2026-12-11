---
title: "열거형 PdfPermissions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.PdfPermissions 열거형. PDF 문서에 대한 사용자 권한을 지정합니다."
type: docs
url: /ko/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

PDF 문서에 대한 사용자 권한을 지정합니다.

```csharp
[Flags]
public enum PdfPermissions
```

### 값들

| 이름 | 값 | 설명 |
| --- | --- | --- |
| DisallowAll | `0` | PDF 문서에 대한 모든 작업을 금지합니다. 이것이 기본값입니다. |
| Printing | `4` | 문서 인쇄를 허용합니다. |
| ModifyContents | `8` | 문서 내용을 수정하는 것을 허용합니다. |
| ContentCopy | `10` | 문서에서 텍스트와 그래픽을 복사하거나 추출하는 것을 허용합니다. 접근성 목적을 위한 추출도 포함됩니다. |
| ModifyAnnotations | `20` | 텍스트 주석을 추가하거나 수정하는 것을 허용합니다. RC4 40비트 암호화를 사용할 경우, 이 옵션은 양식 필드 입력도 허용합니다. |
| FillIn | `100` | 양식을 작성하고 문서에 서명하는 것을 허용합니다. RC4 40비트 암호화를 사용할 경우, 이 옵션은 무시되며 ModifyAnnotations가 설정된 경우 언제든지 양식 입력이 허용됩니다. |
| ContentCopyForAccessibility | `200` | 장애인 접근성을 지원하거나 기타 목적을 위해 텍스트와 그래픽을 추출하는 것을 허용합니다. RC4 40비트 암호화를 사용할 경우, 이 옵션은 무시되며 ContentCopy가 설정된 경우 접근성이 허용됩니다. |
| DocumentAssembly | `400` | 문서를 조립하는 것을 허용합니다: 페이지 삽입, 회전, 삭제 및 북마크나 썸네일 이미지와 같은 탐색 요소 생성. RC4 40비트 암호화를 사용할 경우, 이 옵션은 무시되며 ModifyContents가 설정된 경우 문서 조립이 허용됩니다. |
| HighResolutionPrinting | `804` | 가능한 최고 해상도로 문서를 인쇄하는 것을 허용합니다. RC4 40비트 암호화를 사용할 경우, 이 옵션은 무시되며 Printing이 설정된 경우 고해상도 인쇄가 허용됩니다. |
| AllowAll | `FFFF` | PDF 문서에 대한 모든 작업을 허용합니다. |

### 또 보기

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


