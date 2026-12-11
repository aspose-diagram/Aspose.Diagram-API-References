---
title: "클래스 Page"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.Page 클래스. 문서에서 페이지를 정의하는 요소를 포함합니다"
type: docs
url: /ko/net/aspose.diagram/page/
---
## Page class

문서에서 페이지를 정의하는 요소를 포함합니다.

```csharp
public class Page : IDisposable
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Page](page/#constructor)() | 생성자. |
| [Page](page/#constructor_1)(int) | 생성자. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | 그림 검토자가 별도의 마크업 오버레이에 표시한 원본 도면 페이지의 ID. |
| [Background](../../aspose.diagram/page/background/) { get; set; } | 페이지가 배경 페이지인지 여부를 나타내는 플래그. |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | 페이지의 배경 페이지. |
| [Connects](../../aspose.diagram/page/connects/) { get; } | 그림에서 두 도형 사이의 각 연결에 대한 Connect 요소를 포함합니다. |
| [ID](../../aspose.diagram/page/id/) { get; set; } | 부모 요소 내에서 요소의 고유 ID입니다. |
| [Name](../../aspose.diagram/page/name/) { get; set; } | 요소의 이름입니다. |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | 요소의 보편적인 이름입니다. |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Page 컬렉션. |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | Page 또는 Master 요소에 대한 페이지 시트를 정의하는 요소를 포함합니다. |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | 이 페이지에 사전 설정 테마를 적용합니다 |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | 이 페이지에 사전 설정 테마 변형 퀵스타일을 적용합니다 |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | 이 페이지에 사전 설정된 테마 변형을 적용합니다 |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | 마크업 오버레이와 연결된 검토자의 ID입니다. |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | 도형 컬렉션. |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX와 ViewCenterY는 새 뷰(창)가 처음 열릴 때 페이지에서 가정하는 중심점을 지정합니다. |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX와 ViewCenterY는 새 뷰(창)가 처음 열릴 때 페이지에서 가정하는 중심점을 지정합니다. |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | 페이지의 새 뷰(창)가 열릴 때 사용할 기본 확대 비율입니다. 예를 들어, 1 = 100%; 1.5 = 150% 등입니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | Activex 컨트롤을 생성합니다. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | 도형의 ID를 사용하여 도형에 주석을 추가합니다. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | 도형에 주석을 추가합니다. |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | 정의된 PinX 및 PinY와 함께 주석을 추가합니다. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | 마스터에 의해 생성된 도형을 특정 페이지에 추가합니다. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | 정의된 PinX 및 PinY를 사용하여 페이지에 마스터가 만든 도형을 추가합니다. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | 정의된 PinX 및 PinY를 사용하여 페이지에 마스터가 만든 도형을 추가합니다. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | 정의된 PinX, PinY, Width 및 Height를 사용하여 페이지에 마스터가 만든 도형을 추가합니다. |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | 정의된 PinX 및 PinY를 사용하여 페이지에 마스터가 만든 도형을 추가합니다. |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | 정의된 PinX 및 PinY와 함께 텍스트를 추가합니다. |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | 정의된 PinX 및 PinY와 함께 텍스트를 추가합니다. |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | 전체 페이지에 스타일을 적용합니다. |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | 도형 자동 간격 |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | ID로 정의된 도형을 Z-순서에서 한 단계 앞으로 이동합니다. |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | ID로 정의된 도형을 Z-순서의 앞쪽으로 이동합니다. |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | 페이지의 범위에 따라 페이지의 도형을 중앙에 배치합니다. 도형을 중앙에 배치해도 서로에 대한 위치는 변경되지 않습니다. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | 연결자를 통해 도형을 연결합니다. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | 연결자를 통해 도형을 연결합니다. |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | 연결자를 통해 도형을 연결합니다. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | 연결자 인덱스를 통해 도형을 연결합니다. |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | 연결자 인덱스를 통해 도형을 연결합니다. |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | 비관리 리소스를 해제, 릴리스 또는 재설정과 관련된 애플리케이션 정의 작업을 수행합니다. |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | 베지어 그리기 과정입니다. 점의 개수는 3개 이상이어야 합니다. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | 단일 선을 그리는 과정입니다. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | 선을 그리는 과정입니다. |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | 선을 그리는 과정입니다. |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | 타원을 그리는 과정입니다. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | 폴리라인을 그리는 과정입니다. |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | 폴리라인을 그리는 과정. |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | 사각형을 그리는 과정. |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | 스플라인을 그리는 과정. |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | 컨테이너를 생성하는 과정. |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | 도형을 연결 |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | 도형을 연결합니다. |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | 컨테이너 내 도형을 연결 |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | 연결 이름을 사용하여 컨테이너 내 도형을 연결 |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | 컨테이너에서 연결 ID로 도형을 연결 |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | Connector의 BeginX에 도형을 연결 |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | Connector의 EndX에 도형을 연결 |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | 페이지의 도형을 배치하고/또는 커넥터를 재배치합니다. |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | 페이지를 다른 위치로 이동합니다. |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | ID로 정의된 도형을 Z-순서에서 한 단계 뒤로 이동합니다. |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | ID로 정의된 도형을 Z-순서의 뒤쪽으로 이동합니다. |

### 또 보기

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


