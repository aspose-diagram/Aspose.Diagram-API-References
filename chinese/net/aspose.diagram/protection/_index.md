---
title: "类 Protection"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Protection 类。锁定有助于防止对形状的意外更改，但不会阻止 Microsoft Visio 在其他情况下重置值。它也不能防止在 ShapeSheet 窗口中进行的更改。"
type: docs
url: /zh/net/aspose.diagram/protection/
---
## Protection class

锁定有助于防止对形状的意外更改，但不会阻止 Microsoft Visio 在其他情况下重置值。它也无法防止在 ShapeSheet 窗口中进行的更改。

```csharp
public class Protection
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [Del](../../aspose.diagram/protection/del/) { get; set; } | 指示元素是否已在本地删除的标志。值为 1 表示该元素已在本地删除。 |
| [LockAspect](../../aspose.diagram/protection/lockaspect/) { get; } | 指定形状的宽高比是否被锁定。如果锁定，形状只能按比例缩放；不能在单一维度上进行缩放。 |
| [LockBegin](../../aspose.diagram/protection/lockbegin/) { get; } | 指定一维形状的起始点是否锁定到特定位置。 |
| [LockCalcWH](../../aspose.diagram/protection/lockcalcwh/) { get; } | 指定形状的选取矩形是否被锁定，以便在编辑顶点或在 Geom 元素中更改元素类型时不会重新计算。 |
| [LockCrop](../../aspose.diagram/protection/lockcrop/) { get; } | 指定外部对象是否被锁定，防止在 Microsoft Visio 中使用裁剪工具进行裁剪。 |
| [LockCustProp](../../aspose.diagram/protection/lockcustprop/) { get; } | 确定用户是否可以通过使用“定义自定义属性”对话框在用户界面 (UI) 中添加、删除或修改自定义属性。 |
| [LockDelete](../../aspose.diagram/protection/lockdelete/) { get; } | 指定形状是否被锁定，防止被删除。 |
| [LockEnd](../../aspose.diagram/protection/lockend/) { get; } | 指定一维形状的端点是否锁定到特定位置。 |
| [LockFormat](../../aspose.diagram/protection/lockformat/) { get; } | 指定形状的格式是否被锁定，从而无法更改。具体而言，此元素防止更改文本、线条和填充格式，或更改形状继承的 Style 元素。 |
| [LockFromGroupFormat](../../aspose.diagram/protection/lockfromgroupformat/) { get; } | 允许子形状阻止在 Visio 用户界面中应用于父组形状的格式更改，这些更改本会级联到各个组形状。 |
| [LockGroup](../../aspose.diagram/protection/lockgroup/) { get; } | 指定组是否被锁定，从而无法取消分组。 |
| [LockHeight](../../aspose.diagram/protection/lockheight/) { get; } | 指定形状的高度是否被锁定。如果锁定，调整形状大小时高度保持不变。 |
| [LockMoveX](../../aspose.diagram/protection/lockmovex/) { get; } | 指定形状的水平位置是否被锁定，从而无法水平移动。 |
| [LockMoveY](../../aspose.diagram/protection/lockmovey/) { get; } | 指定形状的垂直位置是否被锁定，从而无法垂直移动。 |
| [LockRotate](../../aspose.diagram/protection/lockrotate/) { get; } | 指定形状是否被锁定，防止使用 Microsoft Visio 中的旋转工具或向左旋转、向右旋转命令进行旋转。 |
| [LockSelect](../../aspose.diagram/protection/lockselect/) { get; } | 指定形状的选取矩形是否被锁定，以便在编辑顶点或在 Geom 元素中更改元素类型时不会重新计算。 |
| [LockTextEdit](../../aspose.diagram/protection/locktextedit/) { get; } | 指定形状的文本是否被锁定，从而无法编辑。不过，仍可以通过应用样式或使用文本对话框的字体选项卡中的 Style 选项来格式化文本。 |
| [LockThemeColors](../../aspose.diagram/protection/lockthemecolors/) { get; } | 阻止用户将主题颜色应用于形状。 |
| [LockThemeEffects](../../aspose.diagram/protection/lockthemeeffects/) { get; } | 阻止用户将主题效果应用于形状。 |
| [LockVtxEdit](../../aspose.diagram/protection/lockvtxedit/) { get; } | 指定形状的顶点是否被锁定，从而无法使用工具栏上的任何工具进行编辑。 |
| [LockWidth](../../aspose.diagram/protection/lockwidth/) { get; } | 指定形状的宽度是否被锁定，从而在调整形状大小时保持不变。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


