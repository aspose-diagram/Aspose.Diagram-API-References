---
title: "Classe DigitalSignature"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Aspose.Diagram.DigitalSignatures.DigitalSignature class. Signature dans le fichier"
type: docs
url: /fr/net/aspose.diagram.digitalsignatures/digitalsignature/
---
## DigitalSignature class

Signature dans le fichier.

```csharp
public class DigitalSignature
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [DigitalSignature](digitalsignature/#constructor_1)(X509Certificate2, string, DateTime) | Constructeur de digitalSignature. Utilise l'implémentation .Net. |
| [DigitalSignature](digitalsignature/#constructor)(byte[], string, string, DateTime) | Constructeur de digitalSignature. Utilise l'implémentation Bouncy Castle. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Certificate](../../aspose.diagram.digitalsignatures/digitalsignature/certificate/) { get; set; } |  |
| [Comments](../../aspose.diagram.digitalsignatures/digitalsignature/comments/) { get; set; } | Le but de la signature. |
| [Id](../../aspose.diagram.digitalsignatures/digitalsignature/id/) { get; set; } | Spécifie un GUID qui peut être référencé avec le GUID de la ligne de signature stockée dans le contenu du document. La valeur par défaut est Empty (tous les zéros) Guid. |
| [Image](../../aspose.diagram.digitalsignatures/digitalsignature/image/) { get; set; } | Spécifie une image pour la signature numérique. La valeur par défaut est null. |
| [IsValid](../../aspose.diagram.digitalsignatures/digitalsignature/isvalid/) { get; } | Si cette signature numérique est valide et que le document n'a pas été altéré, cette valeur sera vraie. |
| [ProviderId](../../aspose.diagram.digitalsignatures/digitalsignature/providerid/) { get; set; } | Spécifie l'ID de classe du fournisseur de signature. La valeur par défaut est Empty (tous les zéros) Guid. |
| [SignTime](../../aspose.diagram.digitalsignatures/digitalsignature/signtime/) { get; set; } | L'heure à laquelle le document a été signé. |
| [Text](../../aspose.diagram.digitalsignatures/digitalsignature/text/) { get; set; } | Spécifie le texte de la signature réelle dans la signature numérique. La valeur par défaut est Empty. |
| [XAdESType](../../aspose.diagram.digitalsignatures/digitalsignature/xadestype/) { get; set; } | Type XAdES. La valeur par défaut est None (XAdES est désactivé). |

### Voir aussi

* namespace [Aspose.Diagram.DigitalSignatures](../../aspose.diagram.digitalsignatures/)
* assembly [Aspose.Diagram](../../)


