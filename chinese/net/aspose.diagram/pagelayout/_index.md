---
title: "类 PageLayout"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.PageLayout 类。包含控制形状和连接器页面布局设置的单元格，例如页面上所有形状之间的间距、页面上所有连接器之间的间距以及页面上所有连接器的路由样式"
type: docs
url: /zh/net/aspose.diagram/pagelayout/
---
## PageLayout class

包含控制形状和连接器页面布局设置的单元格，例如页面上所有形状之间的间距、所有连接器之间的间距以及所有连接器的路由样式。

```csharp
public class PageLayout
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [AvenueSizeX](../../aspose.diagram/pagelayout/avenuesizex/) { get; } | 确定在使用 Microsoft Visio 布局绘图页面上的形状时，形状之间的垂直间距。 |
| [AvenueSizeY](../../aspose.diagram/pagelayout/avenuesizey/) { get; } | 确定在使用 Microsoft Visio 布局绘图页面上的形状时，形状之间的垂直间距。 |
| [AvoidPageBreaks](../../aspose.diagram/pagelayout/avoidpagebreaks/) { get; } | 指定当用户在“形状”菜单中选择“布局形状”时，形状在页面上的放置方式。 |
| [BlockSizeX](../../aspose.diagram/pagelayout/blocksizex/) { get; } | 确定垂直块大小，即在使用 Microsoft Visio 布局绘图页面上的形状时，每个形状必须适应的区域。 |
| [BlockSizeY](../../aspose.diagram/pagelayout/blocksizey/) { get; } | 确定在使用 Microsoft Visio 布局绘图页面上的形状时，形状之间的水平间距。 |
| [CtrlAsInput](../../aspose.diagram/pagelayout/ctrlasinput/) { get; } | 确定在使用控制手柄操作形状时，哪个形状是父形状。此元素设置绘图页面上所有形状的行为。 |
| [Del](../../aspose.diagram/pagelayout/del/) { get; set; } | 指示元素是否已在本地删除的标志。值为 1 表示该元素已在本地删除。 |
| [DynamicsOff](../../aspose.diagram/pagelayout/dynamicsoff/) { get; } | 指定可放置形状是否移动以及连接器是否在绘图页面上绕过其他形状和连接器重新路由。 |
| [EnableGrid](../../aspose.diagram/pagelayout/enablegrid/) { get; } | 指定当用户选择“布局形状”（Shape 菜单）时，Microsoft Visio 是否基于内部页面网格布局形状。 |
| [LineAdjustFrom](../../aspose.diagram/pagelayout/lineadjustfrom/) { get; } | 指定在相互覆盖时需要分隔开的动态连接器。 |
| [LineAdjustTo](../../aspose.diagram/pagelayout/lineadjustto/) { get; } | 指定在相互覆盖时需要对齐在一起的动态连接器。 |
| [LineJumpCode](../../aspose.diagram/pagelayout/linejumpcode/) { get; } | 指定绘图页面上所有没有本地线跳转样式的连接器的线跳转样式。 |
| [LineJumpFactorX](../../aspose.diagram/pagelayout/linejumpfactorx/) { get; } | 指定页面上动态连接器水平段的折线跳跃大小，作为 LineToLineX 元素值的百分比（该元素指定绘图页面上所有连接器之间的水平间距）。此元素的取值范围为 0 到 10。 |
| [LineJumpFactorY](../../aspose.diagram/pagelayout/linejumpfactory/) { get; } | 指定页面上动态连接器垂直段的折线跳跃大小，作为 LineToLineY 元素值的百分比（该元素指定绘图页面上所有连接器之间的垂直间距）。此元素的取值范围为 0 到 10。 |
| [LineJumpStyle](../../aspose.diagram/pagelayout/linejumpstyle/) { get; } | 指定在绘图页面上动态连接器水平段的线路跳转方向，前提是您尚未为其应用本地跳转方向。 |
| [LineRouteExt](../../aspose.diagram/pagelayout/linerouteext/) { get; } | 指定页面上所有连接器的默认外观。 |
| [LineToLineX](../../aspose.diagram/pagelayout/linetolinex/) { get; } | 指定绘图页面上动态连接线之间的最小水平间距。 |
| [LineToLineY](../../aspose.diagram/pagelayout/linetoliney/) { get; } | 指定绘图页面上动态连接线之间的最小垂直间距。 |
| [LineToNodeX](../../aspose.diagram/pagelayout/linetonodex/) { get; } | 指定绘图页面上动态连接线与形状之间的最小垂直间距。 |
| [LineToNodeY](../../aspose.diagram/pagelayout/linetonodey/) { get; } | 确定水平块大小，即在使用 Microsoft Visio 对绘图页面上的形状进行布局时，每个形状必须适配的区域。 |
| [PageLineJumpDirX](../../aspose.diagram/pagelayout/pagelinejumpdirx/) { get; } | 指定在绘图页面上垂直动态连接器的线路跳转方向，针对尚未应用本地跳转方向的情况。 |
| [PageLineJumpDirY](../../aspose.diagram/pagelayout/pagelinejumpdiry/) { get; } | 指定绘图页面上动态连接线与形状之间的最小水平间距。 |
| [PageShapeSplit](../../aspose.diagram/pagelayout/pageshapesplit/) { get; } | 指示页面上的形状是否可以自动拆分。 |
| [PlaceDepth](../../aspose.diagram/pagelayout/placedepth/) { get; } | 指定当用户在绘图页面上将可放置形状拖动到另一个可放置形状附近时，是否使可放置形状自动远离。 |
| [PlaceFlip](../../aspose.diagram/pagelayout/placeflip/) { get; } | 指定在使用 Microsoft Visio 的“布局形状”命令布局形状时，可放置形状在页面上的翻转和/或旋转方式。允许使用以下十六进制值。 |
| [PlaceStyle](../../aspose.diagram/pagelayout/placestyle/) { get; } | 指定绘图页面上所有没有本地路由样式的动态连接器的路由样式和方向。 |
| [PlowCode](../../aspose.diagram/pagelayout/plowcode/) { get; } | 确定要为其添加跳转的动态连接器。 |
| [ResizePage](../../aspose.diagram/pagelayout/resizepage/) { get; } | 指定用户在选择“布局形状”（形状菜单）后，是否扩大页面以容纳绘图。 |
| [RouteStyle](../../aspose.diagram/pagelayout/routestyle/) { get; } | 对于自动布局的绘图，指定在创建布局之前对绘图进行分析的方法，并确定布局的类型。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


