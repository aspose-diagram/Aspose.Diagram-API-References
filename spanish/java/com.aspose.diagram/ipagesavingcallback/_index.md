---
title: "IPageSavingCallback"
second_title: "Aspose.Diagram para Java API Reference"
description: "Controlar/Indicar el progreso del proceso de guardado de la página."
type: docs
weight: 481
url: /es/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

Controlar/Indicar el progreso del proceso de guardado de la página.
## Métodos

| Método | Descripción |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | Control/Indica que una página termina para ser salida. |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | Control/Indica que una página comienza para ser salida. |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


Control/Indica que una página termina para ser salida.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | Información para una página finaliza el proceso de guardado. |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


Control/Indica que una página comienza para ser salida.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | Información para una página inicia el proceso de guardado. |

