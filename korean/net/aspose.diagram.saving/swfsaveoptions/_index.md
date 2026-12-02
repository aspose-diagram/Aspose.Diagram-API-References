---
title: "클래스 SWFSaveOptions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.SWFSaveOptions 클래스. 다이어그램 페이지를 SWF로 렌더링할 때 추가 옵션을 지정할 수 있습니다."
type: docs
url: /ko/net/aspose.diagram.saving/swfsaveoptions/
---
## SWFSaveOptions class

다이어그램 페이지를 SWF로 렌더링할 때 추가 옵션을 지정할 수 있습니다.

```csharp
public class SWFSaveOptions : SaveOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [SWFSaveOptions](swfsaveoptions/)() | 이 클래스의 새 인스턴스를 초기화합니다. 이 인스턴스는 [`XPS`](../../aspose.diagram/savefileformat/) 형식으로 문서를 저장하는 데 사용할 수 있습니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 다이어그램의 문자가 유니코드이고 올바른 글꼴 값이 설정되지 않았거나 글꼴이 로컬에 설치되지 않은 경우, PDF, 이미지 또는 XPS에서 블록으로 표시될 수 있습니다. MingLiu 또는 MS Gothic과 같은 DefaultFont를 설정하여 이러한 문자를 표시하십시오. |
| [PageCount](../../aspose.diagram.saving/swfsaveoptions/pagecount/) { get; set; } | XPS에서 렌더링할 페이지 수를 가져오거나 설정합니다. 기본값은 MaxValue이며, 이는 다이어그램의 모든 페이지가 렌더링됨을 의미합니다. |
| [PageIndex](../../aspose.diagram.saving/swfsaveoptions/pageindex/) { get; set; } | 렌더링할 첫 번째 페이지의 0 기반 인덱스를 가져오거나 설정합니다. 기본값은 0입니다. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/swfsaveoptions/saveforegroundpagesonly/) { get; set; } | 모든 페이지를 이미지로 저장할지 아니면 전경만 저장할지를 지정합니다. |
| override [SaveFormat](../../aspose.diagram.saving/swfsaveoptions/saveformat/) { get; set; } | 이 저장 옵션 객체를 사용할 경우 렌더링된 다이어그램 페이지가 저장될 형식을 지정합니다. [`XPS`](../../aspose.diagram/savefileformat/)만 사용할 수 있습니다. |
| [ViewerIncluded](../../aspose.diagram.saving/swfsaveoptions/viewerincluded/) { get; set; } | 생성된 SWF 문서에 통합 문서 뷰어를 포함할지 여부를 지정합니다. 기본값은 `true`입니다. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 경고 콜백을 가져오거나 설정합니다. |

### 또 보기

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


