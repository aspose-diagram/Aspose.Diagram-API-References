---
title: "类 ForeignData"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.ForeignData 类。包含 MIME 多用途互联网邮件扩展编码的图片数据 BLOB，例如 Windows 元文件位图或 OLE 数据。"
type: docs
url: /zh/net/aspose.diagram/foreigndata/
---
## ForeignData class

包含 MIME（多用途互联网邮件扩展）编码的图片数据 BLOB，例如 Windows 元文件、位图或 OLE 数据。

```csharp
public class ForeignData
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [CompressionLevel](../../aspose.diagram/foreigndata/compressionlevel/) { get; set; } | 仅当外部数据是基于光栅的外部对象（如 DIB、JPG、PNG、TIFF 或 GIF 文件）时，此属性才有意义。该值表示对文件应用的压缩级别。压缩级别以百分之一百为单位衡量。 |
| [CompressionType](../../aspose.diagram/foreigndata/compressiontype/) { get; set; } | 此属性仅在外部数据为基于光栅的外部对象（如 DIB、JPG、PNG、TIFF 或 GIF 文件）时才有意义。该值指示文件所使用的压缩类型。 |
| [ExtentX](../../aspose.diagram/foreigndata/extentx/) { get; set; } | 仅当外部数据是元文件时，此属性才有意义。该值表示元文件的水平范围。 |
| [ExtentY](../../aspose.diagram/foreigndata/extenty/) { get; set; } | 仅当外部数据是元文件时，此属性才有意义。该值表示元文件的垂直范围。 |
| [ForeignType](../../aspose.diagram/foreigndata/foreigntype/) { get; set; } | 数据类型。 |
| [ImageData](../../aspose.diagram/foreigndata/imagedata/) { get; set; } | 将 OLE 对象的图像表示为字节数组。 |
| [MappingMode](../../aspose.diagram/foreigndata/mappingmode/) { get; set; } | 仅当外部数据是元文件时，此属性才有意义。该值表示元文件的映射模式。 |
| [ObjectData](../../aspose.diagram/foreigndata/objectdata/) { get; set; } | 表示嵌入的 ole 对象数据为字节数组。 |
| [ObjectHeight](../../aspose.diagram/foreigndata/objectheight/) { get; set; } | 此属性仅在外部数据为 OLE2 嵌入对象时才有意义。该值表示对象在页面单位中的高度。 |
| [ObjectSourceFullName](../../aspose.diagram/foreigndata/objectsourcefullname/) { get; set; } | 返回链接的 OLE 对象的源文件的完整名称。 |
| [ObjectType](../../aspose.diagram/foreigndata/objecttype/) { get; set; } | 如果 ForeignType 属性为 "Object"，则 ForeignData 元素必须也具有 ObjectType 属性。 |
| [ObjectWidth](../../aspose.diagram/foreigndata/objectwidth/) { get; set; } | 此属性仅在外部数据为 OLE2 嵌入对象时才有意义。该值表示对象在页面单位中的宽度。 |
| [ShowAsIcon](../../aspose.diagram/foreigndata/showasicon/) { get; set; } | 此属性仅在外部数据为 OLE2 嵌入对象时才有意义。 |
| [Value](../../aspose.diagram/foreigndata/value/) { get; set; } | 包含 MIME（多用途互联网邮件扩展）编码的图片数据 BLOB，例如 Windows 元文件、位图或 OLE 数据。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.diagram/foreigndata/clone/)() | 创建此实例的深拷贝。 |

### 另请参阅

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


