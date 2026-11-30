---
title: "类 DataRecordSet"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.DataRecordSet 类。存储、刷新格式并公开从 Microsoft Visio 中的数据库查询的数据"
type: docs
url: /zh/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

在 Microsoft Visio 中存储、格式化、刷新并公开从数据库查询的数据。

```csharp
public class DataRecordSet
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [DataRecordSet](datarecordset/)() | 构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | 包含符合 ADO 经典 XML 架构的 XML，用于 ADO 记录集，并描述数据记录集中的数据。 |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | 定义一条规则，将父 DataRecordset 元素中的列与用户界面中上一次成功的自动链接操作产生的形状数据项进行比较。 |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | 校验和值，由 Visio 生成，基于 data-recordset 属性。将此属性设为 0；Visio 在运行时重新计算此值。 |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | 用于从数据源查询数据的命令字符串。 |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | 关联的 DataConnection 对象的连接 ID。对于 XML 数据源不存在此项。 |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | 包含数据记录集中的所有 DataColumn 元素。 |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | 数据记录集 ID，在文档中唯一。 |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | 数据记录集的显示（或“友好”）名称。 |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | 下一个可用的 Visio 行 ID。 |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | 应用于数据记录集的选项。可能的值可以是下表中所示的一个或多个值的任意组合。 |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | 标识数据记录集中的一个或多个主键列。 |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | 指示在数据记录集刷新后与形状关联且出现冲突的行。RowID - 指示在数据记录集刷新后与形状关联且出现冲突的行。ShapeID - 发生冲突的形状的形状 ID。PageID - 发生冲突的形状的页面 ID。 |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Visio 自动刷新数据记录集的频率（以分钟为单位）。此值必须大于或等于 1。 |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | 是否应禁用数据调和用户界面。True（1）表示禁用用户界面（UI），False（0）表示启用 UI。 |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | 在数据记录集刷新时，是否覆盖链接到数据的形状中形状数据项的用户更改。 |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | 定义在复制或剪切形状时如何处理形状-数据链接。1 表示替换目标形状中已有的链接。0 表示保留目标形状中已有的链接。如果此属性缺失，Visio 将询问用户在复制或剪切时是否替换链接。 |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | 将 data-recordset 行映射到形状。RowID - 行的 Row ID，在数据记录集中唯一。ShapeID - 与由 RowID 标识的 data-recordset 行中的数据关联的形状的 Shape ID。PageID - 与由 RowID 标识的 data-recordset 行中的数据关联的形状的 Page ID。 |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | 是否使用数据记录集中的行顺序作为主键。如果行 ID 由行顺序决定，则为 True（1）；如果行 ID 由数据记录集主键列的值决定，则为 False（0）。 |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | 数据记录集上次刷新的日期和时间。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | 执行与已连接的（非 XML 基础的）DataRecordset 关联的查询字符串，并使用查询返回的数据源中的新数据更新链接的形状。 |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | 执行与已连接的（非 XML 基础的）DataRecordset 关联的查询字符串，并使用查询返回的数据源中的新数据更新链接的形状。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


