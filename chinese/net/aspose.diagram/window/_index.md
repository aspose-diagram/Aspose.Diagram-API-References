---
title: "类 Window"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Window 类。表示 Microsoft Visio 实例中的一个打开的窗口。此元素包含在 Visio 首次打开 DatadiagramML 文件时精确重新创建应用工作区中用户界面窗口所需的信息。"
type: docs
url: /zh/net/aspose.diagram/window/
---
## Window class

表示 Microsoft Visio 实例中的一个打开窗口。此元素包含在 Visio 首次打开 DatadiagramML 文件时，在应用工作区中精确重新创建用户界面窗口所需的信息。

```csharp
public class Window
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Window](window/)() | 构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Container](../../aspose.diagram/window/container/) { get; set; } | 容器的 ID：Page、Sheet 或 Master。仅在指定了 ContainerType 时相关且必要。 |
| [ContainerType](../../aspose.diagram/window/containertype/) { get; set; } | 可能是以下值之一：Document、Page 或 Master。仅在 WindowType 指定为 Drawing 或 Sheet 时相关。 |
| [Document](../../aspose.diagram/window/document/) { get; set; } | 此窗口中显示的文档的文件路径。当 WindowType 指定为 Stencil 时，此属性相关。 |
| [DynamicGridEnabled](../../aspose.diagram/window/dynamicgridenabled/) { get; set; } | 指定文档或窗口是否启用动态网格功能。 |
| [GlueSettings](../../aspose.diagram/window/gluesettings/) { get; set; } | 指定在文档中启用粘合时，形状粘合到的对象。 |
| [ID](../../aspose.diagram/window/id/) { get; set; } | 元素在其父元素中的唯一 ID。 |
| [Master](../../aspose.diagram/window/master/) { get; set; } | 如果此窗口显示的是母版，则为母版 ID。 |
| [Page](../../aspose.diagram/window/page/) { get; set; } | 如果此窗口显示的是页面，则为页面 ID。仅当 WindowType 指定为 Drawing 且 ContainerType 指定为 Page 时相关。 |
| [ParentWindow](../../aspose.diagram/window/parentwindow/) { get; set; } | 此模板窗口所在的窗口 ID。仅当 WindowType 指定为 Stencil 时相关。 |
| [ReadOnly](../../aspose.diagram/window/readonly/) { get; set; } | 如果此模板不是文档模板，则为只读标志。 |
| [Sheet](../../aspose.diagram/window/sheet/) { get; set; } | 容器中工作表的 ID。仅在容器指定为 Sheet 时相关。 |
| [ShowConnectionPoints](../../aspose.diagram/window/showconnectionpoints/) { get; set; } | 指定是否在窗口中显示连接点。 |
| [ShowGrid](../../aspose.diagram/window/showgrid/) { get; set; } | 指定是否在绘图窗口中显示网格。 |
| [ShowGuides](../../aspose.diagram/window/showguides/) { get; set; } | 指定是否在绘图窗口中显示参考线。 |
| [ShowPageBreaks](../../aspose.diagram/window/showpagebreaks/) { get; set; } | 指定是否在窗口中显示分页符。 |
| [ShowRulers](../../aspose.diagram/window/showrulers/) { get; set; } | 指定是否在绘图窗口中显示标尺。 |
| [SnapAngles](../../aspose.diagram/window/snapangles/) { get; } | 包含 SnapAngle 元素的集合。 |
| [SnapExtensions](../../aspose.diagram/window/snapextensions/) { get; set; } | 指定特定捕捉扩展设置在活动窗口中是启用还是禁用。该值可以是下表中值的总和。 |
| [SnapSettings](../../aspose.diagram/window/snapsettings/) { get; set; } | 指定在窗口中启用捕捉时，形状捕捉到的对象。该值可以是下表中数值的组合。 |
| [StencilGroup](../../aspose.diagram/window/stencilgroup/) { get; set; } | 指定窗口所属的合并模板窗口组。此属性仅对 WindowType 为 Stencil 的 Window 元素且模板窗口属于合并的模板窗口组时相关。所有属于同一合并组的模板窗口具有相同的 StencilGroup 元素值。 |
| [StencilGroupPos](../../aspose.diagram/window/stencilgrouppos/) { get; set; } | 包含一个整数，指定模板在窗口中组内的相对位置。 |
| [TabSplitterPos](../../aspose.diagram/window/tabsplitterpos/) { get; set; } | 指定绘图窗口页面标签控件的宽度（占绘图窗口总宽度的比例）。 |
| [ViewCenterX](../../aspose.diagram/window/viewcenterx/) { get; set; } | 可选的 double 类型。 |
| [ViewCenterY](../../aspose.diagram/window/viewcentery/) { get; set; } | 可选的 double 类型。 |
| [ViewScale](../../aspose.diagram/window/viewscale/) { get; set; } | 可选的 double 类型。 |
| [WindowHeight](../../aspose.diagram/window/windowheight/) { get; set; } | 窗口矩形的高度。 |
| [WindowLeft](../../aspose.diagram/window/windowleft/) { get; set; } | 窗口矩形的左坐标。 |
| [WindowState](../../aspose.diagram/window/windowstate/) { get; set; } | 此属性可以是以下值的组合。 |
| [WindowTop](../../aspose.diagram/window/windowtop/) { get; set; } | 窗口矩形的顶部坐标。 |
| [WindowType](../../aspose.diagram/window/windowtype/) { get; set; } | 一个枚举值，可为以下之一：Drawing、Sheet、Stencil 或 Icon。WindowType='Stencil' 的 Window 元素必须在其父绘图窗口（WindowType='Drawing'）之后、在任何其他绘图窗口元素之前出现。 |
| [WindowWidth](../../aspose.diagram/window/windowwidth/) { get; set; } | 窗口矩形的宽度。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


