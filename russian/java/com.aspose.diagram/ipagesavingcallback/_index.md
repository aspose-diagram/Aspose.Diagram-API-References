---
title: "IPageSavingCallback"
second_title: "Aspose.Diagram for Java API Reference"
description: "Контролировать/отображать прогресс процесса сохранения страницы."
type: docs
weight: 481
url: /ru/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

Контролировать/отображать прогресс процесса сохранения страницы.
## Методы

| Метод | Описание |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | Управление/Указывает, что страница заканчивается для вывода. |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | Управление/Указывает, что страница начинается для вывода. |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


Управление/Указывает, что страница заканчивается для вывода.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | Информация о странице завершает процесс сохранения. |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


Управление/Указывает, что страница начинается для вывода.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | Информация о странице начинает процесс сохранения. |

