---
title: "클래스 SaveOptions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.SaveOptions 클래스. 이는 사용자가 특정 형식으로 다이어그램을 저장할 때 추가 옵션을 지정할 수 있도록 하는 클래스들의 추상 기본 클래스입니다."
type: docs
url: /ko/net/aspose.diagram.saving/saveoptions/
---
## SaveOptions class

특정 형식으로 다이어그램을 저장할 때 사용자가 추가 옵션을 지정할 수 있도록 하는 클래스들을 위한 추상 기본 클래스입니다.

```csharp
public abstract class SaveOptions
```

## 속성

| 이름 | 설명 |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 다이어그램의 문자가 유니코드이고 올바른 글꼴 값이 설정되지 않았거나 글꼴이 로컬에 설치되지 않은 경우, PDF, 이미지 또는 XPS에서 블록으로 표시될 수 있습니다. MingLiu 또는 MS Gothic과 같은 DefaultFont를 설정하여 이러한 문자를 표시하십시오. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | 이 저장 옵션 객체를 사용할 경우 문서가 저장될 형식을 지정합니다. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 경고 콜백을 가져오거나 설정합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [CreateSaveOptions](../../aspose.diagram.saving/saveoptions/createsaveoptions/)(SaveFileFormat) | 지정된 저장 형식에 적합한 클래스의 저장 옵션 객체를 생성합니다. |

## 비고

SaveOptions 클래스 또는 파생 클래스의 인스턴스가 스트림 Save 또는 문자열 Save 오버로드에 전달되어 사용자가 문서를 저장할 때 사용자 정의 옵션을 정의할 수 있습니다.

### 또 보기

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


