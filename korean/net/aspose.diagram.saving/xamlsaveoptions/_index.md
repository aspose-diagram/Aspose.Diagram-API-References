---
title: "클래스 XAMLSaveOptions"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Saving.XAMLSaveOptions 클래스. 다이어그램 페이지를 XAML로 렌더링할 때 추가 옵션을 지정할 수 있습니다"
type: docs
url: /ko/net/aspose.diagram.saving/xamlsaveoptions/
---
## XAMLSaveOptions class

다이어그램 페이지를 XAML로 렌더링할 때 추가 옵션을 지정할 수 있습니다.

```csharp
public class XAMLSaveOptions : SaveOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [XAMLSaveOptions](xamlsaveoptions/)() | 이 클래스를 새 인스턴스로 초기화하여 [`XAML`](../../aspose.diagram/savefileformat/) 형식으로 문서를 저장할 수 있습니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| virtual [DefaultFont](../../aspose.diagram.saving/saveoptions/defaultfont/) { get; set; } | 다이어그램의 문자가 유니코드이고 올바른 글꼴 값이 설정되지 않았거나 글꼴이 로컬에 설치되지 않은 경우, PDF, 이미지 또는 XPS에서 블록으로 표시될 수 있습니다. MingLiu 또는 MS Gothic과 같은 DefaultFont를 설정하여 이러한 문자를 표시하십시오. |
| [PageCount](../../aspose.diagram.saving/xamlsaveoptions/pagecount/) { get; set; } | XAML로 렌더링할 페이지 수를 가져오거나 설정합니다. 기본값은 MaxValue이며, 이는 다이어그램의 모든 페이지가 렌더링됨을 의미합니다. |
| [PageIndex](../../aspose.diagram.saving/xamlsaveoptions/pageindex/) { get; set; } | 렌더링할 첫 번째 페이지의 0 기반 인덱스를 가져오거나 설정합니다. 기본값은 0입니다. |
| [SaveForegroundPagesOnly](../../aspose.diagram.saving/xamlsaveoptions/saveforegroundpagesonly/) { get; set; } | 모든 페이지를 이미지로 저장할지 아니면 전경만 저장할지를 지정합니다. |
| override [SaveFormat](../../aspose.diagram.saving/xamlsaveoptions/saveformat/) { get; set; } | 이 저장 옵션 객체를 사용할 경우 렌더링된 다이어그램 페이지가 저장될 형식을 지정합니다. [`XAML`](../../aspose.diagram/savefileformat/)만 사용할 수 있습니다. |
| [StreamProvider](../../aspose.diagram.saving/xamlsaveoptions/streamprovider/) { get; set; } | 객체 내보내기를 위한 IStreamProvider를 가져오거나 설정합니다. |
| [WarningCallback](../../aspose.diagram.saving/saveoptions/warningcallback/) { get; set; } | 경고 콜백을 가져오거나 설정합니다. |

### 또 보기

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


