---
title: "IPageSavingCallback"
second_title: "Référence API d'Aspose.Diagram pour Java"
description: "Contrôler/Indiquer la progression du processus d'enregistrement de la page."
type: docs
weight: 481
url: /fr/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

Contrôler/Indiquer la progression du processus d'enregistrement de la page.
## Méthodes

| Méthode | Description |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | Contrôle/Indique la fin d'une page à exporter. |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | Contrôle/Indique le début d'une page à exporter. |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


Contrôle/Indique la fin d'une page à exporter.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | Informations pour une page terminant le processus d’enregistrement. |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


Contrôle/Indique le début d'une page à exporter.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | Informations pour le démarrage du processus d’enregistrement d’une page. |

