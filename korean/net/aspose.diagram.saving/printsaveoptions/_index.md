---
title: "Class PrintSaveOptions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.PrintSaveOptions 클래스. 다이어그램을 인쇄할 때 추가 옵션을 지정할 수 있습니다."
type: docs
url: /ko/net/aspose.diagram.saving/printsaveoptions/
---
## PrintSaveOptions class

다이어그램을 인쇄할 때 추가 옵션을 지정할 수 있습니다.

```csharp
public class PrintSaveOptions : RenderingSaveOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [PrintSaveOptions](printsaveoptions/)() | 이 클래스의 새 인스턴스를 초기화합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 저장될 도형 영역을 가져오거나 설정합니다. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 다이어그램의 문자가 유니코드이고 올바른 글꼴 값이 설정되지 않았거나 글꼴이 로컬에 설치되지 않은 경우, PDF, 이미지 또는 XPS에서 블록으로 표시될 수 있습니다. MingLiu 또는 MS Gothic과 같은 DefaultFont를 설정하여 이러한 문자를 표시하십시오. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf 메타파일 렌더링 설정. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | 페이지를 확대할지 여부를 지정합니다. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | 가이드 도형을 내보낼지 여부를 정의합니다. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | 주석을 내보낼지 여부를 정의합니다. |
| [PageCount](../../aspose.diagram.saving/printsaveoptions/pagecount/) { get; set; } | 다중 페이지 파일로 저장할 때 렌더링할 페이지 수를 가져오거나 설정합니다. 기본값은 MaxValue이며, 이는 다이어그램의 모든 페이지가 인쇄됨을 의미합니다. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 생성된 이미지의 페이지 크기를 가져오거나 설정합니다. [`PageSize`](../pagesize/)이거나 null일 수 있습니다. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/printsaveoptions/saveforegroundpagesonly/) { get; set; } | 모든 페이지를 인쇄할지 아니면 전경만 인쇄할지 여부를 지정합니다. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | 이 저장 옵션 객체를 사용할 경우 문서가 저장될 형식을 지정합니다. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | 렌더링할 도형을 가져오거나 설정합니다. 기본 개수는 0입니다. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 경고 콜백을 가져오거나 설정합니다. |

### 또 보기

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


