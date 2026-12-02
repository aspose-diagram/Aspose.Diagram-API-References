---
title: "クラス Protection"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Protection クラス。ロック機能は形状への偶発的な変更を防止しますが、他の状況で Microsoft Visio が値をリセットすることは防げません。また、ShapeSheet ウィンドウでの変更からも保護しません。"
type: docs
url: /ja/net/aspose.diagram/protection/
---
## Protection class

ロックはシェイプへの偶発的な変更を防止するのに役立ちますが、他の状況で Microsoft Visio が値をリセットすることは防げません。また、ShapeSheet ウィンドウでの変更からも保護しません。

```csharp
public class Protection
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Del](../../aspose.diagram/protection/del/) { get; set; } | 要素がローカルで削除されたかどうかを示すフラグです。値が 1 の場合、要素はローカルで削除されたことを示します。 |
| [LockAspect](../../aspose.diagram/protection/lockaspect/) { get; } | 形状のアスペクト比がロックされているかどうかを指定します。ロックされている場合、形状は比例的にサイズ変更でき、単一の次元でサイズ変更することはできません。 |
| [LockBegin](../../aspose.diagram/protection/lockbegin/) { get; } | 1 次元形状の開始点が特定の位置にロックされているかどうかを指定します。 |
| [LockCalcWH](../../aspose.diagram/protection/lockcalcwh/) { get; } | 形状の選択矩形がロックされているかどうかを指定します。これにより、頂点が編集されたり、Geom 要素内の要素タイプが変更されたりした際に再計算されません。 |
| [LockCrop](../../aspose.diagram/protection/lockcrop/) { get; } | Microsoft Visio の Crop ツールで切り取られることに対して、外部オブジェクトがロックされているかどうかを指定します。 |
| [LockCustProp](../../aspose.diagram/protection/lockcustprop/) { get; } | ユーザーが「カスタム プロパティの定義」ダイアログ ボックスを使用して、ユーザーインターフェイス (UI) でカスタム プロパティを追加、削除、または変更できるかどうかを決定します。 |
| [LockDelete](../../aspose.diagram/protection/lockdelete/) { get; } | 形状が削除されることに対してロックされているかどうかを指定します。 |
| [LockEnd](../../aspose.diagram/protection/lockend/) { get; } | 1 次元シェイプの終点が特定の位置にロックされているかどうかを指定します。 |
| [LockFormat](../../aspose.diagram/protection/lockformat/) { get; } | シェイプの書式がロックされて変更できないかどうかを指定します。具体的には、この要素はテキスト、線、塗りつぶしの書式の変更や、シェイプが継承する Style 要素の変更から保護します。 |
| [LockFromGroupFormat](../../aspose.diagram/protection/lockfromgroupformat/) { get; } | Visio ユーザーインターフェイスで親グループシェイプに適用され、個々のグループシェイプへと伝播する可能性のある書式変更を、サブシェイプがブロックできるようにします。 |
| [LockGroup](../../aspose.diagram/protection/lockgroup/) { get; } | グループがロックされていて解除できないかどうかを指定します。 |
| [LockHeight](../../aspose.diagram/protection/lockheight/) { get; } | シェイプの高さがロックされているかどうかを指定します。ロックされている場合、シェイプのサイズ変更時に高さは変わりません。 |
| [LockMoveX](../../aspose.diagram/protection/lockmovex/) { get; } | シェイプの水平位置がロックされていて水平に移動できないかどうかを指定します。 |
| [LockMoveY](../../aspose.diagram/protection/lockmovey/) { get; } | シェイプの垂直位置がロックされていて垂直に移動できないかどうかを指定します。 |
| [LockRotate](../../aspose.diagram/protection/lockrotate/) { get; } | シェイプが Microsoft Visio の回転ツールや「左回転」・「右回転」コマンドで回転できないようにロックされているかどうかを指定します。 |
| [LockSelect](../../aspose.diagram/protection/lockselect/) { get; } | 形状の選択矩形がロックされているかどうかを指定します。これにより、頂点が編集されたり、Geom 要素内の要素タイプが変更されたりした際に再計算されません。 |
| [LockTextEdit](../../aspose.diagram/protection/locktextedit/) { get; } | シェイプのテキストがロックされて編集できないかどうかを指定します。ただし、テキストはスタイルを適用したり、テキスト ダイアログ ボックスのフォント タブにある Style オプションを使用して書式設定できる場合があります。 |
| [LockThemeColors](../../aspose.diagram/protection/lockthemecolors/) { get; } | ユーザーがシェイプにテーマカラーを適用するのを防止します。 |
| [LockThemeEffects](../../aspose.diagram/protection/lockthemeeffects/) { get; } | ユーザーがシェイプにテーマ効果を適用するのを防止します。 |
| [LockVtxEdit](../../aspose.diagram/protection/lockvtxedit/) { get; } | シェイプの頂点がロックされていて、ツールバー上のいかなるツールでも編集できないかどうかを指定します。 |
| [LockWidth](../../aspose.diagram/protection/lockwidth/) { get; } | シェイプの幅がロックされていて、サイズ変更時に変わらないかどうかを指定します。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


