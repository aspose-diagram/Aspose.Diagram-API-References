---
title: "Klasse DigitalSignature"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.DigitalSignatures.DigitalSignature Klasse. Signatur in Datei"
type: docs
url: /de/net/aspose.diagram.digitalsignatures/digitalsignature/
---
## DigitalSignature class

Signatur in der Datei.

```csharp
public class DigitalSignature
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [DigitalSignature](digitalsignature/#constructor_1)(X509Certificate2, string, DateTime) | Konstruktor von digitalSignature. Verwendet .Net-Implementierung. |
| [DigitalSignature](digitalsignature/#constructor)(byte[], string, string, DateTime) | Konstruktor von digitalSignature. Verwendet Bouncy Castle-Implementierung. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Certificate](../../aspose.diagram.digitalsignatures/digitalsignature/certificate/) { get; set; } |  |
| [Comments](../../aspose.diagram.digitalsignatures/digitalsignature/comments/) { get; set; } | Der Zweck der Signatur. |
| [Id](../../aspose.diagram.digitalsignatures/digitalsignature/id/) { get; set; } | Gibt eine GUID an, die mit der GUID der Signaturzeile, die im Dokumentinhalt gespeichert ist, abgeglichen werden kann. Standardwert ist Empty (alle Nullen) Guid. |
| [Image](../../aspose.diagram.digitalsignatures/digitalsignature/image/) { get; set; } | Gibt ein Bild für die digitale Signatur an. Standardwert ist null. |
| [IsValid](../../aspose.diagram.digitalsignatures/digitalsignature/isvalid/) { get; } | Wenn diese digitale Signatur gültig ist und das Dokument nicht manipuliert wurde, ist dieser Wert true. |
| [ProviderId](../../aspose.diagram.digitalsignatures/digitalsignature/providerid/) { get; set; } | Gibt die Klassen-ID des Signatur‑Providers an. Standardwert ist Empty (alle Nullen) Guid. |
| [SignTime](../../aspose.diagram.digitalsignatures/digitalsignature/signtime/) { get; set; } | Der Zeitpunkt, zu dem das Dokument signiert wurde. |
| [Text](../../aspose.diagram.digitalsignatures/digitalsignature/text/) { get; set; } | Gibt den Text der tatsächlichen Signatur in der digitalen Signatur an. Standardwert ist Empty. |
| [XAdESType](../../aspose.diagram.digitalsignatures/digitalsignature/xadestype/) { get; set; } | XAdES-Typ. Standardwert ist None (XAdES ist aus). |

### Siehe auch

* namespace [Aspose.Diagram.DigitalSignatures](../../aspose.diagram.digitalsignatures/)
* assembly [Aspose.Diagram](../../)


