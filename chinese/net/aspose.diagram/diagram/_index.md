---
title: "类图"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Diagram 类。Visio 对象层次结构的根元素"
type: docs
url: /zh/net/aspose.diagram/diagram/
---
## Diagram class

Visio 对象层次结构的根元素。

```csharp
public class Diagram : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Diagram](diagram/#constructor)() | 默认构造函数。 |
| [Diagram](diagram/#constructor_1)(Stream) | 公共类构造函数，从流中加载图表。 |
| [Diagram](diagram/#constructor_4)(string) | 公共类构造函数，从文件中加载图表。 |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | 公共类构造函数，使用预定义格式从流中加载图表。 |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | 公共类构造函数，使用预定义的加载文件选项从流中加载图表。 |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | 公共类构造函数，使用预定义格式从文件中加载图表。 |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | 公共类构造函数，使用预定义的加载文件选项从文件中加载图表。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | 指定活动页面 |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | 用于创建文档的 Visio 实例的构建号。 |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | 包含文档的颜色表。每个文档只有一个颜色表，列出 24 种可用于形状、文本和图层等对象的标准颜色。 |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | 包含文档的 DataConnection 元素。 |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | 与 Document 对象关联的 DataRecordset 对象集合。 |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | 用户在 Microsoft Office 2010 语言首选项中指定的用户界面语言的唯一 ID。 |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | 包含文档属性元素，例如文档的标题、作者等。 |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | 包含指定文档设置的元素。 |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | 指定文档的 ShapeSheet 结构。 |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | 包含文档的 MIME（多用途互联网邮件扩展）编码的 MAPI 电子邮件路由单。 |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | 为对象应响应的每个事件包含一个 EventItem 元素。 |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | 指示 Fonts 文件夹路径 |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | 包含 Font 元素的集合 |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | 包含文档页眉和页脚的元素。 |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | 获取和设置中断监视器。 |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | 指示文档是否已在 Visio 之外被修改。如果存在，Visio 将完整测试文件内容。对于在 Visio 之外创建的文件请省略此项。 |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | Master 对象集合。 |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | 是否在绘图中使用公制单位。将此属性设为 True（1）以使用公制单位；设为 False（0）以使用英制单位。 |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | Page 对象集合。 |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | 传递给文档以自定义功能区用户界面的 Ribbon XML 字符串。 |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | XML 值。 |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | 指示文档是否已在 Visio 之外被修改。如果存在，Visio 将完整测试文件内容。对于在 Visio 之外创建的文件请省略此项。 |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | 集合 StyleSheet 对象。 |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | 传递给文档的 Ribbon XML 字符串，用于自定义快速访问工具栏或功能区。 |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | 存储有关文档图表验证的信息。 |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | 获取 VbaProject[`VbaProject`](./vbaproject/)。 |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | 包含 Microsoft Visual Basic for Applications 项目数据，采用 MIME（多用途互联网邮件扩展）编码格式。 |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Visio 实例的版本号。Microsoft Visio 2010 = 14。 |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | 包含文档的 Window 元素。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | 通过 master 的 Name 或 NameU 将 master 添加到源图的图表中。 |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | 通过 master 的 ID 将 master 添加到模板流的图表中。 |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | 通过 master 的 Name 或 NameU 将 master 添加到模板流的图表中。 |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | 通过 master 的 ID 将 master 添加到模板文件的图表中。 |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | 通过 master 的 Name 或 NameU 将 master 添加到模板文件的图表中。 |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | 将由母版创建的形状添加到特定页面。 |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | 在页面上添加由母版创建且具有定义的 PinX 和 PinY 的形状。 |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | 在页面上添加由母版创建且具有定义的 PinX、PinY、宽度和高度的形状。 |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | 合并另一个 Diagram 对象。 |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | 从源 Diagram 复制 Theme。 |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | 执行应用程序定义的任务，涉及释放、释放或重置非托管资源。 |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | 获取默认字体文件夹路径 |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | 获取未使用的 Styles |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | 指示此 diagram 是否具有隐藏信息。 |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | 为 diagram 的所有页面布局形状和/或重新路由连接器。 |
| [Print](../../aspose.diagram/diagram/print/#print)() | 将整个文档打印到默认打印机。 |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | 将整个文档打印到默认打印机。 |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | 将整个文档打印到指定的打印机，使用标准（无用户界面）打印控制器。 |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | 根据指定的打印机设置打印文档，使用标准（无用户界面）打印控制器并指定文档名称。 |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | 将整个文档打印到指定的打印机，使用标准（无用户界面）打印控制器。 |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | 打印文档，使用标准（无用户界面）打印控制器并指定文档名称。 |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | 根据指定的打印机设置打印文档，使用标准（无用户界面）打印控制器并指定文档名称。 |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | 打印文档，使用标准（无用户界面）打印控制器并指定文档名称。 |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | 为 Diagram 中的所有 DataRecordSet 调用 Refresh 方法。 |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | 删除未使用的信息 |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | 从此 diagram 中移除 VBA/macro。 |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | 将 diagram 数据保存到流中。 |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | 使用指定的保存选项将图表保存到流中。 |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | 将图表数据保存到文件中。 |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | 使用指定的保存选项将文档保存到文件中。 |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | 将图表从 vsd 流导出为 vdw 流格式。尚未实现。 |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | 将图表从 vsd 流导出为 *.vdw 文件格式。尚未实现。 |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | 将图表从 vsd 文件导出为 vdw 流格式。尚未实现。 |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | 将图表从 vsd 导出为 vdw 格式。尚未实现。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


