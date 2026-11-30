---
title: "Enum PdfPermissions"
second_title: "Aspose.Diagram für .NET API-Referenz"
description: "Aspose.Diagram.Saving.PdfPermissions‑Enum. Gibt die Benutzerberechtigungen für das PDF‑Dokument an"
type: docs
url: /de/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

Gibt die Benutzerberechtigungen für das PDF‑Dokument an.

```csharp
[Flags]
public enum PdfPermissions
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| DisallowAll | `0` | Verwehrt alle Vorgänge am PDF‑Dokument. Dies ist der Standardwert. |
| Printing | `4` | Ermöglicht das Drucken des Dokuments. |
| ModifyContents | `8` | Ermöglicht das Ändern des Inhalts des Dokuments. |
| ContentCopy | `10` | Ermöglicht das Kopieren oder anderweitige Extrahieren von Text und Grafiken aus dem Dokument, einschließlich der Extraktion für Barrierefreiheitszwecke. |
| ModifyAnnotations | `20` | Ermöglicht das Hinzufügen oder Ändern von Textanmerkungen. Bei Verwendung von RC4‑40‑Bit‑Verschlüsselung erlaubt diese Option zudem das Ausfüllen von Formularfeldern. |
| FillIn | `100` | Ermöglicht das Ausfüllen von Formularen und das Signieren des Dokuments. Bei Verwendung von RC4‑40‑Bit‑Verschlüsselung wird diese Option ignoriert und das Ausfüllen von Formularen ist immer erlaubt, wenn ModifyAnnotations gesetzt ist. |
| ContentCopyForAccessibility | `200` | Ermöglicht das Extrahieren von Text und Grafiken zur Unterstützung der Barrierefreiheit für Nutzer mit Behinderungen oder zu anderen Zwecken. Bei Verwendung von RC4‑40‑Bit‑Verschlüsselung wird diese Option ignoriert und die Barrierefreiheit ist immer erlaubt, wenn ContentCopy gesetzt ist. |
| DocumentAssembly | `400` | Ermöglicht das Zusammenstellen des Dokuments: Einfügen, Drehen oder Löschen von Seiten sowie das Erstellen von Navigationselementen wie Lesezeichen oder Miniaturbildern. Bei Verwendung von RC4‑40‑Bit‑Verschlüsselung wird diese Option ignoriert und das Zusammenstellen des Dokuments ist erlaubt, wenn ModifyContents gesetzt ist. |
| HighResolutionPrinting | `804` | Ermöglicht das Drucken des Dokuments in höchstmöglicher Auflösung. Bei Verwendung von RC4‑40‑Bit‑Verschlüsselung wird diese Option ignoriert und das Drucken in hoher Auflösung ist erlaubt, wenn Printing gesetzt ist. |
| AllowAll | `FFFF` | Ermöglicht alle Vorgänge am PDF‑Dokument. |

### Siehe auch

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


