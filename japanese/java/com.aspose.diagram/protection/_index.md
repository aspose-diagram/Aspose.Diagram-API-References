---
title: "保護"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "ロックはシェイプへの偶発的な変更を防止するのに役立ちますが、他の状況で Microsoft Visio が値をリセットすることは防げません。"
type: docs
weight: 332
url: /ja/java/com.aspose.diagram/protection/
---

**Inheritance:**
java.lang.Object
```
public class Protection
```

ロック機能は形状への偶発的な変更を防止するのに役立ちますが、他の状況で Microsoft Visio が値をリセットすることは防げません。また、ShapeSheet ウィンドウで行われた変更からも保護されません。
## メソッド

| メソッド | 説明 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDel()](#getDel--) | 要素がローカルで削除されたかどうかを示すフラグ。 |
| [getLockAspect()](#getLockAspect--) | シェイプのアスペクト比がロックされているかどうかを指定します。 |
| [getLockBegin()](#getLockBegin--) | 1 次元シェイプの開始点が特定の位置にロックされているかどうかを指定します。 |
| [getLockCalcWH()](#getLockCalcWH--) | シェイプの選択矩形がロックされているかどうかを指定します。ロックされている場合、頂点が編集されたり Geom 要素の要素タイプが変更されたりしても再計算されません。 |
| [getLockCrop()](#getLockCrop--) | Microsoft Visio の Crop ツールで切り取られないように、外部オブジェクトがロックされているかどうかを指定します。 |
| [getLockCustProp()](#getLockCustProp--) | ユーザーインターフェイス (UI) の「Define Custom Properties」ダイアログ ボックスを使用して、ユーザーがカスタム プロパティを追加、削除、または変更できるかどうかを決定します。 |
| [getLockDelete()](#getLockDelete--) | シェイプが削除されないようにロックされているかどうかを指定します。 |
| [getLockEnd()](#getLockEnd--) | 1 次元シェイプの終点が特定の位置にロックされているかどうかを指定します。 |
| [getLockFormat()](#getLockFormat--) | シェイプの書式設定がロックされていて変更できないかどうかを指定します。 |
| [getLockFromGroupFormat()](#getLockFromGroupFormat--) | Visio ユーザーインターフェイスで親グループ シェイプに適用され、個々のグループ シェイプにカスケードされる書式設定の変更を、サブシェイプがブロックできるようにします。 |
| [getLockGroup()](#getLockGroup--) | グループがロックされていて、グループ解除できないかどうかを指定します。 |
| [getLockHeight()](#getLockHeight--) | シェイプの高さがロックされているかどうかを指定します。 |
| [getLockMoveX()](#getLockMoveX--) | シェイプの水平位置がロックされていて、水平に移動できないかどうかを指定します。 |
| [getLockMoveY()](#getLockMoveY--) | シェイプの垂直位置がロックされていて、垂直に移動できないかどうかを指定します。 |
| [getLockRotate()](#getLockRotate--) | Microsoft Visio の Rotation ツールや Rotate Left、Rotate Right コマンドで回転できないようにシェイプがロックされているかどうかを指定します。 |
| [getLockSelect()](#getLockSelect--) | シェイプの選択矩形がロックされているかどうかを指定します。ロックされている場合、頂点が編集されたり Geom 要素の要素タイプが変更されたりしても再計算されません。 |
| [getLockTextEdit()](#getLockTextEdit--) | シェイプのテキストがロックされていて、編集できないかどうかを指定します。 |
| [getLockThemeColors()](#getLockThemeColors--) | ユーザーがシェイプにテーマカラーを適用できないようにします。 |
| [getLockThemeEffects()](#getLockThemeEffects--) | ユーザーがシェイプにテーマ効果を適用できないようにします。 |
| [getLockVtxEdit()](#getLockVtxEdit--) | シェイプの頂点がロックされていて、ツールバー上のいかなるツールでも編集できないかどうかを指定します。 |
| [getLockWidth()](#getLockWidth--) | シェイプの幅がロックされていて、サイズ変更時に変わらないかどうかを指定します。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDel(int value)](#setDel-int-) | このプロパティの説明については、[getDel()](../../com.aspose.diagram/protection\#getDel--) を参照してください。 |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDel() {#getDel--}
```
public int getDel()
```


要素がローカルで削除されたかどうかを示すフラグ。値が 1 の場合、要素がローカルで削除されたことを示します。

**Returns:**
int
### getLockAspect() {#getLockAspect--}
```
public BoolValue getLockAspect()
```


シェイプのアスペクト比がロックされているかどうかを指定します。ロックされている場合、シェイプは比例的にサイズ変更でき、単一の次元でサイズ変更することはできません。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockBegin() {#getLockBegin--}
```
public BoolValue getLockBegin()
```


1 次元シェイプの開始点が特定の位置にロックされているかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockCalcWH() {#getLockCalcWH--}
```
public BoolValue getLockCalcWH()
```


シェイプの選択矩形がロックされているかどうかを指定します。ロックされている場合、頂点が編集されたり Geom 要素の要素タイプが変更されたりしても再計算されません。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockCrop() {#getLockCrop--}
```
public BoolValue getLockCrop()
```


Microsoft Visio の Crop ツールで切り取られないように、外部オブジェクトがロックされているかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockCustProp() {#getLockCustProp--}
```
public BoolValue getLockCustProp()
```


ユーザーインターフェイス (UI) の「Define Custom Properties」ダイアログ ボックスを使用して、ユーザーがカスタム プロパティを追加、削除、または変更できるかどうかを決定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockDelete() {#getLockDelete--}
```
public BoolValue getLockDelete()
```


シェイプが削除されないようにロックされているかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockEnd() {#getLockEnd--}
```
public BoolValue getLockEnd()
```


1 次元シェイプの終点が特定の位置にロックされているかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockFormat() {#getLockFormat--}
```
public BoolValue getLockFormat()
```


シェイプの書式設定がロックされて変更できないかどうかを指定します。具体的には、この要素はテキスト、線、塗りつぶしの書式設定の変更や、シェイプが継承する Style 要素の変更から保護します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockFromGroupFormat() {#getLockFromGroupFormat--}
```
public BoolValue getLockFromGroupFormat()
```


Visio ユーザーインターフェイスで親グループ シェイプに適用され、個々のグループ シェイプにカスケードされる書式設定の変更を、サブシェイプがブロックできるようにします。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockGroup() {#getLockGroup--}
```
public BoolValue getLockGroup()
```


グループがロックされていて、グループ解除できないかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockHeight() {#getLockHeight--}
```
public BoolValue getLockHeight()
```


シェイプの高さがロックされているかどうかを指定します。ロックされている場合、シェイプのサイズ変更時に高さは変わりません。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockMoveX() {#getLockMoveX--}
```
public BoolValue getLockMoveX()
```


シェイプの水平位置がロックされていて、水平に移動できないかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockMoveY() {#getLockMoveY--}
```
public BoolValue getLockMoveY()
```


シェイプの垂直位置がロックされていて、垂直に移動できないかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockRotate() {#getLockRotate--}
```
public BoolValue getLockRotate()
```


Microsoft Visio の Rotation ツールや Rotate Left、Rotate Right コマンドで回転できないようにシェイプがロックされているかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockSelect() {#getLockSelect--}
```
public BoolValue getLockSelect()
```


シェイプの選択矩形がロックされているかどうかを指定します。ロックされている場合、頂点が編集されたり Geom 要素の要素タイプが変更されたりしても再計算されません。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockTextEdit() {#getLockTextEdit--}
```
public BoolValue getLockTextEdit()
```


シェイプのテキストがロックされて編集できないかどうかを指定します。ただし、テキストはスタイルを適用したり、テキスト ダイアログ ボックスのフォント タブの Style オプションを使用して書式設定することは可能です。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockThemeColors() {#getLockThemeColors--}
```
public BoolValue getLockThemeColors()
```


ユーザーがシェイプにテーマカラーを適用できないようにします。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockThemeEffects() {#getLockThemeEffects--}
```
public BoolValue getLockThemeEffects()
```


ユーザーがシェイプにテーマ効果を適用できないようにします。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockVtxEdit() {#getLockVtxEdit--}
```
public BoolValue getLockVtxEdit()
```


シェイプの頂点がロックされていて、ツールバー上のいかなるツールでも編集できないかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
### getLockWidth() {#getLockWidth--}
```
public BoolValue getLockWidth()
```


シェイプの幅がロックされていて、サイズ変更時に変わらないかどうかを指定します。

**Returns:**
[BoolValue](../../com.aspose.diagram/boolvalue)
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


このプロパティの説明については、[getDel()](../../com.aspose.diagram/protection\#getDel--) を参照してください。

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

