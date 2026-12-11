---
title: "Kelas IssueTarget"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Kelas Aspose.Diagram.IssueTarget. Bergantung pada target dari masalah validasi induk, menentukan baik halaman saja atau baik halaman maupun bentuk yang terkait dengan masalah validasi induk. Jika target dari masalah validasi induk adalah dokumen, IssueTarget tidak menentukan halaman maupun bentuk."
type: docs
url: /id/net/aspose.diagram/issuetarget/
---
## IssueTarget class

Bergantung pada target masalah validasi induk, menentukan baik halaman, atau baik halaman maupun shape, yang terkait dengan masalah validasi induk. Jika target masalah validasi induk adalah dokumen, IssueTarget tidak menentukan halaman maupun shape.

```csharp
public class IssueTarget
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [IssueTarget](issuetarget/)(long, long) | Konstruktor. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [PageId](../../aspose.diagram/issuetarget/pageid/) { get; set; } | Menentukan pengidentifikasi unik halaman yang terkait dengan masalah validasi induk. Jika targetnya adalah dokumen, nilai PageID dapat menjadi 0xFFFFFFFF. |
| [ShapeId](../../aspose.diagram/issuetarget/shapeid/) { get; set; } | Menentukan pengidentifikasi unik bentuk yang terkait dengan masalah validasi induk. Jika targetnya adalah dokumen atau halaman, nilai ShapeID dapat menjadi 0xFFFFFFFF. |

### Lihat Juga

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


