---
title: "Shape.ToImage"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Shape メソッド。シェイプ画像を作成し、ファイルに保存します。ファイル名の拡張子が画像の形式を決定します"
type: docs
url: /ja/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

シェイプの画像を作成し、ファイルに保存します。ファイル名の拡張子が画像の形式を決定します。

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| imageFile | String | 完全パスを含む画像ファイル名です。 |
| オプション | ImageSaveOptions | 追加の画像作成オプション |

## 備考

画像の形式はファイル名の拡張子で指定します。たとえば \"myfile.png\" と指定すると、画像は PNG 形式で保存されます。認識されるファイル拡張子は次のとおりです: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf。

### 関連項目

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

シェイプの画像を作成し、指定された形式でストリームに保存します。

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| ストリーム | ストリーム | 出力ストリームです。 |
| オプション | ImageSaveOptions | 追加の画像作成オプション |

### 関連項目

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


