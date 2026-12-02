---
title: "Shape.ToImage"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Shape 메서드. 모양 이미지를 생성하고 파일에 저장합니다. 파일 이름의 확장자가 이미지 형식을 결정합니다."
type: docs
url: /ko/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

도형 이미지를 생성하고 파일에 저장합니다. 파일 이름의 확장자가 이미지 형식을 결정합니다.

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| imageFile | 문자열 | 전체 경로를 포함한 이미지 파일 이름입니다. |
| 옵션 | ImageSaveOptions | 추가 이미지 생성 옵션 |

## 비고

이미지 형식은 파일 이름의 확장자를 사용하여 지정합니다. 예를 들어 "myfile.png"를 지정하면 이미지가 PNG 형식으로 저장됩니다. 다음 파일 확장자를 인식합니다: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

### 또 보기

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

도형 이미지를 생성하고 지정된 형식으로 스트림에 저장합니다.

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 스트림 | 스트림 | 출력 스트림입니다. |
| 옵션 | ImageSaveOptions | 추가 이미지 생성 옵션 |

### 또 보기

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


