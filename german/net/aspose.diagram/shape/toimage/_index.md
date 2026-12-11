---
title: "Shape.ToImage"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Shape-Methode. Erstellt das Form-Bild und speichert es in einer Datei. Die Dateierweiterung bestimmt das Bildformat"
type: docs
url: /de/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

Erstellt das Bild der Form und speichert es in einer Datei. Die Dateierweiterung bestimmt das Bildformat.

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Bilddatei | String | Der Bilddateiname mit vollständigem Pfad. |
| Optionen | ImageSaveOptions | Zusätzliche Optionen zur Bildgenerierung |

## Hinweise

Das Format des Bildes wird durch die Dateierweiterung des Dateinamens festgelegt. Zum Beispiel, wenn Sie "myfile.png" angeben, wird das Bild im PNG-Format gespeichert. Die folgenden Dateierweiterungen werden erkannt: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

### Siehe auch

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

Erstellt das Bild der Form und speichert es in einen Stream im angegebenen Format.

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Stream | Stream | Der Ausgabestream. |
| Optionen | ImageSaveOptions | Zusätzliche Optionen zur Bildgenerierung |

### Siehe auch

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


