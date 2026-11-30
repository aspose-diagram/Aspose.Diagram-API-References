---
title: "类 Page"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Page 类。包含定义文档中页面的元素"
type: docs
url: /zh/net/aspose.diagram/page/
---
## Page class

包含定义文档中页面的元素。

```csharp
public class Page : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Page](page/#constructor)() | 构造函数。 |
| [Page](page/#constructor_1)(int) | 构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AssociatedPage](../../aspose.diagram/page/associatedpage/) { get; set; } | 原始绘图页面的 ID，该页面已被绘图审阅者在单独的标记覆盖层上进行标记。 |
| [Background](../../aspose.diagram/page/background/) { get; set; } | 指示页面是否为背景页的标志。 |
| [BackPage](../../aspose.diagram/page/backpage/) { get; set; } | 页面的背景页。 |
| [Connects](../../aspose.diagram/page/connects/) { get; } | 包含每两个形状之间连接的 Connect 元素。 |
| [ID](../../aspose.diagram/page/id/) { get; set; } | 元素在其父元素中的唯一 ID。 |
| [Name](../../aspose.diagram/page/name/) { get; set; } | 元素的名称。 |
| [NameU](../../aspose.diagram/page/nameu/) { get; set; } | 元素的通用名称。 |
| [Pages](../../aspose.diagram/page/pages/) { get; set; } | Page 集合。 |
| [PageSheet](../../aspose.diagram/page/pagesheet/) { get; } | 包含定义页面工作表的元素，适用于 Page 或 Master 元素。 |
| [PresetTheme](../../aspose.diagram/page/presettheme/) { set; } | 对该页面应用预设主题 |
| [PresetThemeQuickStyle](../../aspose.diagram/page/presetthemequickstyle/) { set; } | 对该页面应用预设主题变体快速样式 |
| [PresetThemeVariant](../../aspose.diagram/page/presetthemevariant/) { set; } | 将预设主题变体应用于此页面 |
| [ReviewerID](../../aspose.diagram/page/reviewerid/) { get; set; } | 与标记覆盖关联的审阅者 ID。 |
| [Shapes](../../aspose.diagram/page/shapes/) { get; } | 形状集合。 |
| [ViewCenterX](../../aspose.diagram/page/viewcenterx/) { get; set; } | ViewCenterX 和 ViewCenterY 指定页面上的中心点，新视图（窗口）在首次打开时将采用该中心点。 |
| [ViewCenterY](../../aspose.diagram/page/viewcentery/) { get; set; } | ViewCenterX 和 ViewCenterY 指定页面上的中心点，新视图（窗口）在首次打开时将采用该中心点。 |
| [ViewScale](../../aspose.diagram/page/viewscale/) { get; set; } | 打开页面的新视图（窗口）时使用的默认放大倍率。例如，1 = 100%；1.5 = 150%，依此类推。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddActiveXControl](../../aspose.diagram/page/addactivexcontrol/)(ControlType, double, double, double, double) | 创建一个 Activex 控件。 |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_2)(long, string) | 向具有形状 ID 的形状添加注释。 |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment)(Shape, string) | 向形状添加注释。 |
| [AddComment](../../aspose.diagram/page/addcomment/#addcomment_1)(double, double, string) | 添加具有定义的 PinX 和 PinY 的注释。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape)(Shape, string) | 将由母版创建的形状添加到特定页面。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_5)(double, double, string) | 在页面上添加由母版创建且具有定义的 PinX 和 PinY 的形状。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_6)(double, double, string, bool) | 在页面上添加由母版创建且具有定义的 PinX 和 PinY 的形状。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_1)(double, double, double, double, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_3)(double, double, double, double, string) | 在页面上添加由母版创建且具有定义的 PinX、PinY、宽度和高度的形状。 |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_2)(double, double, double, double, Stream, Stream) |  |
| [AddShape](../../aspose.diagram/page/addshape/#addshape_4)(double, double, double, double, string, bool) | 在页面上添加由母版创建且具有定义的 PinX 和 PinY 的形状。 |
| [AddText](../../aspose.diagram/page/addtext/#addtext)(double, double, double, double, string) | 添加具有定义的 PinX 和 PinY 的文本。 |
| [AddText](../../aspose.diagram/page/addtext/#addtext_1)(double, double, double, double, string, string, string, double) | 添加具有定义的 PinX 和 PinY 的文本。 |
| [ApplyStyle](../../aspose.diagram/page/applystyle/)(int, int, int) | 为整页应用样式。 |
| [AutoSpaceShapes](../../aspose.diagram/page/autospaceshapes/)(ShapeCollection, AutoSpaceOptions) | 自动间隔形状 |
| [BringForward](../../aspose.diagram/page/bringforward/)(long) | 将由 ID 定义的形状在 Z 顺序中向前移动一个位置。 |
| [BringToFront](../../aspose.diagram/page/bringtofront/)(long) | 将由 ID 定义的形状移至 Z 顺序的最前面。 |
| [CenterDrawing](../../aspose.diagram/page/centerdrawing/)() | 根据页面的范围居中页面的形状。居中形状不会改变它们相互之间的位置。 |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_1)(long, ConnectionPointPlace, long, ConnectionPointPlace, long) | 通过连接器连接形状。 |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector_2)(long, string, long, string, long) | 通过连接器连接形状。 |
| [ConnectShapesViaConnector](../../aspose.diagram/page/connectshapesviaconnector/#connectshapesviaconnector)(Shape, ConnectionPointPlace, Shape, ConnectionPointPlace, Shape) | 通过连接器连接形状。 |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex_1)(long, int, long, int, long) | 通过连接器索引连接形状。 |
| [ConnectShapesViaConnectorIndex](../../aspose.diagram/page/connectshapesviaconnectorindex/#connectshapesviaconnectorindex)(Shape, int, Shape, int, Shape) | 通过连接器索引连接形状。 |
| [Copy](../../aspose.diagram/page/copy/)(Page) |  |
| [Dispose](../../aspose.diagram/page/dispose/)() | 执行应用程序定义的任务，涉及释放、释放或重置非托管资源。 |
| [DrawBezier](../../aspose.diagram/page/drawbezier/)(double, double, double, double, PointF[]) | 绘制贝塞尔曲线的过程。点的数量应大于或等于 3。 |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline)(double, double, double, double) | 绘制单条线的过程。 |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_1)(double, double, double, double, double[]) | 绘制线条的过程。 |
| [DrawLine](../../aspose.diagram/page/drawline/#drawline_2)(double, double, double, double, PointF[]) | 绘制线条的过程。 |
| [DrawOwal](../../aspose.diagram/page/drawowal/)(double, double, double, double) | 绘制椭圆的过程。 |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_2)(double[]) | 绘制折线的过程。 |
| [DrawPolyline](../../aspose.diagram/page/drawpolyline/#drawpolyline_1)(double, double, double, double, PointF[]) | 绘制 polyline 的过程。 |
| [DrawRectangle](../../aspose.diagram/page/drawrectangle/#drawrectangle)(double, double, double, double) | 绘制 rectangle 的过程。 |
| [DrawSpline](../../aspose.diagram/page/drawspline/)(double, double, double, double, PointF[]) | 绘制 spline 的过程。 |
| [DropContainer](../../aspose.diagram/page/dropcontainer/)(Shape) | 创建 Container 的过程。 |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes_1)(long, ConnectionPointPlace, long) | 粘合形状 |
| [GlueShapes](../../aspose.diagram/page/glueshapes/#glueshapes)(Shape, ConnectionPointPlace, Shape) | 粘合形状。 |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer)(long, int, int, long) | 在容器中粘合形状 |
| [GlueShapesInContainer](../../aspose.diagram/page/glueshapesincontainer/#glueshapesincontainer_1)(long, string, string, long) | 使用连接名称在容器中粘合形状 |
| [GlueShapesInContainerByID](../../aspose.diagram/page/glueshapesincontainerbyid/)(long, int, int, long) | 通过连接 ID 在容器中粘合形状 |
| [GlueShapeToConnectorBeginX](../../aspose.diagram/page/glueshapetoconnectorbeginx/)(long, string, long) | 将形状粘合到 Connector 的 BeginX |
| [GlueShapeToConnectorEndX](../../aspose.diagram/page/glueshapetoconnectorendx/)(long, string, long) | 将形状粘合到 Connector 的 EndX |
| [Layout](../../aspose.diagram/page/layout/)(LayoutOptions) | 布局页面的形状和/或重新路由连接器。 |
| [MoveTo](../../aspose.diagram/page/moveto/)(int) | 将页面移动到页面中的其他位置。 |
| [SendBackward](../../aspose.diagram/page/sendbackward/)(long) | 将由 ID 定义的形状向后移动一个 z 顺序位置。 |
| [SendToBack](../../aspose.diagram/page/sendtoback/)(long) | 将由 ID 定义的形状移动到 z 顺序的最底层。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


