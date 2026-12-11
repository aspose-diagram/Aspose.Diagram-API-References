---
title: "Class Window"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Window class. Microsoft Visio 인스턴스에서 열린 창을 나타냅니다. 이 요소는 DatadiagramML 파일이 Visio에서 처음 열릴 때 애플리케이션 작업 영역에 사용자 인터페이스 창을 정확히 재생성하는 데 필요한 정보를 포함합니다."
type: docs
url: /ko/net/aspose.diagram/window/
---
## Window class

Microsoft Visio 인스턴스에서 열린 창을 나타냅니다. 이 요소는 DatadiagramML 파일이 Visio에서 처음 열릴 때 애플리케이션 작업 영역에 사용자 인터페이스 창을 정확히 재생성하는 데 필요한 정보를 포함합니다.

```csharp
public class Window
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Window](window/)() | 생성자. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | 컨테이너 ID: Page, Sheet 또는 Master. ContainerType이 지정된 경우에만 관련 있고 필요합니다. |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | 다음 값 중 하나일 수 있습니다: Document, Page, 또는 Master. WindowType이 Drawing 또는 Sheet로 지정된 경우에만 관련됩니다. |
| [Document](../../aspose.diagram/window/document/) { get; set; } | 이 창에 표시되는 문서의 파일 경로입니다. WindowType이 Stencil으로 지정된 창에 해당하는 속성입니다. |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | 문서 또는 창에 대해 동적 그리드 기능이 활성화되어 있는지 여부를 지정합니다. |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | 문서에서 접착이 활성화된 경우 도형이 접착되는 객체를 지정합니다. |
| [ID](../../aspose.diagram/window/id/) { get; set; } | 부모 요소 내에서 요소의 고유 ID입니다. |
| [Master](../../aspose.diagram/window/master/) { get; set; } | 이 창이 마스터를 표시하는 경우 마스터 ID. |
| [Page](../../aspose.diagram/window/page/) { get; set; } | 이 창이 페이지를 표시하는 경우 페이지 ID. WindowType이 Drawing으로, ContainerType이 Page로 지정된 경우에만 관련됩니다. |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | 이 스텐실 창이 포함된 창의 ID. WindowType이 Stencil으로 지정된 경우에만 관련됩니다. |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | 이 스텐실이 문서 스텐실이 아닌 경우 읽기 전용 플래그입니다. |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | 컨테이너 내 시트의 ID입니다. 컨테이너가 Sheet로 지정된 경우에만 관련됩니다. |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | 창에 연결 지점이 표시되는지 여부를 지정합니다. |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | 그리기 창에 격자가 표시되는지 여부를 지정합니다. |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | 그리기 창에 가이드가 표시되는지 여부를 지정합니다. |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | 창에 페이지 구분이 표시되는지 여부를 지정합니다. |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | 그리기 창에 눈금자가 표시되는지 여부를 지정합니다. |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | SnapAngle 요소의 컬렉션을 포함합니다. |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | 활성 창에 대해 특정 스냅 확장 설정이 활성화되었는지 비활성화되었는지 지정합니다. 값은 다음 표에 있는 값들의 합일 수 있습니다. |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | 창에서 스냅이 활성화될 때 도형이 맞춰지는 객체를 지정합니다. 값은 다음 표의 값들을 합산한 것이 될 수 있습니다. |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | 창이 속한 병합된 스텐실 창 그룹을 지정합니다. 이 속성은 WindowType 속성이 Stencil인 Window 요소에만 해당되며, 스텐실 창이 병합된 스텐실 창 그룹의 일부인 경우에만 적용됩니다. 동일한 병합 그룹에 속한 모든 스텐실 창은 동일한 StencilGroup 요소 값을 가집니다. |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | 창 내 그룹에서 스텐실의 상대 위치를 지정하는 정수를 포함합니다. |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | 그리기 창의 페이지 탭 컨트롤 너비를 지정합니다(그리기 창 전체 너비에 대한 비율로). |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | 선택적 double. |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | 선택적 double. |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | 선택적 double. |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | 창 사각형의 높이. |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | 창 사각형의 왼쪽 좌표. |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | 이 속성은 다음 값들의 합이 될 수 있습니다. |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | 창 사각형의 상단 좌표. |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | 다음 중 하나일 수 있는 열거값: Drawing, Sheet, Stencil 또는 Icon. WindowType='Stencil'인 Window 요소는 부모 그리기 창(WindowType='Drawing') 뒤에, 다른 그리기 창 요소들 앞에 나타나야 합니다. |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | 창 사각형의 너비. |

### 또 보기

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


