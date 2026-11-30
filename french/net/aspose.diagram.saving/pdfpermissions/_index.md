---
title: "Enum PdfPermissions"
second_title: "Référence de l'API Aspose.Diagram pour .NET"
description: "Enum Aspose.Diagram.Saving.PdfPermissions. Spécifie les autorisations utilisateur pour le document PDF"
type: docs
url: /fr/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

Spécifie les autorisations utilisateur pour le document PDF.

```csharp
[Flags]
public enum PdfPermissions
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| DisallowAll | `0` | Interdit toutes les opérations sur le document PDF. C'est la valeur par défaut. |
| Printing | `4` | Autorise l'impression du document. |
| ModifyContents | `8` | Autorise la modification du contenu du document. |
| ContentCopy | `10` | Autorise la copie ou l'extraction du texte et des graphiques du document, y compris l'extraction à des fins d'accessibilité. |
| ModifyAnnotations | `20` | Autorise l'ajout ou la modification d'annotations de texte. Lors de l'utilisation du chiffrement RC4 40 bits, cette option permet également de remplir les champs de formulaire. |
| FillIn | `100` | Autorise le remplissage des formulaires et la signature du document. Lors de l'utilisation du chiffrement RC4 40 bits, cette option est ignorée et le remplissage du formulaire est autorisé chaque fois que ModifyAnnotations est défini. |
| ContentCopyForAccessibility | `200` | Autorise l'extraction de texte et de graphiques pour soutenir l'accessibilité des utilisateurs handicapés ou à d'autres fins. Lors de l'utilisation du chiffrement RC4 40 bits, cette option est ignorée et l'accessibilité est autorisée chaque fois que ContentCopy est défini. |
| DocumentAssembly | `400` | Autorise l'assemblage du document : insertion, rotation ou suppression de pages et création d'éléments de navigation tels que des signets ou des miniatures. Lors de l'utilisation du chiffrement RC4 40 bits, cette option est ignorée et l'assemblage du document est autorisé lorsque ModifyContents est défini. |
| HighResolutionPrinting | `804` | Autorise l'impression du document à la résolution la plus élevée possible. Lors de l'utilisation du chiffrement RC4 40 bits, cette option est ignorée et l'impression haute résolution est autorisée lorsque Printing est défini. |
| AllowAll | `FFFF` | Autorise toutes les opérations sur le document PDF. |

### Voir aussi

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


