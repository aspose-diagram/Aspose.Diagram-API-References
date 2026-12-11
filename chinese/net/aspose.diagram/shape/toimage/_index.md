---
title: "Shape.ToImage"
second_title: "Aspose.Diagram 适用于 .NET 的 API 参考"
description: "Shape method. 创建形状图像并将其保存到文件。文件名的扩展名决定图像的格式"
type: docs
url: /zh/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

创建形状图像并保存到文件。文件名的扩展名决定图像的格式。

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| imageFile | String | 图像文件的完整路径名称。 |
| 选项 | ImageSaveOptions | 附加图像创建选项 |

## 备注

图像的格式通过使用文件名的扩展名来指定。例如，如果您指定 "myfile.png"，则图像将以 PNG 格式保存。支持以下文件扩展名：.bmp、.gif、.png、.jpg、.jpeg、.tiff、.tif、.emf。

### 另请参阅

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

创建形状图像并以指定格式保存到流中。

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| Parameter | Type | 描述 |
| --- | --- | --- |
| 流 | 流 | 输出流。 |
| 选项 | ImageSaveOptions | 附加图像创建选项 |

### 另请参阅

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


