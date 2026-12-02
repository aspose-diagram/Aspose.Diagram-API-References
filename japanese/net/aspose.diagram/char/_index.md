---
title: "クラス Char"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Char クラス。シェイプのテキストの書式属性（フォントカラー、テキストスタイル、ケース、ベースラインに対する位置、ポイントサイズなど）を含みます。"
type: docs
url: /ja/net/aspose.diagram/char/
---
## Char class

フォント、色、テキストスタイル、大小文字、ベースラインに対する位置、ポイントサイズなど、シェイプのテキストの書式属性が含まれています。

```csharp
public class Char : ICloneable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Char](char/)() | コンストラクタ。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AsianFont](../../aspose.diagram/char/asianfont/) { get; set; } | アジア文字を含むテキストの書式設定に使用されるフォントの ID 番号を指定します。 |
| [AsianFontName](../../aspose.diagram/char/asianfontname/) { get; set; } | テキストの書式設定に使用されるフォントのアジアフォント名を指定します。Visio 2013 用です。 |
| [Case](../../aspose.diagram/char/case/) { get; set; } | シェイプのテキストの大文字小文字を決定します。 |
| [Color](../../aspose.diagram/char/color/) { get; set; } | Char 要素に含まれる場合、Color 要素です。 |
| [ColorTrans](../../aspose.diagram/char/colortrans/) { get; set; } | レイヤーまたはシェイプのテキストカラーの透明度を決定します。0（完全に不透明）から 1（完全に透明）までです。 |
| [ComplexScriptFont](../../aspose.diagram/char/complexscriptfont/) { get; set; } | 複雑スクリプト文字で構成されたテキストの書式設定に使用されるフォントの番号を含みます。複雑スクリプトとは、文字の結合や形状変化が必要な言語で、右から左へ書く言語（アラビア語、ペルシア語、ヘブライ語、ウルドゥー語）や南アジアのいくつかの言語が該当します。 |
| [ComplexScriptFontName](../../aspose.diagram/char/complexscriptfontname/) { get; set; } | テキストの書式設定に使用されるフォントの ComplexScript フォント名を指定します。Visio 2013 用です。 |
| [ComplexScriptSize](../../aspose.diagram/char/complexscriptsize/) { get; set; } | 複雑なスクリプト文字で構成されたテキストの書式設定に使用されるフォントのサイズ。複雑なスクリプトとは、文字の結合や形状変換が必要な言語で、右から左へ書く言語（アラビア語、ペルシア語、ヘブライ語、ウルドゥー語）やいくつかの南アジア言語が含まれます。 |
| [DblUnderline](../../aspose.diagram/char/dblunderline/) { get; set; } | テキスト範囲の下に二重下線があるかどうかを指定します。 |
| [Del](../../aspose.diagram/char/del/) { get; set; } | 要素がローカルで削除されたかどうかを示すフラグです。値が 1 の場合、要素はローカルで削除されたことを示します。 |
| [DoubleStrikethrough](../../aspose.diagram/char/doublestrikethrough/) { get; set; } | テキストが二重取り消し線として書式設定されているかどうかを決定します。 |
| [Font](../../aspose.diagram/char/font/) { get; set; } | テキストの書式設定に使用されるフォントの ID 番号を指定します。 |
| [FontName](../../aspose.diagram/char/fontname/) { get; set; } | テキストの書式設定に使用されるフォントの名前を指定します。Visio 2013 用です。 |
| [FontScale](../../aspose.diagram/char/fontscale/) { get; set; } | フォントの幅を指定します。 |
| [Highlight](../../aspose.diagram/char/highlight/) { get; set; } | ハイライトを指定します。 |
| [IsBold](../../aspose.diagram/char/isbold/) { get; } | フォントが太字かどうかを示します。 |
| [IsDoubleStrikethrough](../../aspose.diagram/char/isdoublestrikethrough/) { get; } | フォントが二重取り消し線かどうかを示します。 |
| [IsDoubleUnderline](../../aspose.diagram/char/isdoubleunderline/) { get; } | フォントが二重下線かどうかを示します。 |
| [IsItalic](../../aspose.diagram/char/isitalic/) { get; } | フォントが斜体かどうかを示します。 |
| [IsStrikethrough](../../aspose.diagram/char/isstrikethrough/) { get; } | フォントが取り消し線かどうかを示します。 |
| [IsSubscript](../../aspose.diagram/char/issubscript/) { get; } | フォントが下付き文字かどうかを示します。 |
| [IsSuperscript](../../aspose.diagram/char/issuperscript/) { get; } | フォントが上付き文字かどうかを示します。 |
| [IsUnderline](../../aspose.diagram/char/isunderline/) { get; } | フォントが下線かどうかを示します。 |
| [IX](../../aspose.diagram/char/ix/) { get; set; } | 親要素内における要素のゼロベースインデックスです。 |
| [LangID](../../aspose.diagram/char/langid/) { get; set; } | セルの数式、テキスト、カスタム プロパティ、またはコメントが入力された言語のロケール ID (LCID) を示します。Microsoft Office アプリケーションでサポートされている言語と対応する言語 ID の一覧については、DocLangID 要素を参照してください。 |
| [Letterspace](../../aspose.diagram/char/letterspace/) { get; set; } | 2 文字以上の間隔の量を指定します。間隔は 1/20 ポイント単位で増減できます。 |
| [Locale](../../aspose.diagram/char/locale/) { get; set; } | スペルチェック用にテキスト ランのロケールを指定します。 |
| [LocalizeFont](../../aspose.diagram/char/localizefont/) { get; set; } | シェイプのテキストをローカライズ（別の言語に翻訳）するかどうかを指定します。 |
| [Overline](../../aspose.diagram/char/overline/) { get; set; } | テキストの上に線があるかどうかを指定します。 |
| [Perpendicular](../../aspose.diagram/char/perpendicular/) { get; set; } | テキスト ブロック内のテキスト フィールドが他のテキストに対して垂直に表示されるかどうかを指定します。 |
| [Pos](../../aspose.diagram/char/pos/) { get; set; } | シェイプのテキストの位置をベースラインに対して指定します。 |
| [RTLText](../../aspose.diagram/char/rtltext/) { get; set; } | 現在の文字ランのテキスト方向が左から右か右から左かを決定します。 |
| [Size](../../aspose.diagram/char/size/) { get; set; } | シェイプのテキスト ブロック内のテキストサイズを指定します。 |
| [Strikethru](../../aspose.diagram/char/strikethru/) { get; set; } | テキストが取り消し線として書式設定されているかどうかを指定します。 |
| [Style](../../aspose.diagram/char/style/) { get; set; } | シェイプのテキストブロック内のテキスト範囲に適用される文字書式設定を指定します。 |
| [UseVertical](../../aspose.diagram/char/usevertical/) { get; set; } | 文字ランが縦向きか横向きかを決定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.diagram/char/clone/)() | このインスタンスのディープコピーを作成します。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


