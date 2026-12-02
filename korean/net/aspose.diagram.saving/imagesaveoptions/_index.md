---
title: "클래스 ImageSaveOptions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.ImageSaveOptions 클래스. 다이어그램 페이지를 이미지로 렌더링할 때 추가 옵션을 지정할 수 있습니다."
type: docs
url: /ko/net/aspose.diagram.saving/imagesaveoptions/
---
## ImageSaveOptions class

다이어그램 페이지를 이미지로 렌더링할 때 추가 옵션을 지정할 수 있습니다.

```csharp
public class ImageSaveOptions : RenderingSaveOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/)(SaveFileFormat) | 이 클래스를 새 인스턴스로 초기화하여 렌더링된 이미지를 [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) 또는 [`Jpeg`](../../aspose.diagram/savefileformat/) 형식으로 저장할 수 있습니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Area](../../aspose.diagram.saving/renderingsaveoptions/area/) { get; set; } | 저장될 도형 영역을 가져오거나 설정합니다. |
| [Bookmark](../../aspose.diagram.saving/renderingsaveoptions/bookmark/) { get; set; } |  |
| [CompositingQuality](../../aspose.diagram.saving/imagesaveoptions/compositingquality/) { get; set; } | 합성 중에 사용할 품질 수준을 지정합니다. |
| [ContentZoom](../../aspose.diagram.saving/imagesaveoptions/contentzoom/) { get; set; } | 이 매개변수는 scale과 유사하지만 생성된 이미지 크기에 영향을 주지는 않습니다. |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 다이어그램의 문자가 유니코드이고 올바른 글꼴 값이 설정되지 않았거나 글꼴이 로컬에 설치되지 않은 경우, PDF, 이미지 또는 XPS에서 블록으로 표시될 수 있습니다. MingLiu 또는 MS Gothic과 같은 DefaultFont를 설정하여 이러한 문자를 표시하십시오. |
| [EmfRenderSetting](../../aspose.diagram.saving/renderingsaveoptions/emfrendersetting/) { get; set; } | Emf 메타파일 렌더링 설정. |
| [EnlargePage](../../aspose.diagram.saving/renderingsaveoptions/enlargepage/) { get; set; } | 페이지를 확대할지 여부를 지정합니다. |
| [ExportGuideShapes](../../aspose.diagram.saving/renderingsaveoptions/exportguideshapes/) { get; set; } | 가이드 도형을 내보낼지 여부를 정의합니다. |
| [ExportHiddenPage](../../aspose.diagram.saving/imagesaveoptions/exporthiddenpage/) { get; set; } | 숨겨진 페이지를 내보낼지 여부를 정의합니다. |
| [ImageBrightness](../../aspose.diagram.saving/imagesaveoptions/imagebrightness/) { get; set; } | 생성된 이미지의 밝기를 가져오거나 설정합니다. |
| [ImageColorMode](../../aspose.diagram.saving/imagesaveoptions/imagecolormode/) { get; set; } | 생성된 이미지의 색상 모드를 가져오거나 설정합니다. |
| [ImageContrast](../../aspose.diagram.saving/imagesaveoptions/imagecontrast/) { get; set; } | 생성된 이미지의 대비를 가져오거나 설정합니다. |
| [InterpolationMode](../../aspose.diagram.saving/imagesaveoptions/interpolationmode/) { get; set; } | 이미지를 확대/축소하거나 회전할 때 사용되는 알고리즘을 지정합니다. |
| [IsExportComments](../../aspose.diagram.saving/renderingsaveoptions/isexportcomments/) { get; set; } | 주석을 내보낼지 여부를 정의합니다. |
| [JpegQuality](../../aspose.diagram.saving/imagesaveoptions/jpegquality/) { get; set; } | 생성된 JPEG 이미지의 품질을 결정하는 값을 가져오거나 설정합니다. |
| [PageCount](../../aspose.diagram.saving/imagesaveoptions/pagecount/) { get; set; } | 다중 페이지 TIFF 파일로 저장할 때 렌더링할 페이지 수를 가져오거나 설정합니다. 기본값은 MaxValue이며, 이는 다이어그램의 모든 페이지가 렌더링됨을 의미합니다. |
| [PageIndex](../../aspose.diagram.saving/imagesaveoptions/pageindex/) { get; set; } | 렌더링할 첫 번째 페이지의 0 기반 인덱스를 가져오거나 설정합니다. 기본값은 0입니다. |
| [PageSize](../../aspose.diagram.saving/renderingsaveoptions/pagesize/) { get; set; } | 생성된 이미지의 페이지 크기를 가져오거나 설정합니다. [`PageSize`](../pagesize/)이거나 null일 수 있습니다. |
| [PixelOffsetMode](../../aspose.diagram.saving/imagesaveoptions/pixeloffsetmode/) { get; set; } | 렌더링 중 픽셀 오프셋 방식을 지정하는 값을 가져오거나 설정합니다. |
| [Resolution](../../aspose.diagram.saving/imagesaveoptions/resolution/) { get; set; } | 생성된 이미지의 해상도를 인치당 도트(dpi) 단위로 가져오거나 설정합니다. |
| [SameAsPdfConversionArea](../../aspose.diagram.saving/imagesaveoptions/sameaspdfconversionarea/) { get; set; } | 저장 영역을 PDF와 동일하게 할지 여부를 지정합니다. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/imagesaveoptions/saveforegroundpagesonly/) { get; set; } | 모든 페이지를 이미지로 저장할지 아니면 전경만 저장할지를 지정합니다. |
| override [SaveFormat](../../aspose.diagram.saving/imagesaveoptions/saveformat/) { get; set; } | 이 저장 옵션 개체가 사용될 경우 렌더링된 다이어그램 페이지가 저장되는 형식을 지정합니다. [`Tiff`](../../aspose.diagram/savefileformat/), [`Png`](../../aspose.diagram/savefileformat/), [`Bmp`](../../aspose.diagram/savefileformat/), [`Emf`](../../aspose.diagram/savefileformat/) 또는 [`Jpeg`](../../aspose.diagram/savefileformat/)을 사용할 수 있습니다. |
| [Scale](../../aspose.diagram.saving/imagesaveoptions/scale/) { get; set; } | 생성된 이미지의 확대/축소 비율을 가져오거나 설정합니다. |
| [Shapes](../../aspose.diagram.saving/renderingsaveoptions/shapes/) { get; set; } | 렌더링할 도형을 가져오거나 설정합니다. 기본 개수는 0입니다. |
| [SmoothingMode](../../aspose.diagram.saving/imagesaveoptions/smoothingmode/) { get; set; } | 선과 곡선 및 채워진 영역의 가장자리에 평활화(안티앨리어싱)가 적용되는지 여부를 지정합니다. |
| [TiffCompression](../../aspose.diagram.saving/imagesaveoptions/tiffcompression/) { get; set; } | 생성된 이미지를 TIFF 형식으로 저장할 때 적용할 압축 유형을 가져오거나 설정합니다. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 경고 콜백을 가져오거나 설정합니다. |

### 또 보기

* class [RenderingSaveOptions](../renderingsaveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


