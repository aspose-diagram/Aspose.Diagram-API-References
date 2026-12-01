---
title: "Shape.GluedShapes"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Metode Shape. Mengembalikan array yang berisi pengidentifikasi shape yang ditempelkan pada sebuah shape"
type: docs
url: /id/net/aspose.diagram/shape/gluedshapes/
---
## Shape.GluedShapes method

Mengembalikan array yang berisi pengidentifikasi bentuk yang ditempelkan pada sebuah bentuk.

```csharp
public long[] GluedShapes(GluedShapesFlags flag, string categoryFilter, Shape otherShape)
```

| Parameter | Type | Deskripsi |
| --- | --- | --- |
| flag | GluedShapesFlags | Dimensionalitas dan arah titik koneksi shape yang akan dikembalikan. Lihat Remarks untuk nilai yang mungkin[`GluedShapesFlags`](../../gluedshapesflags/). |
| categoryFilter | String | Menyaring array ID shape yang dikembalikan dengan membatasi ke ID shape yang cocok dengan categoryString yang ditentukan. |
| otherShape | Shape | Opsional: shape tambahan yang juga harus ditempelkan oleh shape yang dikembalikan, dapat berupa [`Shape`](../) atau null. |

### Nilai Kembalian

IDs arrayInt64.

### Lihat Juga

* enum [GluedShapesFlags](../../gluedshapesflags/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


