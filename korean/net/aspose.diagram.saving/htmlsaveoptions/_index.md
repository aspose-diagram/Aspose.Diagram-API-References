---
title: "클래스 HTMLSaveOptions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.HTMLSaveOptions 클래스. 다이어그램 페이지를 HTML로 렌더링할 때 추가 옵션을 지정할 수 있습니다"
type: docs
url: /ko/net/aspose.diagram.saving/htmlsaveoptions/
---
## HTMLSaveOptions class

다이어그램 페이지를 HTML로 렌더링할 때 추가 옵션을 지정할 수 있습니다.

```csharp
public class HTMLSaveOptions : RenderingSaveOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [HTMLSaveOptions](htmlsaveoptions/)() | 이 클래스를 새 인스턴스로 초기화하며, 이를 사용하여 문서를 [`HTML`](../../aspose.diagram/savefileformat/) 형식으로 저장할 수 있습니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 저장될 도형 영역을 가져오거나 설정합니다. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 다이어그램의 문자가 유니코드이고 올바른 글꼴 값이 설정되지 않았거나 글꼴이 로컬에 설치되지 않은 경우, PDF, 이미지 또는 XPS에서 블록으로 표시될 수 있습니다. MingLiu 또는 MS Gothic과 같은 DefaultFont를 설정하여 이러한 문자를 표시하십시오. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf 메타파일 렌더링 설정. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | 페이지를 확대할지 여부를 지정합니다. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | 가이드 도형을 내보낼지 여부를 정의합니다. |
| [ExportHiddenPage](../../aspose.diagram.saving/htmlsaveoptions/exporthiddenpage/) { get; set; } | 숨겨진 페이지를 내보낼지 여부를 정의합니다. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | 주석을 내보낼지 여부를 정의합니다. |
| [PageCount](../../aspose.diagram.saving/htmlsaveoptions/pagecount/) { get; set; } | HTML에서 렌더링할 페이지 수를 가져오거나 설정합니다. 기본값은 MaxValue이며, 이는 다이어그램의 모든 페이지가 렌더링됨을 의미합니다. |
| [PageIndex](../../aspose.diagram.saving/htmlsaveoptions/pageindex/) { get; set; } | 렌더링할 첫 번째 페이지의 0 기반 인덱스를 가져오거나 설정합니다. 기본값은 0입니다. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 생성된 이미지의 페이지 크기를 가져오거나 설정합니다. [`PageSize`](../pagesize/)이거나 null일 수 있습니다. |
| [Resolution](../../aspose.diagram.saving/htmlsaveoptions/resolution/) { get; set; } | 생성된 HTML의 해상도를 DPI(인치당 점) 단위로 가져오거나 설정합니다. |
| [SaveAsSingleFile](../../aspose.diagram.saving/htmlsaveoptions/saveassinglefile/) { get; set; } | HTML을 단일 파일로 저장할지 여부를 나타냅니다. 기본값은 false입니다. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/htmlsaveoptions/saveforegroundpagesonly/) { get; set; } | 모든 페이지를 이미지로 저장할지 아니면 전경만 저장할지를 지정합니다. |
| override [SaveFormat](../../aspose.diagram.saving/htmlsaveoptions/saveformat/) { get; set; } | 이 저장 옵션 개체를 사용할 경우 렌더링된 다이어그램 페이지가 저장될 형식을 지정합니다. [`HTML`](../../aspose.diagram/savefileformat/)만 사용할 수 있습니다. |
| [SaveTitle](../../aspose.diagram.saving/htmlsaveoptions/savetitle/) { get; set; } | 제목을 내보낼지 여부를 정의합니다. |
| [SaveToolBar](../../aspose.diagram.saving/htmlsaveoptions/savetoolbar/) { get; set; } | 툴바 저장 여부를 지정합니다. 기본값은 true입니다. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | 렌더링할 도형을 가져오거나 설정합니다. 기본 개수는 0입니다. |
| [StreamProvider](../../aspose.diagram.saving/htmlsaveoptions/streamprovider/) { get; set; } | 객체 내보내기를 위한 IStreamProvider를 가져오거나 설정합니다. |
| [Title](../../aspose.diagram.saving/htmlsaveoptions/title/) { get; set; } | HTML로 렌더링할 다이어그램의 제목을 가져오거나 설정합니다. Title이 null인 경우 Diagram.DocumentProperties.Title [`DocumentProperties`](../../aspose.diagram/documentproperties/)가 제목으로 사용됩니다. Diagram.DocumentProperties.Title이 null이거나 비어 있으면 다이어그램 파일 이름이 제목으로 사용됩니다. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 경고 콜백을 가져오거나 설정합니다. |

### 또 보기

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


