---
title: "IPageSavingCallback"
second_title: "Aspose.Diagram for Java API-Referenz"
description: "Steuert/zeigt den Fortschritt des Seiten‑Speichervorgangs an."
type: docs
weight: 481
url: /de/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

Steuert/zeigt den Fortschritt des Seiten‑Speichervorgangs an.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | Steuerung/Anzeige, dass eine Seite beendet wird, um ausgegeben zu werden. |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | Steuerung/Anzeige, dass eine Seite beginnt, ausgegeben zu werden. |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


Steuerung/Anzeige, dass eine Seite beendet wird, um ausgegeben zu werden.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | Informationen für eine Seite beenden den Speicherprozess. |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


Steuerung/Anzeige, dass eine Seite beginnt, ausgegeben zu werden.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | Informationen für den Beginn des Speicherprozesses einer Seite. |

