---
title: "Shape.ToImage"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Metodo Shape. Crea l'immagine della forma e la salva in un file. L'estensione del nome file determina il formato dell'immagine"
type: docs
url: /it/net/aspose.diagram/shape/toimage/
---
## ToImage(string, ImageSaveOptions) {#toimage_1}

Crea l'immagine della forma e la salva in un file. L'estensione del nome file determina il formato dell'immagine.

```csharp
public void ToImage(string imageFile, ImageSaveOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| imageFile | String | Il nome del file immagine con percorso completo. |
| opzioni | ImageSaveOptions | Opzioni aggiuntive per la creazione dell'immagine |

## Osservazioni

Il formato dell'immagine è specificato utilizzando l'estensione del nome file. Ad esempio, se si specifica "myfile.png", l'immagine verrà salvata nel formato PNG. Sono riconosciute le seguenti estensioni di file: .bmp, .gif, .png, .jpg, .jpeg, .tiff, .tif, .emf.

### Vedi anche

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)

---

## ToImage(Stream, ImageSaveOptions) {#toimage}

Crea l'immagine della forma e la salva in uno stream nel formato specificato.

```csharp
public void ToImage(Stream stream, ImageSaveOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| flusso | Flusso | Il flusso di output. |
| opzioni | ImageSaveOptions | Opzioni aggiuntive per la creazione dell'immagine |

### Vedi anche

* class [ImageSaveOptions](../../../aspose.diagram.saving/imagesaveoptions/)
* class [Shape](../)
* namespace [Aspose.Diagram](../../shape/)
* assembly [Aspose.Diagram](../../../)


