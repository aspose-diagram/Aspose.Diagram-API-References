---
title: "Klass DigitalSignature"
second_title: "Aspose.Diagram för .NET API‑referens"
description: "Aspose.Diagram.DigitalSignatures.DigitalSignature-klass. Signatur i fil"
type: docs
url: /sv/net/aspose.diagram.digitalsignatures/digitalsignature/
---
## DigitalSignature class

Signatur i filen.

```csharp
public class DigitalSignature
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [DigitalSignature](digitalsignature/#constructor_1)(X509Certificate2, string, DateTime) | Konstruktor för digitalSignature. Använder .Net-implementation. |
| [DigitalSignature](digitalsignature/#constructor)(byte[], string, string, DateTime) | Konstruktor för digitalSignature. Använder Bouncy Castle-implementation. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Certificate](../../aspose.diagram.digitalsignatures/digitalsignature/certificate/) { get; set; } |  |
| [Comments](../../aspose.diagram.digitalsignatures/digitalsignature/comments/) { get; set; } | Syftet med signaturen. |
| [Id](../../aspose.diagram.digitalsignatures/digitalsignature/id/) { get; set; } | Anger en GUID som kan korsrefereras med GUID för signaturlinjen som lagras i dokumentets innehåll. Standardvärdet är Tom (alla nollor) Guid. |
| [Image](../../aspose.diagram.digitalsignatures/digitalsignature/image/) { get; set; } | Anger en bild för den digitala signaturen. Standardvärdet är null. |
| [IsValid](../../aspose.diagram.digitalsignatures/digitalsignature/isvalid/) { get; } | Om denna digitala signatur är giltig och dokumentet inte har manipulerats, kommer detta värde att vara sant. |
| [ProviderId](../../aspose.diagram.digitalsignatures/digitalsignature/providerid/) { get; set; } | Anger klass-ID för signaturleverantören. Standardvärdet är Tom (alla nollor) Guid. |
| [SignTime](../../aspose.diagram.digitalsignatures/digitalsignature/signtime/) { get; set; } | Tidpunkten då dokumentet signerades. |
| [Text](../../aspose.diagram.digitalsignatures/digitalsignature/text/) { get; set; } | Anger texten för den faktiska signaturen i den digitala signaturen. Standardvärdet är Tom. |
| [XAdESType](../../aspose.diagram.digitalsignatures/digitalsignature/xadestype/) { get; set; } | XAdES-typ. Standardvärdet är Ingen (XAdES är avstängt). |

### Se även

* namespace [Aspose.Diagram.DigitalSignatures](../../aspose.diagram.digitalsignatures/)
* assembly [Aspose.Diagram](../../)


