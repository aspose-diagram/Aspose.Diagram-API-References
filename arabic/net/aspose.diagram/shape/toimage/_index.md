---
title: "Shape.ToImage"
second_title: "Aspose.Diagram لـ .NET مرجع API"
description: "طريقة Shape. تنشئ صورة الشكل وتحفظها في ملف. امتداد اسم الملف يحدد تنسيق الصورة"
type: docs
url: /ar/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

تنشئ صورة الشكل وتحفظها في ملف. امتداد اسم الملف يحدد تنسيق الصورة.

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| imageFile | String | اسم ملف الصورة مع المسار الكامل. |
| خيارات | ImageSaveOptions | خيارات إضافية لإنشاء الصورة |

## ملاحظات

يتم تحديد تنسيق الصورة باستخدام امتداد اسم الملف. على سبيل المثال، إذا قمت بتحديد "myfile.png"، فسيتم حفظ الصورة بتنسيق PNG. يتم التعرف على امتدادات الملفات التالية: .bmp، .gif، .png، .jpg، .jpeg، .tiff، .tif، .emf.

### انظر أيضًا

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

ينشئ صورة الشكل ويحفظها في تدفق بالتنسيق المحدد.

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| تدفق | Stream | تدفق الإخراج. |
| خيارات | ImageSaveOptions | خيارات إضافية لإنشاء الصورة |

### انظر أيضًا

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


