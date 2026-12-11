---
title: "클래스 PdfSaveOptions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.PdfSaveOptions 클래스. 다이어그램 페이지를 PDF로 렌더링할 때 추가 옵션을 지정할 수 있습니다."
type: docs
url: /ko/net/aspose.diagram.saving/pdfsaveoptions/
---
## PdfSaveOptions class

다이어그램 페이지를 PDF로 렌더링할 때 추가 옵션을 지정할 수 있습니다.

```csharp
public class PdfSaveOptions : RenderingSaveOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/)() | 이 클래스를 새 인스턴스로 초기화하여 [`Pdf`](../../aspose.diagram/savefileformat/) 형식으로 문서를 저장할 수 있습니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 저장될 도형 영역을 가져오거나 설정합니다. |
| [Bookmark](../../aspose.diagram.saving/pdfsaveoptions/bookmark/) { get; set; } | [`PdfBookmarkEntry`](../pdfbookmarkentry/) 객체를 가져오고 설정합니다. |
| [Compliance](../../aspose.diagram.saving/pdfsaveoptions/compliance/) { get; set; } | 생성된 PDF 문서에 대한 원하는 호환성 수준입니다. 기본값은 Pdf15입니다. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 다이어그램의 문자가 유니코드이고 올바른 글꼴 값이 설정되지 않았거나 글꼴이 로컬에 설치되지 않은 경우, PDF, 이미지 또는 XPS에서 블록으로 표시될 수 있습니다. MingLiu 또는 MS Gothic과 같은 DefaultFont를 설정하여 이러한 문자를 표시하십시오. |
| [DigitalSignatureDetails](../../aspose.diagram.saving/pdfsaveoptions/digitalsignaturedetails/) { get; set; } | 디지털 서명 세부 정보를 가져오거나 설정합니다. 설정되지 않은 경우 서명이 수행되지 않습니다. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf 메타파일 렌더링 설정. |
| [EncryptionDetails](../../aspose.diagram.saving/pdfsaveoptions/encryptiondetails/) { get; set; } | 암호화 세부 정보를 가져오거나 설정합니다. 설정되지 않은 경우 암호화가 수행되지 않습니다. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | 페이지를 확대할지 여부를 지정합니다. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | 가이드 도형을 내보낼지 여부를 정의합니다. |
| [ExportHiddenPage](../../aspose.diagram.saving/pdfsaveoptions/exporthiddenpage/) { get; set; } | 숨겨진 페이지를 내보낼지 여부를 정의합니다. |
| [HorizontalResolution](../../aspose.diagram.saving/pdfsaveoptions/horizontalresolution/) { get; set; } | 생성된 이미지의 수평 해상도를 DPI(인치당 점) 단위로 가져오거나 설정합니다. EMF 형식 이미지를 제외한 이미지 생성 방법에 적용됩니다. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | 주석을 내보낼지 여부를 정의합니다. |
| [JpegQuality](../../aspose.diagram.saving/pdfsaveoptions/jpegquality/) { get; set; } | 이미지에 대한 JPEG 압축 품질을 지정합니다( JPEG 압축을 사용하는 경우). 기본값은 95입니다. |
| [PageCount](../../aspose.diagram.saving/pdfsaveoptions/pagecount/) { get; set; } | PDF에 렌더링할 페이지 수를 가져오거나 설정합니다. 기본값은 MaxValue이며, 이는 다이어그램의 모든 페이지가 렌더링됨을 의미합니다. |
| [PageIndex](../../aspose.diagram.saving/pdfsaveoptions/pageindex/) { get; set; } | 렌더링할 첫 번째 페이지의 0 기반 인덱스를 가져오거나 설정합니다. 기본값은 0입니다. |
| [PageSavingCallback](../../aspose.diagram.saving/pdfsaveoptions/pagesavingcallback/) { get; set; } | 페이지 저장 프로세스의 진행을 제어/표시합니다. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 생성된 이미지의 페이지 크기를 가져오거나 설정합니다. [`PageSize`](../pagesize/)이거나 null일 수 있습니다. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/pdfsaveoptions/saveforegroundpagesonly/) { get; set; } | 모든 페이지를 이미지로 저장할지 아니면 전경만 저장할지를 지정합니다. |
| override [SaveFormat](../../aspose.diagram.saving/pdfsaveoptions/saveformat/) { get; set; } | 이 저장 옵션 개체가 사용될 경우 렌더링된 다이어그램 페이지가 저장되는 형식을 지정합니다. [`PDF`](../../aspose.diagram/savefileformat/)만 사용할 수 있습니다. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | 렌더링할 도형을 가져오거나 설정합니다. 기본 개수는 0입니다. |
| [SplitMultiPages](../../aspose.diagram.saving/pdfsaveoptions/splitmultipages/) { get; set; } | 페이지 설정에 따라 다이어그램을 여러 페이지로 분할할지 여부를 정의합니다. |
| [TextCompression](../../aspose.diagram.saving/pdfsaveoptions/textcompression/) { get; set; } | 이미지를 제외한 모든 콘텐츠 스트림에 사용할 압축 유형을 지정합니다. 기본값은 Flate입니다. |
| [VerticalResolution](../../aspose.diagram.saving/pdfsaveoptions/verticalresolution/) { get; set; } | 생성된 이미지의 수직 해상도를 인치당 도트(dpi) 단위로 가져오거나 설정합니다. Emf 형식 이미지를 제외한 이미지 생성 방법에 적용됩니다. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 경고 콜백을 가져오거나 설정합니다. |

### 또 보기

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


