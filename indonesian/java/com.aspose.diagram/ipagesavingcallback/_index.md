---
title: "IPageSavingCallback"
second_title: "Aspose.Diagram untuk Java API Reference"
description: "Mengontrol/menunjukkan kemajuan proses penyimpanan halaman."
type: docs
weight: 481
url: /id/java/com.aspose.diagram/ipagesavingcallback/
---
```
public interface IPageSavingCallback
```

Mengontrol/menunjukkan kemajuan proses penyimpanan halaman.
## Metode

| Metode | Deskripsi |
| --- | --- |
| [pageEndSaving(PageEndSavingArgs args)](#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-) | Kontrol/Indikasikan akhir halaman yang akan dikeluarkan. |
| [pageStartSaving(PageStartSavingArgs args)](#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-) | Kontrol/Indikasikan awal halaman yang akan dikeluarkan. |
### pageEndSaving(PageEndSavingArgs args) {#pageEndSaving-com.aspose.diagram.PageEndSavingArgs-}
```
public abstract void pageEndSaving(PageEndSavingArgs args)
```


Kontrol/Indikasikan akhir halaman yang akan dikeluarkan.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| args | [PageEndSavingArgs](../../com.aspose.diagram/pageendsavingargs) | Info untuk halaman mengakhiri proses penyimpanan. |

### pageStartSaving(PageStartSavingArgs args) {#pageStartSaving-com.aspose.diagram.PageStartSavingArgs-}
```
public abstract void pageStartSaving(PageStartSavingArgs args)
```


Kontrol/Indikasikan awal halaman yang akan dikeluarkan.

**Parameters:**
| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| args | [PageStartSavingArgs](../../com.aspose.diagram/pagestartsavingargs) | Info untuk halaman memulai proses penyimpanan. |

