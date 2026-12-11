---
title: "Classe DigitalSignature"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Classe Aspose.Diagram.DigitalSignatures.DigitalSignature. Firma nel file"
type: docs
url: /it/net/aspose.diagram.digitalsignatures/digitalsignature/
---
## DigitalSignature class

Firma nel file.

```csharp
public class DigitalSignature
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [DigitalSignature](digitalsignature/#constructor_1)(X509Certificate2, string, DateTime) | Costruttore di digitalSignature. Utilizza l'implementazione .Net. |
| [DigitalSignature](digitalsignature/#constructor)(byte[], string, string, DateTime) | Costruttore di digitalSignature. Utilizza l'implementazione Bouncy Castle. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Certificate](../../aspose.diagram.digitalsignatures/digitalsignature/certificate/) { get; set; } |  |
| [Comments](../../aspose.diagram.digitalsignatures/digitalsignature/comments/) { get; set; } | Lo scopo della firma. |
| [Id](../../aspose.diagram.digitalsignatures/digitalsignature/id/) { get; set; } | Specifica un GUID che può essere incrociato con il GUID della linea di firma memorizzata nel contenuto del documento. Il valore predefinito è Empty (tutti zero) Guid. |
| [Image](../../aspose.diagram.digitalsignatures/digitalsignature/image/) { get; set; } | Specifica un'immagine per la firma digitale. Il valore predefinito è null. |
| [IsValid](../../aspose.diagram.digitalsignatures/digitalsignature/isvalid/) { get; } | Se questa firma digitale è valida e il documento non è stato manomesso, questo valore sarà true. |
| [ProviderId](../../aspose.diagram.digitalsignatures/digitalsignature/providerid/) { get; set; } | Specifica l'ID classe del provider di firma. Il valore predefinito è Empty (tutti zero) Guid. |
| [SignTime](../../aspose.diagram.digitalsignatures/digitalsignature/signtime/) { get; set; } | Il momento in cui il documento è stato firmato. |
| [Text](../../aspose.diagram.digitalsignatures/digitalsignature/text/) { get; set; } | Specifica il testo della firma effettiva nella firma digitale. Il valore predefinito è Empty. |
| [XAdESType](../../aspose.diagram.digitalsignatures/digitalsignature/xadestype/) { get; set; } | Tipo XAdES. Il valore predefinito è None (XAdES è disattivato). |

### Vedi anche

* namespace [Aspose.Diagram.DigitalSignatures](../../aspose.diagram.digitalsignatures/)
* assembly [Aspose.Diagram](../../)


