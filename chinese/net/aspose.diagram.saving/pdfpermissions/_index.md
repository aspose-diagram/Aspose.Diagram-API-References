---
title: "枚举 PdfPermissions"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Aspose.Diagram.Saving.PdfPermissions 枚举。指定 PDF 文档的用户权限"
type: docs
url: /zh/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

指定 PDF 文档的用户权限。

```csharp
[Flags]
public enum PdfPermissions
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| DisallowAll | `0` | 禁止对 PDF 文档的所有操作。这是默认值。 |
| Printing | `4` | 允许打印文档。 |
| ModifyContents | `8` | 允许修改文档的内容。 |
| ContentCopy | `10` | 允许复制或以其他方式提取文档中的文本和图形，包括用于辅助功能的提取。 |
| ModifyAnnotations | `20` | 允许添加或修改文本注释。使用 RC4 40 位加密时，此选项还允许填写表单字段。 |
| FillIn | `100` | 允许填写表单并签署文档。使用 RC4 40 位加密时，此选项被忽略，只要设置了 ModifyAnnotations，就允许填写表单。 |
| ContentCopyForAccessibility | `200` | 允许提取文本和图形，以支持残障用户的可访问性或其他用途。使用 RC4 40 位加密时，此选项被忽略，只要设置了 ContentCopy，就允许可访问性。 |
| DocumentAssembly | `400` | 允许组装文档：插入、旋转或删除页面，并创建书签或缩略图等导航元素。使用 RC4 40 位加密时，此选项被忽略，只要设置了 ModifyContents，就允许文档组装。 |
| HighResolutionPrinting | `804` | 允许以最高可能分辨率打印文档。使用 RC4 40 位加密时，此选项被忽略，只要设置了 Printing，就允许高分辨率打印。 |
| AllowAll | `FFFF` | 允许对 PDF 文档的所有操作。 |

### 另请参阅

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


