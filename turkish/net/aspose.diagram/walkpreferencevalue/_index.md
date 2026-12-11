---
title: "Enum WalkPreferenceValue"
second_title: "Aspose.Diagram .NET için API Referansı"
description: "Aspose.Diagram.WalkPreferenceValue enum. Şekil dinamik yapıştırma kullanılarak yapıştırıldığı şeklin yatay ya da dikey bağlantı noktasına hareket edip etmeyeceğini, şekil belirsiz bir konuma taşındığında belirtir."
type: docs
url: /tr/net/aspose.diagram/walkpreferencevalue/
---
## WalkPreferenceValue enumeration

Bir 1-D şeklin uç noktasının, şekil belirsiz bir konuma taşındığında dinamik yapıştırma kullanılarak yapıştığı şeklin yatay veya dikey bağlantı noktasına hareket edip etmeyeceğini belirtir.

```csharp
public enum WalkPreferenceValue
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| SideToSideConnections | `0` | Varsayılan. 1-D şeklinin her iki uç noktası da yatay bağlantı noktalarına hareket eder (yan-yana bağlantılar). |
| TopToSideOrBottomToSideConnections | `1` | 1-D şeklinin başlangıç noktası dikey bir bağlantı noktasına, bitiş noktası ise yatay bir bağlantı noktasına hareket eder (üstten yana veya alttan yana bağlantılar). |
| SideToTopOrSideToBottomConnections | `2` | 1-D şeklinin başlangıç noktası yatay bir bağlantı noktasına, bitiş noktası ise dikey bir bağlantı noktasına hareket eder (yanlardan üste veya yanlardan alta bağlantılar). |
| TopToBottomConnections | `3` | 1-D şeklinin her iki uç noktası da dikey bağlantı noktalarına hareket eder (üstten alta bağlantılar). |
| Undefined | `-2147483648` | Tanımsız. |

### Ayrıca Bakınız

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


