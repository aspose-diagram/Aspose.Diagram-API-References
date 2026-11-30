---
title: "Shape.ToImage"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Méthode Shape. Crée l'image de la forme et l'enregistre dans un fichier. L'extension du nom de fichier détermine le format de l'image"
type: docs
url: /fr/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

Crée l'image de la forme et l'enregistre dans un fichier. L'extension du nom de fichier détermine le format de l'image.

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| imageFile | Chaîne | Le nom du fichier image avec le chemin complet. |
| options | ImageSaveOptions | Options supplémentaires de création d'image |

## Remarques

Le format de l'image est spécifié en utilisant l'extension du nom de fichier. Par exemple, si vous spécifiez "myfile.png", l'image sera enregistrée au format PNG. Les extensions de fichier suivantes sont reconnues : .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

### Voir aussi

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

Crée l'image de la forme et l'enregistre dans un flux au format spécifié.

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| flux | Flux | Le flux de sortie. |
| options | ImageSaveOptions | Options supplémentaires de création d'image |

### Voir aussi

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


