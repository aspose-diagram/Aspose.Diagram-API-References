---
title: "画像"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "ビットマップのガンマ、明るさ、コントラスト、ぼかし、シャープ、ノイズ除去、透明度の値が含まれています。"
type: docs
weight: 206
url: /ja/java/com.aspose.diagram/image/
---

**Inheritance:**
java.lang.Object
```
public class Image
```

ビットマップのガンマ、明るさ、コントラスト、ぼかし、シャープ、ノイズ除去、透明度の値を含みます。
## メソッド

| メソッド | 説明 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBlur()](#getBlur--) | ビットマップ画像をぼかすまたは柔らかくします。 |
| [getBrightness()](#getBrightness--) | ビットマップ画像の明るさを調整します。 |
| [getClass()](#getClass--) |  |
| [getContrast()](#getContrast--) | ビットマップ画像のコントラストを指定します。 |
| [getDel()](#getDel--) | 要素がローカルで削除されたかどうかを示すフラグ。 |
| [getDenoise()](#getDenoise--) | ビットマップ画像からノイズ（色レベルがランダムに分布したピクセル）を除去します。 |
| [getGamma()](#getGamma--) | モニターやスキャナーなど、特定の出力デバイス向けに画像の強度を調整または補正します。 |
| [getSharpen()](#getSharpen--) | ビットマップ画像をシャープにする量を指定します。 |
| [getTransparency()](#getTransparency--) | レイヤーの色の透明度レベルを指定します。0（不透明）から1（完全に透明）までです。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | このプロパティの説明については、[getDel()](../../com.aspose.diagram/image\#getDel--) を参照してください。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getBlur() {#getBlur--}
```
public DoubleValue getBlur()
```


ビットマップ画像をぼかすまたは柔らかくします。Blur 要素は 0 から 1 の値を含み、デフォルト値は 0 です。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getBrightness() {#getBrightness--}
```
public DoubleValue getBrightness()
```


ビットマップ画像の明るさを調整します。Brightness 要素は 0 から 1 の値を含み、デフォルト値は 0.5 です。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getContrast() {#getContrast--}
```
public DoubleValue getContrast()
```


ビットマップ画像のコントラストを指定します。Contrast 要素は 0 から 1 の値を含みます。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getDel() {#getDel--}
```
public int getDel()
```


要素がローカルで削除されたかどうかを示すフラグ。値が 1 の場合、要素がローカルで削除されたことを示します。

**Returns:**
int
### getDenoise() {#getDenoise--}
```
public DoubleValue getDenoise()
```


ビットマップ画像からノイズ（色レベルがランダムに分布したピクセル）を除去します。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getGamma() {#getGamma--}
```
public DoubleValue getGamma()
```


モニターやスキャナーなど、特定の出力デバイス向けに画像の強度を調整または補正します。デフォルト値は 1（補正なし）です。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getSharpen() {#getSharpen--}
```
public DoubleValue getSharpen()
```


ビットマップ画像をシャープ化する量を指定します。画像をシャープ化すると、隣接するピクセルのコントラストを高めて焦点が合います。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### getTransparency() {#getTransparency--}
```
public DoubleValue getTransparency()
```


レイヤーの色の透明度レベルを指定します。0（不透明）から1（完全に透明）までです。

**Returns:**
[DoubleValue](../../com.aspose.diagram/doublevalue)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


このプロパティの説明については、[getDel()](../../com.aspose.diagram/image\#getDel--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

