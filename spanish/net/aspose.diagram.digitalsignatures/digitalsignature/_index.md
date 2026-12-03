---
title: "Clase DigitalSignature"
second_title: "Referencia de API de Aspose.Diagram para .NET"
description: "Clase Aspose.Diagram.DigitalSignatures.DigitalSignature. Firma en el archivo"
type: docs
url: /es/net/aspose.diagram.digitalsignatures/digitalsignature/
---
## DigitalSignature class

Firma en el archivo.

```csharp
public class DigitalSignature
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [DigitalSignature](digitalsignature/#constructor_1)(X509Certificate2, string, DateTime) | Constructor de digitalSignature. Utiliza la implementación .Net. |
| [DigitalSignature](digitalsignature/#constructor)(byte[], string, string, DateTime) | Constructor de digitalSignature. Utiliza la implementación Bouncy Castle. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Certificate](../../aspose.diagram.digitalsignatures/digitalsignature/certificate/) { get; set; } |  |
| [Comments](../../aspose.diagram.digitalsignatures/digitalsignature/comments/) { get; set; } | El propósito de la firma. |
| [Id](../../aspose.diagram.digitalsignatures/digitalsignature/id/) { get; set; } | Especifica un GUID que puede cruzarse con el GUID de la línea de firma almacenada en el contenido del documento. El valor predeterminado es Empty (todos ceros) Guid. |
| [Image](../../aspose.diagram.digitalsignatures/digitalsignature/image/) { get; set; } | Especifica una imagen para la firma digital. El valor predeterminado es null. |
| [IsValid](../../aspose.diagram.digitalsignatures/digitalsignature/isvalid/) { get; } | Si esta firma digital es válida y el documento no ha sido manipulado, este valor será true. |
| [ProviderId](../../aspose.diagram.digitalsignatures/digitalsignature/providerid/) { get; set; } | Especifica el ID de clase del proveedor de firma. El valor predeterminado es Empty (todos ceros) Guid. |
| [SignTime](../../aspose.diagram.digitalsignatures/digitalsignature/signtime/) { get; set; } | La hora en que el documento fue firmado. |
| [Text](../../aspose.diagram.digitalsignatures/digitalsignature/text/) { get; set; } | Especifica el texto de la firma real en la firma digital. El valor predeterminado es Empty. |
| [XAdESType](../../aspose.diagram.digitalsignatures/digitalsignature/xadestype/) { get; set; } | Tipo XAdES. El valor predeterminado es None (XAdES está desactivado). |

### Ver también

* namespace [Aspose.Diagram.DigitalSignatures](../../aspose.diagram.digitalsignatures/)
* assembly [Aspose.Diagram](../../)


