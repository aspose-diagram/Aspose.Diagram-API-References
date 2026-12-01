---
title: "Enum PdfPermissions"
second_title: "Riferimento API di Aspose.Diagram per .NET"
description: "Enum Aspose.Diagram.Saving.PdfPermissions. Specifica i permessi utente per il documento PDF"
type: docs
url: /it/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

Specifica i permessi dell'utente per il documento PDF.

```csharp
[Flags]
public enum PdfPermissions
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| DisallowAll | `0` | Non consente alcuna operazione sul documento PDF. Questo è il valore predefinito. |
| Printing | `4` | Consente la stampa del documento. |
| ModifyContents | `8` | Consente la modifica del contenuto del documento. |
| ContentCopy | `10` | Consente la copia o l'estrazione di testo e grafica dal documento, inclusa l'estrazione per scopi di accessibilità. |
| ModifyAnnotations | `20` | Consente l'aggiunta o la modifica di annotazioni di testo. Quando si utilizza la crittografia RC4 a 40 bit, questa opzione consente anche la compilazione dei campi del modulo. |
| FillIn | `100` | Consente la compilazione dei moduli e la firma del documento. Quando si utilizza la crittografia RC4 a 40 bit, questa opzione è ignorata e la compilazione del modulo è consentita ogni volta che ModifyAnnotations è impostato. |
| ContentCopyForAccessibility | `200` | Consente l'estrazione di testo e grafica a supporto dell'accessibilità per utenti disabili o per altri scopi. Quando si utilizza la crittografia RC4 a 40 bit, questa opzione è ignorata e l'accessibilità è consentita ogni volta che ContentCopy è impostato. |
| DocumentAssembly | `400` | Consente l'assemblaggio del documento: inserimento, rotazione o eliminazione di pagine e creazione di elementi di navigazione come segnalibri o miniature. Quando si utilizza la crittografia RC4 a 40 bit, questa opzione è ignorata e l'assemblaggio del documento è consentito quando ModifyContents è impostato. |
| HighResolutionPrinting | `804` | Consente la stampa del documento alla massima risoluzione possibile. Quando si utilizza la crittografia RC4 a 40 bit, questa opzione è ignorata e la stampa ad alta risoluzione è consentita quando Printing è impostato. |
| AllowAll | `FFFF` | Consente tutte le operazioni sul documento PDF. |

### Vedi anche

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


