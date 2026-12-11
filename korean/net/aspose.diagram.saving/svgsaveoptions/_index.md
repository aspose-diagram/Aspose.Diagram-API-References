---
title: "Class SVGSaveOptions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.SVGSaveOptions 클래스. 다이어그램 페이지를 SVG로 렌더링할 때 추가 옵션을 지정할 수 있습니다."
type: docs
url: /ko/net/aspose.diagram.saving/svgsaveoptions/
---
## SVGSaveOptions class

다이어그램 페이지를 SVG로 렌더링할 때 추가 옵션을 지정할 수 있습니다.

```csharp
public class SVGSaveOptions : RenderingSaveOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [SVGSaveOptions](svgsaveoptions/)() | 이 클래스의 새 인스턴스를 초기화합니다. 이 인스턴스는 [`XPS`](../../aspose.diagram/savefileformat/) 형식으로 문서를 저장하는 데 사용할 수 있습니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 저장될 도형 영역을 가져오거나 설정합니다. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CustomImagePath](../../aspose.diagram.saving/svgsaveoptions/customimagepath/) { get; set; } | 사용자가 정의한 경로(URL)가 이미지에 대한 생성된 svg 파일에 저장됩니다. 사용자가 정의하지 않으면 현재 디렉터리가 사용됩니다. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 다이어그램의 문자가 유니코드이고 올바른 글꼴 값이 설정되지 않았거나 글꼴이 로컬에 설치되지 않은 경우, PDF, 이미지 또는 XPS에서 블록으로 표시될 수 있습니다. MingLiu 또는 MS Gothic과 같은 DefaultFont를 설정하여 이러한 문자를 표시하십시오. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf 메타파일 렌더링 설정. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | 페이지를 확대할지 여부를 지정합니다. |
| [ExportElementAsRectTag](../../aspose.diagram.saving/svgsaveoptions/exportelementasrecttag/) { get; set; } | 사각형 요소를 rect 태그로 내보낼지 여부를 정의합니다. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | 가이드 도형을 내보낼지 여부를 정의합니다. |
| [ExportHiddenPage](../../aspose.diagram.saving/svgsaveoptions/exporthiddenpage/) { get; set; } | 숨겨진 페이지를 내보낼지 여부를 정의합니다. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | 주석을 내보낼지 여부를 정의합니다. |
| [IsExportScaleInMatrix](../../aspose.diagram.saving/svgsaveoptions/isexportscaleinmatrix/) { get; set; } | 매트릭스에 스케일을 내보낼지 여부를 정의합니다. |
| [IsSavingCustomLinePattern](../../aspose.diagram.saving/svgsaveoptions/issavingcustomlinepattern/) { get; set; } | 사용자 정의 선 패턴을 저장할지 여부를 정의합니다. |
| [IsSavingImageSeparately](../../aspose.diagram.saving/svgsaveoptions/issavingimageseparately/) { get; set; } | 이미지를 별도로 저장할지 여부를 정의합니다. |
| [PageIndex](../../aspose.diagram.saving/svgsaveoptions/pageindex/) { get; set; } | 렌더링할 페이지의 0부터 시작하는 인덱스를 가져오거나 설정합니다. 기본값은 0입니다. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 생성된 이미지의 페이지 크기를 가져오거나 설정합니다. [`PageSize`](../pagesize/)이거나 null일 수 있습니다. |
| [Quality](../../aspose.diagram.saving/svgsaveoptions/quality/) { get; set; } | 페이지를 `Jpeg` 형식으로 저장할 때만 적용되는 생성된 이미지의 품질을 결정하는 값을 가져오거나 설정합니다. 기본값은 100입니다. |
| virtual [SaveFormat](../../aspose.diagram.saving/saveoptions/saveformat/) { get; set; } | 이 저장 옵션 객체를 사용할 경우 문서가 저장될 형식을 지정합니다. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | 렌더링할 도형을 가져오거나 설정합니다. 기본 개수는 0입니다. |
| [SVGFitToViewPort](../../aspose.diagram.saving/svgsaveoptions/svgfittoviewport/) { get; set; } | 이 속성이 true이면 생성된 svg가 뷰포트에 맞게 조정됩니다. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 경고 콜백을 가져오거나 설정합니다. |

### 또 보기

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


