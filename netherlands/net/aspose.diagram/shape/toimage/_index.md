---
title: "Shape.ToImage"
second_title: "Aspose.Diagram voor .NET API-referentie"
description: "Shape-methode. Maakt de vormafbeelding en slaat deze op in een bestand. De extensie van de bestandsnaam bepaalt het formaat van de afbeelding"
type: docs
url: /nl/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

Maakt de afbeelding van de vorm en slaat deze op in een bestand. De extensie van de bestandsnaam bepaalt het formaat van de afbeelding.

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| afbeeldingsbestand | String | De bestandsnaam van de afbeelding met volledig pad. |
| opties | ImageSaveOptions | Aanvullende opties voor het maken van afbeeldingen |

## Opmerkingen

Het formaat van de afbeelding wordt gespecificeerd door de extensie van de bestandsnaam te gebruiken. Bijvoorbeeld, als u "myfile.png" opgeeft, wordt de afbeelding opgeslagen in het PNG-formaat. De volgende bestandsextensies worden herkend: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

### Zie ook

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

Maakt de afbeelding van de vorm en slaat deze op in een stream in het opgegeven formaat.

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stroom | Stroom | De uitvoerstroom. |
| opties | ImageSaveOptions | Aanvullende opties voor het maken van afbeeldingen |

### Zie ook

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


