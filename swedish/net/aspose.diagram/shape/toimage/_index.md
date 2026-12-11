---
title: "Shape.ToImage"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Shape metod. Skapar shape-bilden och sparar den till en fil. Filändelsen på filnamnet bestämmer bildens format"
type: docs
url: /sv/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

Skapar formens bild och sparar den till en fil. Filnamnets filändelse bestämmer bildformatet.

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| imageFile | Sträng | Bildfilens namn med fullständig sökväg. |
| alternativ | ImageSaveOptions | Ytterligare alternativ för bildskapande |

## Anmärkningar

Bildformatet anges genom att använda filnamnstillägget. Till exempel, om du anger "myfile.png", sparas bilden i PNG-format. Följande filändelser känns igen: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

### Se även

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

Skapar formens bild och sparar den till en ström i angivet format.

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| ström | Ström | Utdatastreamen. |
| alternativ | ImageSaveOptions | Ytterligare alternativ för bildskapande |

### Se även

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


