---
title: "Enum InterpolationMode"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Enum Aspose.Diagram.Saving.InterpolationMode. Enumerasi InterpolationMode menentukan algoritma yang digunakan saat gambar diubah skala atau diputar."
type: docs
url: /id/net/aspose.diagram.saving/interpolationmode/
---
## InterpolationMode enumeration

Enumerasi InterpolationMode menentukan algoritma yang digunakan ketika gambar diskalakan atau diputar.

```csharp
public enum InterpolationMode
```

### Nilai

| Nama | Nilai | Deskripsi |
| --- | --- | --- |
| Invalid | `-1` | Setara dengan elemen Invalid dari enumerasi QualityMode. |
| Default | `0` | Menentukan mode default. |
| Low | `1` | Menentukan interpolasi kualitas rendah. |
| High | `2` | Menentukan interpolasi kualitas tinggi. |
| Bilinear | `3` | Menentukan interpolasi bilinear. Tidak ada pra‑filter yang dilakukan. Mode ini tidak cocok untuk memperkecil gambar di bawah 50 persen dari ukuran aslinya. |
| Bicubic | `4` | Menentukan interpolasi bikubik. Tidak ada pra‑filter yang dilakukan. Mode ini tidak cocok untuk memperkecil gambar di bawah 25 persen dari ukuran aslinya. |
| NearestNeighbor | `5` | Menentukan interpolasi tetangga terdekat. |
| HighQualityBilinear | `6` | Menentukan interpolasi bilinear berkualitas tinggi. Pra‑filter dilakukan untuk memastikan pengecilan berkualitas tinggi. |
| HighQualityBicubic | `7` | Menentukan interpolasi bikubik berkualitas tinggi. Pra‑filter dilakukan untuk memastikan pengecilan berkualitas tinggi. Mode ini menghasilkan gambar tertransformasi dengan kualitas tertinggi. |

### Lihat Juga

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


