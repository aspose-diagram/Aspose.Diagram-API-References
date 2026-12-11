---
title: "클래스 DiagramSaveOptions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.DiagramSaveOptions 클래스. 다이어그램을 Visio VDX/VSX 형식으로 저장할 때 추가 옵션을 지정하는 데 사용할 수 있습니다."
type: docs
url: /ko/net/aspose.diagram.saving/diagramsaveoptions/
---
## DiagramSaveOptions class

다이어그램을 Visio (VDX\VSX) 형식으로 저장할 때 추가 옵션을 지정하는 데 사용할 수 있습니다.

```csharp
public class DiagramSaveOptions : SaveOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [DiagramSaveOptions](diagramsaveoptions/#constructor)() | VDX 형식으로 다이어그램을 저장하는 데 사용할 수 있는 이 클래스의 새 인스턴스를 초기화합니다. |
| [DiagramSaveOptions](diagramsaveoptions/#constructor_1)(SaveFileFormat) | VDX 또는 VSX 형식으로 다이어그램을 저장하는 데 사용할 수 있는 이 클래스의 새 인스턴스를 초기화합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| virtual [AutoFitPageToDrawingContent](../../aspose.diagram.saving/diagramsaveoptions/autofitpagetodrawingcontent/) { get; set; } | 그리기 내용을 맞추기 위해 페이지를 확대해야 하는지 여부를 정의합니다. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 다이어그램의 문자가 유니코드이고 올바른 글꼴 값이 설정되지 않았거나 글꼴이 로컬에 설치되지 않은 경우, PDF, 이미지 또는 XPS에서 블록으로 표시될 수 있습니다. MingLiu 또는 MS Gothic과 같은 DefaultFont를 설정하여 이러한 문자를 표시하십시오. |
| override [SaveFormat](../../aspose.diagram.saving/diagramsaveoptions/saveformat/) { get; set; } | 이 저장 옵션 개체를 사용할 경우 렌더링된 다이어그램이 저장될 형식을 지정합니다. [`VDX`](../../aspose.diagram/savefileformat/) 또는 [`VSX`](../../aspose.diagram/savefileformat/) 일 수 있습니다. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 경고 콜백을 가져오거나 설정합니다. |

## 비고

현재는 SaveFormat 속성만 제공하지만, 향후 다른 옵션이 추가될 예정입니다.

### 또 보기

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


