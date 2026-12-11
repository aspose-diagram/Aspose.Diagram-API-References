---
title: "IPageSavingCallback"
second_title: "Aspose.Diagram per Java Riferimento API"
description: "Controlla/Indica l'avanzamento del processo di salvataggio della pagina."
type: docs
weight: 481
url: /it/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

Controlla/Indica l'avanzamento del processo di salvataggio della pagina.
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | Controlla/Indica la fine di una pagina da esportare. |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | Controlla/Indica l'inizio di una pagina da esportare. |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


Controlla/Indica la fine di una pagina da esportare.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | Informazioni per una pagina terminano il processo di salvataggio. |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


Controlla/Indica l'inizio di una pagina da esportare.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | Informazioni per una pagina avviano il processo di salvataggio. |

