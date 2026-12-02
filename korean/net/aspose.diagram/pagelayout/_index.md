---
title: "클래스 PageLayout"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.PageLayout 클래스. 페이지의 모든 도형 간 간격, 모든 커넥터 간 간격 및 페이지의 모든 커넥터에 대한 라우팅 스타일과 같은 도형 및 커넥터의 페이지 레이아웃 설정을 제어하는 셀을 포함합니다"
type: docs
url: /ko/net/aspose.diagram/pagelayout/
---
## PageLayout class

페이지의 모든 도형 간 간격, 모든 커넥터 간 간격, 페이지의 모든 커넥터에 대한 라우팅 스타일 등 도형 및 커넥터의 페이지 레이아웃 설정을 제어하는 셀을 포함합니다.

```csharp
public class PageLayout
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [AvenueSizeX](../../aspose.diagram/pagelayout/avenuesizex/) { get; } | Microsoft Visio를 사용하여 도면 페이지에 도형을 배치할 때 도형 간 수직 공간의 양을 결정합니다. |
| [AvenueSizeY](../../aspose.diagram/pagelayout/avenuesizey/) { get; } | Microsoft Visio를 사용하여 도면 페이지에 도형을 배치할 때 도형 간 수직 공간의 양을 결정합니다. |
| [AvoidPageBreaks](../../aspose.diagram/pagelayout/avoidpagebreaks/) { get; } | 사용자가 'Lay Out Shapes'(도형 메뉴)를 선택하여 도형을 배치할 때 도형이 페이지에 배치되는 방식을 지정합니다. |
| [BlockSizeX](../../aspose.diagram/pagelayout/blocksizex/) { get; } | Microsoft Visio를 사용하여 도면 페이지에 도형을 배치할 때 각 도형이 맞아야 하는 수직 블록 크기(영역)를 결정합니다. |
| [BlockSizeY](../../aspose.diagram/pagelayout/blocksizey/) { get; } | Microsoft Visio를 사용하여 도면 페이지에 도형을 배치할 때 도형 간 수평 공간의 양을 결정합니다. |
| [CtrlAsInput](../../aspose.diagram/pagelayout/ctrlasinput/) { get; } | 컨트롤 핸들을 사용하여 도형을 조작할 때 어떤 도형이 부모인지 결정합니다. 이 요소는 도면 페이지의 모든 도형에 대한 동작을 설정합니다. |
| [Del](../../aspose.diagram/pagelayout/del/) { get; set; } | 요소가 로컬에서 삭제되었는지 여부를 나타내는 플래그입니다. 값이 1이면 요소가 로컬에서 삭제된 것을 의미합니다. |
| [DynamicsOff](../../aspose.diagram/pagelayout/dynamicsoff/) { get; } | 배치 가능한 도형이 이동하고 커넥터가 도면 페이지의 다른 도형 및 커넥터 주위를 우회하도록 재배치되는지 여부를 지정합니다. |
| [EnableGrid](../../aspose.diagram/pagelayout/enablegrid/) { get; } | 사용자가 Lay Out Shapes(Shape 메뉴)를 선택할 때 Microsoft Visio가 내부 페이지 그리드를 기반으로 도형을 배치하는지 여부를 지정합니다. |
| [LineAdjustFrom](../../aspose.diagram/pagelayout/lineadjustfrom/) { get; } | 동적 커넥터가 서로 겹쳐 라우팅될 경우 어느 커넥터를 간격을 두고 배치할지 지정합니다. |
| [LineAdjustTo](../../aspose.diagram/pagelayout/lineadjustto/) { get; } | 동적 커넥터가 서로 겹쳐 라우팅될 경우 어느 커넥터를 서로 위에 정렬할지 지정합니다. |
| [LineJumpCode](../../aspose.diagram/pagelayout/linejumpcode/) { get; } | 로컬 라인 점프 스타일이 없는 그리기 페이지의 모든 커넥터에 대한 라인 점프 스타일을 지정합니다. |
| [LineJumpFactorX](../../aspose.diagram/pagelayout/linejumpfactorx/) { get; } | 페이지의 동적 커넥터 수평 구간에서 라인 점프 크기를 LineToLineX 요소 값(그 요소는 도면 페이지의 모든 커넥터 간 수평 간격을 지정함)의 백분율로 지정합니다. 이 요소의 값은 0에서 10 사이입니다. |
| [LineJumpFactorY](../../aspose.diagram/pagelayout/linejumpfactory/) { get; } | 페이지의 동적 커넥터 수직 구간에서 라인 점프 크기를 LineToLineY 요소 값(그 요소는 도면 페이지의 모든 커넥터 간 수직 간격을 지정함)의 백분율로 지정합니다. 이 요소는 0에서 10 사이의 값을 가질 수 있습니다. |
| [LineJumpStyle](../../aspose.diagram/pagelayout/linejumpstyle/) { get; } | 그림 페이지에서 로컬 점프 방향을 적용하지 않은 동적 커넥터의 수평 세그먼트에 대한 라인 점프 방향을 지정합니다. |
| [LineRouteExt](../../aspose.diagram/pagelayout/linerouteext/) { get; } | 페이지의 모든 커넥터에 대한 기본 외관을 지정합니다. |
| [LineToLineX](../../aspose.diagram/pagelayout/linetolinex/) { get; } | 그리기 페이지에서 동적 연결선 간의 최소 수평 간격을 지정합니다. |
| [LineToLineY](../../aspose.diagram/pagelayout/linetoliney/) { get; } | 그리기 페이지에서 동적 연결선 간의 최소 수직 간격을 지정합니다. |
| [LineToNodeX](../../aspose.diagram/pagelayout/linetonodex/) { get; } | 그리기 페이지에서 동적 연결선과 도형 간의 최소 수직 간격을 지정합니다. |
| [LineToNodeY](../../aspose.diagram/pagelayout/linetonodey/) { get; } | Microsoft Visio를 사용하여 그리기 페이지에 도형을 배치할 때 각 도형이 들어가야 하는 영역인 수평 블록 크기를 결정합니다. |
| [PageLineJumpDirX](../../aspose.diagram/pagelayout/pagelinejumpdirx/) { get; } | 그림 페이지에서 로컬 점프 방향을 적용하지 않은 수직 동적 커넥터의 라인 점프 방향을 지정합니다. |
| [PageLineJumpDirY](../../aspose.diagram/pagelayout/pagelinejumpdiry/) { get; } | 그리기 페이지에서 동적 연결선과 도형 간의 최소 수평 간격을 지정합니다. |
| [PageShapeSplit](../../aspose.diagram/pagelayout/pageshapesplit/) { get; } | 페이지의 도형을 자동으로 분할할 수 있는지 여부를 나타냅니다. |
| [PlaceDepth](../../aspose.diagram/pagelayout/placedepth/) { get; } | 사용자가 배치 가능한 도형을 다른 배치 가능한 도형 근처로 끌어올 때 배치 가능한 도형이 멀어지도록 할지 여부를 지정합니다. |
| [PlaceFlip](../../aspose.diagram/pagelayout/placeflip/) { get; } | Microsoft Visio에서 'Lay Out Shapes' 명령을 사용하여 도형을 배치할 때 배치 가능한 도형이 페이지에서 뒤집히거나 회전하는 방식을 지정합니다. 다음 16진수 값이 허용됩니다. |
| [PlaceStyle](../../aspose.diagram/pagelayout/placestyle/) { get; } | 로컬 라우팅 스타일이 없는 그리기 페이지의 모든 동적 커넥터에 대한 라우팅 스타일 및 방향을 지정합니다. |
| [PlowCode](../../aspose.diagram/pagelayout/plowcode/) { get; } | 점프를 추가하려는 동적 커넥터를 결정합니다. |
| [ResizePage](../../aspose.diagram/pagelayout/resizepage/) { get; } | 사용자가 Lay Out Shapes (Shapes 메뉴)를 선택한 후 그리기를 포함하도록 페이지를 확대할지 여부를 지정합니다. |
| [RouteStyle](../../aspose.diagram/pagelayout/routestyle/) { get; } | 자동으로 레이아웃되는 도면에 대해 레이아웃을 생성하기 전에 도면을 분석하는 방법을 지정하고 레이아웃 유형을 결정합니다. |

### 또 보기

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


