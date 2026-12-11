---
title: "シェイプ"
second_title: "Aspose.Diagram for Java API リファレンス"
description: "マスターページまたはグループシェイプ要素内でシェイプを定義する要素を含みます。"
type: docs
weight: 378
url: /ja/java/com.aspose.diagram/shape/
---

**Inheritance:**
java.lang.Object
```
public class Shape
```

マスター、ページ、またはグループ形状要素内の形状を定義する要素が含まれています。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [Shape()](#Shape--) | コンストラクタ。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [bringForward()](#bringForward--) | シェイプを Z オーダーで1つ前に移動します。 |
| [bringToFront()](#bringToFront--) | シェイプを Z オーダーの最前面に移動します。 |
| [centerDrawing()](#centerDrawing--) | ページの範囲に対してシェイプを中央揃えにします。 |
| [connectedShapes(int flag, String categoryFilter)](#connectedShapes-int-java.lang.String-) | シェイプに接続されているシェイプの識別子（ID）を含む配列を返します。 |
| [convertToGroup()](#convertToGroup--) | 別のアプリケーションからの選択またはオブジェクト（リンクまたは埋め込みオブジェクト）をグループに変換します。 |
| [copy(Shape source)](#copy-com.aspose.diagram.Shape-) |  |
| [dependsOnShapes()](#dependsOnShapes--) | あるシェイプに依存しているシェイプの識別子を含む配列を返します。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActiveXControl()](#getActiveXControl--) | ActiveX コントロールを取得します。 |
| [getActs()](#getActs--) | Act 要素のコレクションを含みます。 |
| [getAlign()](#getAlign--) | シェイプが貼り付けられるガイドまたはガイドポイントに対するシェイプの配置を示します。 |
| [getChars()](#getChars--) | Char 要素のコレクションを含みます。 |
| [getClass()](#getClass--) |  |
| [getClippingPath()](#getClippingPath--) | クリッピングパスの文字列値を含みます。 |
| [getConnectionABCDs()](#getConnectionABCDs--) | ConnectionABCD 要素のコレクションを含みます。 |
| [getConnections()](#getConnections--) | Connection 要素のコレクションを含みます。 |
| [getConnectorRule()](#getConnectorRule--) | シェイプに接続されているシェイプ ID と接続情報を含む connectorRule を返します。 |
| [getConnectorsType()](#getConnectorsType--) | コネクタのタイプを取得 |
| [getContainerProperties()](#getContainerProperties--) | シェイプの ContainerProperties を含みます。 |
| [getControlData()](#getControlData--) | コントロールのデータを取得します。 |
| [getControls()](#getControls--) | Control 要素のコレクションを含みます。 |
| [getData1()](#getData1--) | シェイプに関する追加情報を提供するために使用される任意の文字列値を含みます。 |
| [getData2()](#getData2--) | シェイプに関する追加情報を提供するために使用される任意の文字列値を含みます。 |
| [getData3()](#getData3--) | シェイプに関する追加情報を提供するために使用される任意の文字列値を含みます。 |
| [getDel()](#getDel--) | 要素がローカルで削除されたかどうかを示すフラグです。 |
| [getDiagram()](#getDiagram--) | Visio オブジェクト階層のルート要素。 |
| [getDisplayText()](#getDisplayText--) | インターフェイスに表示されるテキストを取得します |
| [getEvent()](#getEvent--) | シェイプイベントを制御する数式を指定する要素を含みます。 |
| [getFields()](#getFields--) | Field 要素のコレクションを含みます。 |
| [getFill()](#getFill--) | パターン、前景色、背景色を含む、シェイプとシェイプのドロップシャドウの現在の塗りつぶし書式設定値を含みます。 |
| [getFillStyle()](#getFillStyle--) | このシェイプが塗りの書式設定を継承する StyleSheet。 |
| [getForeign()](#getForeign--) | Microsoft Visio ドキュメントで使用される別のプログラムからのオブジェクトの幅と高さを指定する要素を含みます。 |
| [getForeignData()](#getForeignData--) | Windows メタファイル、ビットマップ、OLE データなどの画像データの MIME (Multipurpose Internet Mail Extensions) エンコードされた BLOB を含みます。 |
| [getGeoms()](#getGeoms--) | Geom 要素のコレクションを含みます。 |
| [getGroup()](#getGroup--) | グループにシェイプを追加したり、グループのメンバーを移動したり、グループを選択する方法を制御する要素を含みます。 |
| [getHelp()](#getHelp--) | Shape 要素のヘルプファイルトピックと著作権情報を指定する要素を含みます。 |
| [getHyperlinks()](#getHyperlinks--) | Hyperlink 要素のコレクションを含みます。 |
| [getID()](#getID--) | 要素の親要素内での一意の ID です。 |
| [getImage()](#getImage--) | ビットマップのガンマ、明るさ、コントラスト、ぼかし、シャープ、ノイズ除去、透明度の値を含みます。 |
| [getInheritActs()](#getInheritActs--) | マスターシェイプから継承されたシェイプのアクションを含みます。 |
| [getInheritChars()](#getInheritChars--) | マスターシェイプから継承されたシェイプの文字値を含みます。 |
| [getInheritConnections()](#getInheritConnections--) | マスターシェイプから継承されたシェイプの接続を含みます。 |
| [getInheritControls()](#getInheritControls--) | マスターシェイプから継承されたシェイプのコントロールを含みます。 |
| [getInheritEvent()](#getInheritEvent--) | マスタ形状から継承された形状のイベントを含みます。 |
| [getInheritFields()](#getInheritFields--) | マスタ形状から継承された形状のフィールドを含みます。 |
| [getInheritFill()](#getInheritFill--) | 親スタイルとマスタ形状から継承された形状の塗りつぶし書式設定値を含みます。 |
| [getInheritGeoms()](#getInheritGeoms--) | マスタ形状から継承された形状の Geoms 値を含みます。 |
| [getInheritGroup()](#getInheritGroup--) |  |
| [getInheritHelp()](#getInheritHelp--) | マスタ形状から継承された形状のヘルプを含みます。 |
| [getInheritHyperlinks()](#getInheritHyperlinks--) | マスタ形状から継承された形状のハイパーリンクを含みます。 |
| [getInheritLayerMem()](#getInheritLayerMem--) | マスタ形状から継承された形状の LayerMem を含みます。 |
| [getInheritLayout()](#getInheritLayout--) | マスタ形状から継承された形状のレイアウトを含みます。 |
| [getInheritLine()](#getInheritLine--) | 親スタイルとマスタ形状から継承された形状の線書式設定値を含みます。 |
| [getInheritMisc()](#getInheritMisc--) | マスタ形状から継承された形状の Misc を含みます。 |
| [getInheritParas()](#getInheritParas--) | 親スタイルとマスタ形状から継承された形状の paras を含みます。 |
| [getInheritProps()](#getInheritProps--) | マスタ形状から継承された形状の props を含みます。 |
| [getInheritProtection()](#getInheritProtection--) | マスタ形状から継承された形状の保護を含みます。 |
| [getInheritScratchs()](#getInheritScratchs--) | マスタ形状から継承された形状の scratchs を含みます。 |
| [getInheritTabs()](#getInheritTabs--) | 親スタイルとマスタ形状から継承された形状のタブを含みます。 |
| [getInheritTextBlock()](#getInheritTextBlock--) | 親スタイルとマスタ形状から継承された形状のテキストブロック値を含みます。 |
| [getInheritTextXForm()](#getInheritTextXForm--) | 親スタイルとマスタ形状から継承された形状の textxform 値を含みます。 |
| [getInheritUsers()](#getInheritUsers--) | マスタ形状から継承された形状のユーザーを含みます。 |
| [getInheritXForm()](#getInheritXForm--) |  |
| [getInheritXForm1D()](#getInheritXForm1D--) |  |
| [getLayerMem()](#getLayerMem--) | シェイプが割り当てられる各レイヤーを指定する LayerMember 要素を含みます。 |
| [getLayout()](#getLayout--) | シェイプの配置とコネクタのルーティング設定を制御する要素を含みます。 |
| [getLine()](#getLine--) | パターン、太さ、色など、シェイプの線属性を制御する要素を含みます。 |
| [getLineStyle()](#getLineStyle--) | この形状が線書式設定を継承するスタイルシート |
| [getMaster()](#getMaster--) | 形状がデータを継承するマスタ |
| [getMasterShape()](#getMasterShape--) | この属性は、グループ形状のメンバーであり、かつそのグループがマスタのインスタンスである形状にのみ存在する可能性があります。 |
| [getMisc()](#getMisc--) | Shape 要素のヘルプファイルトピックと著作権情報を指定する要素を含みます。 |
| [getName()](#getName--) | 要素の名前です。 |
| [getNameU()](#getNameU--) | 要素のユニバーサル名です。 |
| [getOneD()](#getOneD--) | 形状が一次元 (1-D) オブジェクトとして動作するかどうかを決定します。 |
| [getPage()](#getPage--) | Visio オブジェクト階層のルート要素。 |
| [getParas()](#getParas--) | Para 要素のコレクションを含みます。 |
| [getParentShape()](#getParentShape--) | 形状の親。 |
| [getProps()](#getProps--) | Prop 要素のコレクションを含みます。 |
| [getProtection()](#getProtection--) | ロックはシェイプへの偶発的な変更を防止するのに役立ちますが、他の状況で Microsoft Visio が値をリセットすることは防げません。 |
| [getPureText()](#getPureText--) | テキスト文字列を取得する |
| [getRelationFlag(Shape shape)](#getRelationFlag-com.aspose.diagram.Shape-) | ある形状と別の形状との関係を表す RelationFlag を返します。 |
| [getRelationShapeCollection()](#getRelationShapeCollection--) | 1つのシェイプのリレーションシェイプを表す RelationShapeCollection を返します。 |
| [getRootShape()](#getRootShape--) | このシェイプがマスターインスタンスの一部である場合、インスタンスの最上位シェイプを返します。 |
| [getScratchs()](#getScratchs--) | Scratch 要素のコレクションを含みます。 |
| [getShapes()](#getShapes--) | Shape 要素のコレクションを含みます。 |
| [getSmartTagDefs()](#getSmartTagDefs--) | SmartTagDef 要素のコレクションを含みます。 |
| [getTabsCollection()](#getTabsCollection--) | Tab 要素のコレクションを含みます。 |
| [getText()](#getText--) | シェイプのテキストを含みます。 |
| [getTextBlock()](#getTextBlock--) | シェイプのテキストブロック内のテキストの配置、余白、デフォルトタブストップ位置を指定する要素を含みます。 |
| [getTextStyle()](#getTextStyle--) | このシェイプがテキスト書式設定を継承する StyleSheet。 |
| [getTextXForm()](#getTextXForm--) | シェイプのテキストブロックに関する位置情報を指定する要素を含みます。 |
| [getThreeDFormat()](#getThreeDFormat--) | ThreeDFormat を取得します。 |
| [getTwoD()](#getTwoD--) | シェイプが二次元 (2-D) オブジェクトとして動作するかどうかを決定します。 |
| [getType()](#getType--) | シェイプのタイプです。 |
| [getUniqueID()](#getUniqueID--) | シェイプに割り当てられた GUID（グローバル一意識別子）。 |
| [getUsers()](#getUsers--) | User 要素のコレクションを含みます。 |
| [getXForm()](#getXForm--) | 形状に関する一般的な位置情報を指定する要素を含みます。 |
| [getXForm1D()](#getXForm1D--) | 1 次元形状の開始点と終了点の x および y 座標を含みます。 |
| [getZOrderIndex()](#getZOrderIndex--) | ガイドシェイプを除く、z オーダーにおけるシェイプのインデックスを返します。 |
| [gluedShapes(int flag, String categoryFilter, Shape otherShape)](#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-) | シェイプに貼り付けられたシェイプの識別子を含む配列を返します。 |
| [hasThemeColor()](#hasThemeColor--) | シェイプがテーマカラーを持つかどうかを取得します。 |
| [hashCode()](#hashCode--) |  |
| [isConnected(Shape shape)](#isConnected-com.aspose.diagram.Shape-) | この 2 つのシェイプが接続されているかどうかを示します。 |
| [isContain(Shape shape)](#isContain-com.aspose.diagram.Shape-) | このシェイプが別のシェイプを含んでいるかどうかを示します。 |
| [isGlued(Shape shape)](#isGlued-com.aspose.diagram.Shape-) | この 2 つのシェイプが貼り付けられているかどうかを示します。 |
| [isInGroup()](#isInGroup--) | このシェイプがグループシェイプ内にあるかどうかを示します。 |
| [isIntersect(Shape shape)](#isIntersect-com.aspose.diagram.Shape-) | このシェイプが別のシェイプと交差しているかどうかを示します。 |
| [move(double dX, double dY)](#move-double-double-) | シェイプを現在位置から dX および dY インチだけ移動させます。 |
| [moveTo(double newPinX, double newPinY)](#moveTo-double-double-) | シェイプをページ上の新しい絶対位置に移動させます。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshData()](#refreshData--) |  |
| [refreshData(CalculateOptions options)](#refreshData-com.aspose.diagram.CalculateOptions-) | シェイプのテキストや他の要素を変更した際に、xform、接続、geom を含むシェイプの位置を更新します。 |
| [replaceText(String text, String replaceText)](#replaceText-java.lang.String-java.lang.String-) | シェイプのテキスト文字列を置換します。 |
| [sendBackward()](#sendBackward--) | シェイプを z オーダーで 1 つ後ろに移動させます。 |
| [sendToBack()](#sendToBack--) | シェイプを z オーダーの最背面に移動させます。 |
| [setAngle(double angle)](#setAngle-double-) | シェイプの新しい角度を設定します。 |
| [setClippingPath(String value)](#setClippingPath-java.lang.String-) | このプロパティの説明については、[getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) を参照してください。 |
| [setConnectorJumpValue(int code, int style)](#setConnectorJumpValue-int-int-) | コネクタのジャンプコード値とジャンプスタイル値を設定します。 |
| [setConnectorsType(int type)](#setConnectorsType-int-) | コネクタのタイプを設定 |
| [setContainerProperties(ContainerProperties value)](#setContainerProperties-com.aspose.diagram.ContainerProperties-) | このプロパティの説明については、[getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--)をご覧ください |
| [setData1(String value)](#setData1-java.lang.String-) | このプロパティの説明については、[getData1()](../../com.aspose.diagram/shape\#getData1--)をご覧ください |
| [setData2(String value)](#setData2-java.lang.String-) | このプロパティの説明については、[getData2()](../../com.aspose.diagram/shape\#getData2--)をご覧ください |
| [setData3(String value)](#setData3-java.lang.String-) | このプロパティの説明については、[getData3()](../../com.aspose.diagram/shape\#getData3--)をご覧ください |
| [setDel(int value)](#setDel-int-) | このプロパティの説明については、[getDel()](../../com.aspose.diagram/shape\#getDel--)をご覧ください |
| [setDiagram(Diagram value)](#setDiagram-com.aspose.diagram.Diagram-) | このプロパティの説明については、[getDiagram()](../../com.aspose.diagram/shape\#getDiagram--)をご覧ください |
| [setEvent(Event value)](#setEvent-com.aspose.diagram.Event-) | このプロパティの説明については、[getEvent()](../../com.aspose.diagram/shape\#getEvent--)をご覧ください |
| [setFillStyle(StyleSheet value)](#setFillStyle-com.aspose.diagram.StyleSheet-) | このプロパティの説明については、[getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--)をご覧ください |
| [setHeight(double height)](#setHeight-double-) | シェイプの新しい高さを設定します。 |
| [setID(long value)](#setID-long-) | このプロパティの説明については、[getID()](../../com.aspose.diagram/shape\#getID--)をご覧ください |
| [setLineStyle(StyleSheet value)](#setLineStyle-com.aspose.diagram.StyleSheet-) | このプロパティの説明については、[getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--)をご覧ください |
| [setMaster(Master value)](#setMaster-com.aspose.diagram.Master-) | このプロパティの説明については、[getMaster()](../../com.aspose.diagram/shape\#getMaster--)をご覧ください |
| [setMasterShape(Shape value)](#setMasterShape-com.aspose.diagram.Shape-) | このプロパティの説明については、[getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--)をご覧ください |
| [setName(String value)](#setName-java.lang.String-) | このプロパティの説明については、[getName()](../../com.aspose.diagram/shape\#getName--)をご覧ください |
| [setNameU(String value)](#setNameU-java.lang.String-) | このプロパティの説明については、[getNameU()](../../com.aspose.diagram/shape\#getNameU--)をご覧ください |
| [setPage(Page value)](#setPage-com.aspose.diagram.Page-) | このプロパティの説明については、[getPage()](../../com.aspose.diagram/shape\#getPage--)をご覧ください |
| [setParentShape(Shape value)](#setParentShape-com.aspose.diagram.Shape-) | このプロパティの説明については、[getParentShape()](../../com.aspose.diagram/shape\#getParentShape--)をご覧ください |
| [setPresetTheme(int value)](#setPresetTheme-int-) | このシェイプにプリセットテーマを適用します |
| [setPresetThemeQuickStyle(int value)](#setPresetThemeQuickStyle-int-) | このシェイプにプリセットテーマバリアントのクイックスタイルを適用します |
| [setPresetThemeStyleMatrics(int styleIndex, int colorIndex)](#setPresetThemeStyleMatrics-int-int-) | このシェイプにプリセットテーマバリアントのクイックスタイルを適用します。シェイプスタイルのドロップダウンリストにあるテーマスタイルオプションのように |
| [setPresetThemeVariant(int value)](#setPresetThemeVariant-int-) | このシェイプにプリセットテーマバリアントを適用します |
| [setProps(PropCollection value)](#setProps-com.aspose.diagram.PropCollection-) | このプロパティの説明については、[getProps()](../../com.aspose.diagram/shape\#getProps--)をご覧ください |
| [setText(Text value)](#setText-com.aspose.diagram.Text-) | このプロパティの説明については、[getText()](../../com.aspose.diagram/shape\#getText--)をご覧ください |
| [setTextStyle(StyleSheet value)](#setTextStyle-com.aspose.diagram.StyleSheet-) | このプロパティの説明については、[getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--)をご覧ください |
| [setTwoD(boolean value)](#setTwoD-boolean-) | このプロパティの説明については、[getTwoD()](../../com.aspose.diagram/shape\#getTwoD--)をご覧ください。 |
| [setType(int value)](#setType-int-) | このプロパティの説明については、[getType()](../../com.aspose.diagram/shape\#getType--)をご覧ください。 |
| [setUniqueID(UUID value)](#setUniqueID-java.util.UUID-) | このプロパティの説明については、[getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--)をご覧ください。 |
| [setWidth(double width)](#setWidth-double-) | シェイプの新しい幅を設定します。 |
| [setXForm(XForm value)](#setXForm-com.aspose.diagram.XForm-) | このプロパティの説明については、[getXForm()](../../com.aspose.diagram/shape\#getXForm--)をご覧ください。 |
| [setXForm1D(XForm1D value)](#setXForm1D-com.aspose.diagram.XForm1D-) | このプロパティの説明については、[getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--)をご覧ください。 |
| [toHTML(InputStream stream, HTMLSaveOptions options)](#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-) | シェイプの HTML を作成し、指定された形式でストリームに保存します。 |
| [toHTML(OutputStream stream, HTMLSaveOptions options)](#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-) | シェイプの HTML を作成し、指定された形式でストリームに保存します。 |
| [toHTML(String fileName, HTMLSaveOptions options)](#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-) | HTML を作成し、ファイルに保存します。 |
| [toImage(InputStream stream, ImageSaveOptions options)](#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-) | シェイプの画像を作成し、指定された形式でストリームに保存します。 |
| [toImage(OutputStream stream, ImageSaveOptions options)](#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-) | シェイプの画像を作成し、指定された形式でストリームに保存します。 |
| [toImage(String imageFile, ImageSaveOptions options)](#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-) | シェイプの画像を作成し、ファイルに保存します。 |
| [toPdf(InputStream stream)](#toPdf-java.io.InputStream-) | シェイプの PDF を作成し、ストリームに保存します。 |
| [toPdf(OutputStream stream)](#toPdf-java.io.OutputStream-) | シェイプの PDF を作成し、ストリームに保存します。 |
| [toPdf(String fileName)](#toPdf-java.lang.String-) | シェイプを PDF ファイルに保存します。 |
| [toString()](#toString--) |  |
| [toSvg(String fileName, SVGSaveOptions options)](#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-) | シェイプを SVG ファイルに保存します。 |
| [ungroup()](#ungroup--) | シェイプのグループ解除 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Shape() {#Shape--}
```
public Shape()
```


コンストラクタ。

### bringForward() {#bringForward--}
```
public void bringForward()
```


シェイプを Z オーダーで1つ前に移動します。

### bringToFront() {#bringToFront--}
```
public void bringToFront()
```


シェイプを Z オーダーの最前面に移動します。

### centerDrawing() {#centerDrawing--}
```
public void centerDrawing()
```


ページの範囲に対してシェイプを中央揃えにします。

### connectedShapes(int flag, String categoryFilter) {#connectedShapes-int-java.lang.String-}
```
public long[] connectedShapes(int flag, String categoryFilter)
```


シェイプに接続されているシェイプの識別子（ID）を含む配列を返します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| フラグ | int | コネクタの方向性で返されるシェイプ ID の配列をフィルタリングします。可能な値については Remarks を参照してください Aspose.Diagram.ConnectedShapesFlags。 |
| categoryFilter | java.lang.String | 指定された categoryString に一致するシェイプの ID に限定して、返されるシェイプ ID の配列をフィルタリングします。 |

**Returns:**
long[] - IDs arraylong.
### convertToGroup() {#convertToGroup--}
```
public void convertToGroup()
```


別のアプリケーションからの選択またはオブジェクト（リンクまたは埋め込みオブジェクト）をグループに変換します。

### copy(Shape source) {#copy-com.aspose.diagram.Shape-}
```
public void copy(Shape source)
```




**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| source | [Shape](../../com.aspose.diagram/shape) | 元シェイプ |

### dependsOnShapes() {#dependsOnShapes--}
```
public long[] dependsOnShapes()
```


あるシェイプに依存しているシェイプの識別子を含む配列を返します。

**Returns:**
long[] - IDs arraylong.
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
### getActiveXControl() {#getActiveXControl--}
```
public ActiveXControl getActiveXControl()
```


ActiveX コントロールを取得します。

**Returns:**
[ActiveXControl](../../com.aspose.diagram/activexcontrol)
### getActs() {#getActs--}
```
public ActCollection getActs()
```


Act 要素のコレクションを含みます。

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getAlign() {#getAlign--}
```
public Align getAlign()
```


シェイプが貼り付けられているガイドまたはガイドポイントに対するシェイプの配置を示します。Align 要素は、ガイドまたはガイドポイントに貼り付けられたシェイプに対してのみ表示されます。

**Returns:**
[Align](../../com.aspose.diagram/align)
### getChars() {#getChars--}
```
public CharCollection getChars()
```


Char 要素のコレクションを含みます。

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClippingPath() {#getClippingPath--}
```
public String getClippingPath()
```


クリッピングパスの文字列値を含みます。

**Returns:**
java.lang.String
### getConnectionABCDs() {#getConnectionABCDs--}
```
public ConnectionABCDCollection getConnectionABCDs()
```


ConnectionABCD 要素のコレクションを含みます。

**Returns:**
[ConnectionABCDCollection](../../com.aspose.diagram/connectionabcdcollection)
### getConnections() {#getConnections--}
```
public ConnectionCollection getConnections()
```


Connection 要素のコレクションを含みます。

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getConnectorRule() {#getConnectorRule--}
```
public ConnectorRule getConnectorRule()
```


シェイプに接続されているシェイプ ID と接続情報を含む connectorRule を返します。

**Returns:**
[ConnectorRule](../../com.aspose.diagram/connectorrule) - ConnectorRule.
### getConnectorsType() {#getConnectorsType--}
```
public int getConnectorsType()
```


コネクタのタイプを取得

**Returns:**
int
### getContainerProperties() {#getContainerProperties--}
```
public ContainerProperties getContainerProperties()
```


シェイプの ContainerProperties を含みます。

**Returns:**
[ContainerProperties](../../com.aspose.diagram/containerproperties)
### getControlData() {#getControlData--}
```
public byte[] getControlData()
```


コントロールのデータを取得します。

**Returns:**
byte[]
### getControls() {#getControls--}
```
public ControlCollection getControls()
```


Control 要素のコレクションを含みます。

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getData1() {#getData1--}
```
public String getData1()
```


シェイプに関する追加情報を提供するために使用される任意の文字列値を含みます。

**Returns:**
java.lang.String
### getData2() {#getData2--}
```
public String getData2()
```


シェイプに関する追加情報を提供するために使用される任意の文字列値を含みます。

**Returns:**
java.lang.String
### getData3() {#getData3--}
```
public String getData3()
```


シェイプに関する追加情報を提供するために使用される任意の文字列値を含みます。

**Returns:**
java.lang.String
### getDel() {#getDel--}
```
public int getDel()
```


要素がローカルで削除されているかどうかを示すフラグです。値が 1 の場合、要素はローカルで削除されたことを示します。

**Returns:**
int
### getDiagram() {#getDiagram--}
```
public Diagram getDiagram()
```


Visio オブジェクト階層のルート要素。

**Returns:**
[Diagram](../../com.aspose.diagram/diagram)
### getDisplayText() {#getDisplayText--}
```
public String getDisplayText()
```


インターフェイスに表示されるテキストを取得します

**Returns:**
java.lang.String
### getEvent() {#getEvent--}
```
public Event getEvent()
```


シェイプイベントを制御する数式を指定する要素を含みます。

**Returns:**
[Event](../../com.aspose.diagram/event)
### getFields() {#getFields--}
```
public FieldCollection getFields()
```


Field 要素のコレクションを含みます。

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getFill() {#getFill--}
```
public Fill getFill()
```


パターン、前景色、背景色を含む、シェイプとシェイプのドロップシャドウの現在の塗りつぶし書式設定値を含みます。

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getFillStyle() {#getFillStyle--}
```
public StyleSheet getFillStyle()
```


このシェイプが塗りの書式設定を継承する StyleSheet。

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getForeign() {#getForeign--}
```
public Foreign getForeign()
```


Microsoft Visio ドキュメントで使用される別のプログラムからのオブジェクトの幅と高さを指定する要素を含みます。また、オブジェクトの画像が境界内でオフセットされる距離を指定する要素も含みます。

**Returns:**
[Foreign](../../com.aspose.diagram/foreign)
### getForeignData() {#getForeignData--}
```
public ForeignData getForeignData()
```


Windows メタファイル、ビットマップ、OLE データなどの画像データの MIME (Multipurpose Internet Mail Extensions) エンコードされた BLOB を含みます。

**Returns:**
[ForeignData](../../com.aspose.diagram/foreigndata)
### getGeoms() {#getGeoms--}
```
public GeomCollection getGeoms()
```


Geom 要素のコレクションを含みます。

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getGroup() {#getGroup--}
```
public Group getGroup()
```


グループにシェイプを追加したり、グループのメンバーを移動したり、グループを選択する方法を制御する要素を含みます。

**Returns:**
[Group](../../com.aspose.diagram/group)
### getHelp() {#getHelp--}
```
public Help getHelp()
```


Shape 要素のヘルプファイルトピックと著作権情報を指定する要素を含みます。

**Returns:**
[Help](../../com.aspose.diagram/help)
### getHyperlinks() {#getHyperlinks--}
```
public HyperlinkCollection getHyperlinks()
```


Hyperlink 要素のコレクションを含みます。

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getID() {#getID--}
```
public long getID()
```


要素の親要素内での一意の ID です。

**Returns:**
long
### getImage() {#getImage--}
```
public Image getImage()
```


ビットマップのガンマ、明るさ、コントラスト、ぼかし、シャープ、ノイズ除去、透明度の値を含みます。

**Returns:**
[Image](../../com.aspose.diagram/image)
### getInheritActs() {#getInheritActs--}
```
public ActCollection getInheritActs()
```


マスターシェイプから継承されたシェイプのアクションを含みます。

**Returns:**
[ActCollection](../../com.aspose.diagram/actcollection)
### getInheritChars() {#getInheritChars--}
```
public CharCollection getInheritChars()
```


マスターシェイプから継承されたシェイプの文字値を含みます。

**Returns:**
[CharCollection](../../com.aspose.diagram/charcollection)
### getInheritConnections() {#getInheritConnections--}
```
public ConnectionCollection getInheritConnections()
```


マスターシェイプから継承されたシェイプの接続を含みます。

**Returns:**
[ConnectionCollection](../../com.aspose.diagram/connectioncollection)
### getInheritControls() {#getInheritControls--}
```
public ControlCollection getInheritControls()
```


マスターシェイプから継承されたシェイプのコントロールを含みます。

**Returns:**
[ControlCollection](../../com.aspose.diagram/controlcollection)
### getInheritEvent() {#getInheritEvent--}
```
public Event getInheritEvent()
```


マスタ形状から継承された形状のイベントを含みます。

**Returns:**
[Event](../../com.aspose.diagram/event)
### getInheritFields() {#getInheritFields--}
```
public FieldCollection getInheritFields()
```


マスタ形状から継承された形状のフィールドを含みます。

**Returns:**
[FieldCollection](../../com.aspose.diagram/fieldcollection)
### getInheritFill() {#getInheritFill--}
```
public Fill getInheritFill()
```


親スタイルとマスタ形状から継承された形状の塗りつぶし書式設定値を含みます。

**Returns:**
[Fill](../../com.aspose.diagram/fill)
### getInheritGeoms() {#getInheritGeoms--}
```
public GeomCollection getInheritGeoms()
```


マスタ形状から継承された形状の Geoms 値を含みます。

**Returns:**
[GeomCollection](../../com.aspose.diagram/geomcollection)
### getInheritGroup() {#getInheritGroup--}
```
public Group getInheritGroup()
```




**Returns:**
[Group](../../com.aspose.diagram/group)
### getInheritHelp() {#getInheritHelp--}
```
public Help getInheritHelp()
```


マスタ形状から継承された形状のヘルプを含みます。

**Returns:**
[Help](../../com.aspose.diagram/help)
### getInheritHyperlinks() {#getInheritHyperlinks--}
```
public HyperlinkCollection getInheritHyperlinks()
```


マスタ形状から継承された形状のハイパーリンクを含みます。

**Returns:**
[HyperlinkCollection](../../com.aspose.diagram/hyperlinkcollection)
### getInheritLayerMem() {#getInheritLayerMem--}
```
public LayerMem getInheritLayerMem()
```


マスタ形状から継承された形状の LayerMem を含みます。

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getInheritLayout() {#getInheritLayout--}
```
public Layout getInheritLayout()
```


マスタ形状から継承された形状のレイアウトを含みます。

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getInheritLine() {#getInheritLine--}
```
public Line getInheritLine()
```


親スタイルとマスタ形状から継承された形状の線書式設定値を含みます。

**Returns:**
[Line](../../com.aspose.diagram/line)
### getInheritMisc() {#getInheritMisc--}
```
public Misc getInheritMisc()
```


マスタ形状から継承された形状の Misc を含みます。

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getInheritParas() {#getInheritParas--}
```
public ParaCollection getInheritParas()
```


親スタイルとマスタ形状から継承された形状の paras を含みます。

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getInheritProps() {#getInheritProps--}
```
public PropCollection getInheritProps()
```


マスタ形状から継承された形状の props を含みます。

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getInheritProtection() {#getInheritProtection--}
```
public Protection getInheritProtection()
```


マスタ形状から継承された形状の保護を含みます。

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getInheritScratchs() {#getInheritScratchs--}
```
public ScratchCollection getInheritScratchs()
```


マスタ形状から継承された形状の scratchs を含みます。

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getInheritTabs() {#getInheritTabs--}
```
public TabsCollection getInheritTabs()
```


親スタイルとマスタ形状から継承された形状のタブを含みます。

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getInheritTextBlock() {#getInheritTextBlock--}
```
public TextBlock getInheritTextBlock()
```


親スタイルとマスタ形状から継承された形状のテキストブロック値を含みます。

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getInheritTextXForm() {#getInheritTextXForm--}
```
public TextXForm getInheritTextXForm()
```


親スタイルとマスタ形状から継承された形状の textxform 値を含みます。

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getInheritUsers() {#getInheritUsers--}
```
public UserCollection getInheritUsers()
```


マスタ形状から継承された形状のユーザーを含みます。

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getInheritXForm() {#getInheritXForm--}
```
public XForm getInheritXForm()
```




**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getInheritXForm1D() {#getInheritXForm1D--}
```
public XForm1D getInheritXForm1D()
```




**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getLayerMem() {#getLayerMem--}
```
public LayerMem getLayerMem()
```


シェイプが割り当てられる各レイヤーを指定する LayerMember 要素を含みます。

**Returns:**
[LayerMem](../../com.aspose.diagram/layermem)
### getLayout() {#getLayout--}
```
public Layout getLayout()
```


シェイプの配置とコネクタのルーティング設定を制御する要素を含みます。

**Returns:**
[Layout](../../com.aspose.diagram/layout)
### getLine() {#getLine--}
```
public Line getLine()
```


形状の線属性（パターン、太さ、色など）を制御する要素が含まれます。これらの要素は、線端が書式設定されているか（例: 矢じり）、線端書式のサイズ、線に適用される丸みの円の半径、および線キャップのスタイル（丸形または四角形）を決定します。

**Returns:**
[Line](../../com.aspose.diagram/line)
### getLineStyle() {#getLineStyle--}
```
public StyleSheet getLineStyle()
```


この形状が線書式設定を継承するスタイルシート

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getMaster() {#getMaster--}
```
public Master getMaster()
```


形状がデータを継承するマスタ

**Returns:**
[Master](../../com.aspose.diagram/master)
### getMasterShape() {#getMasterShape--}
```
public Shape getMasterShape()
```


この属性は、グループ シェイプのメンバーであり、かつそのグループがマスターのインスタンスであるシェイプにのみ存在する場合があります。属性には、マスター内の対応するサブシェイプを参照する ID が含まれます。

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getMisc() {#getMisc--}
```
public Misc getMisc()
```


Shape 要素のヘルプファイルトピックと著作権情報を指定する要素を含みます。

**Returns:**
[Misc](../../com.aspose.diagram/misc)
### getName() {#getName--}
```
public String getName()
```


要素の名前です。

**Returns:**
java.lang.String
### getNameU() {#getNameU--}
```
public String getNameU()
```


要素のユニバーサル名です。

**Returns:**
java.lang.String
### getOneD() {#getOneD--}
```
public boolean getOneD()
```


シェイプが一次元 (1-D) オブジェクトとして動作するかどうかを決定します。読み取り専用です。

**Returns:**
boolean
### getPage() {#getPage--}
```
public Page getPage()
```


Visio オブジェクト階層のルート要素。

**Returns:**
[Page](../../com.aspose.diagram/page)
### getParas() {#getParas--}
```
public ParaCollection getParas()
```


Para 要素のコレクションを含みます。

**Returns:**
[ParaCollection](../../com.aspose.diagram/paracollection)
### getParentShape() {#getParentShape--}
```
public Shape getParentShape()
```


形状の親。

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getProps() {#getProps--}
```
public PropCollection getProps()
```


Prop 要素のコレクションを含みます。

**Returns:**
[PropCollection](../../com.aspose.diagram/propcollection)
### getProtection() {#getProtection--}
```
public Protection getProtection()
```


ロック機能は形状への偶発的な変更を防止するのに役立ちますが、他の状況で Microsoft Visio が値をリセットすることは防げません。また、ShapeSheet ウィンドウで行われた変更からも保護されません。

**Returns:**
[Protection](../../com.aspose.diagram/protection)
### getPureText() {#getPureText--}
```
public String getPureText()
```


テキスト文字列を取得する

**Returns:**
java.lang.String
### getRelationFlag(Shape shape) {#getRelationFlag-com.aspose.diagram.Shape-}
```
public int getRelationFlag(Shape shape)
```


ある形状と別の形状との関係を表す RelationFlag を返します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | シェイプ |

**Returns:**
int
### getRelationShapeCollection() {#getRelationShapeCollection--}
```
public RelationShapeCollection getRelationShapeCollection()
```


1つのシェイプのリレーションシェイプを表す RelationShapeCollection を返します。

**Returns:**
[RelationShapeCollection](../../com.aspose.diagram/relationshapecollection)
### getRootShape() {#getRootShape--}
```
public Shape getRootShape()
```


このシェイプがマスター インスタンスの一部である場合、インスタンスのトップレベル シェイプを返します。読み取り専用です。

**Returns:**
[Shape](../../com.aspose.diagram/shape)
### getScratchs() {#getScratchs--}
```
public ScratchCollection getScratchs()
```


Scratch 要素のコレクションを含みます。

**Returns:**
[ScratchCollection](../../com.aspose.diagram/scratchcollection)
### getShapes() {#getShapes--}
```
public ShapeCollection getShapes()
```


Shape 要素のコレクションを含みます。

**Returns:**
[ShapeCollection](../../com.aspose.diagram/shapecollection)
### getSmartTagDefs() {#getSmartTagDefs--}
```
public SmartTagDefCollection getSmartTagDefs()
```


SmartTagDef 要素のコレクションを含みます。

**Returns:**
[SmartTagDefCollection](../../com.aspose.diagram/smarttagdefcollection)
### getTabsCollection() {#getTabsCollection--}
```
public TabsCollection getTabsCollection()
```


Tab 要素のコレクションを含みます。

**Returns:**
[TabsCollection](../../com.aspose.diagram/tabscollection)
### getText() {#getText--}
```
public Text getText()
```


シェイプのテキストを含みます。

**Returns:**
[Text](../../com.aspose.diagram/text)
### getTextBlock() {#getTextBlock--}
```
public TextBlock getTextBlock()
```


シェイプのテキストブロック内のテキストの配置、余白、デフォルトタブストップ位置を指定する要素を含みます。

**Returns:**
[TextBlock](../../com.aspose.diagram/textblock)
### getTextStyle() {#getTextStyle--}
```
public StyleSheet getTextStyle()
```


このシェイプがテキスト書式設定を継承する StyleSheet。

**Returns:**
[StyleSheet](../../com.aspose.diagram/stylesheet)
### getTextXForm() {#getTextXForm--}
```
public TextXForm getTextXForm()
```


シェイプのテキストブロックに関する位置情報を指定する要素を含みます。

**Returns:**
[TextXForm](../../com.aspose.diagram/textxform)
### getThreeDFormat() {#getThreeDFormat--}
```
public ThreeDFormat getThreeDFormat()
```


ThreeDFormat を取得します。

**Returns:**
[ThreeDFormat](../../com.aspose.diagram/threedformat)
### getTwoD() {#getTwoD--}
```
public boolean getTwoD()
```


シェイプが二次元 (2-D) オブジェクトとして動作するかどうかを決定します。

**Returns:**
boolean
### getType() {#getType--}
```
public int getType()
```


シェイプのタイプです。次のいずれかの値になる可能性があります: Group、Shape、Guide、または Foreign。

**Returns:**
int
### getUniqueID() {#getUniqueID--}
```
public UUID getUniqueID()
```


シェイプに割り当てられた GUID（グローバル一意識別子）。

**Returns:**
java.util.UUID
### getUsers() {#getUsers--}
```
public UserCollection getUsers()
```


User 要素のコレクションを含みます。

**Returns:**
[UserCollection](../../com.aspose.diagram/usercollection)
### getXForm() {#getXForm--}
```
public XForm getXForm()
```


形状に関する一般的な位置情報を指定する要素を含みます。

**Returns:**
[XForm](../../com.aspose.diagram/xform)
### getXForm1D() {#getXForm1D--}
```
public XForm1D getXForm1D()
```


1 次元シェイプの開始点と終了点の x および y 座標を含みます。この要素は 1 次元シェイプにのみ表示されます。

**Returns:**
[XForm1D](../../com.aspose.diagram/xform1d)
### getZOrderIndex() {#getZOrderIndex--}
```
public int getZOrderIndex()
```


ガイドシェイプを除く、z オーダーにおけるシェイプのインデックスを返します。

**Returns:**
int
### gluedShapes(int flag, String categoryFilter, Shape otherShape) {#gluedShapes-int-java.lang.String-com.aspose.diagram.Shape-}
```
public long[] gluedShapes(int flag, String categoryFilter, Shape otherShape)
```


シェイプに貼り付けられたシェイプの識別子を含む配列を返します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| フラグ | int | 返されるシェイプの接続ポイントの次元性と方向性です。可能な値については Remarks を参照してください Aspose.Diagram.GluedShapesFlags。 |
| categoryFilter | java.lang.String | 指定された categoryString に一致するシェイプの ID に限定して、返されるシェイプ ID の配列をフィルタリングします。 |
| otherShape | [Shape](../../com.aspose.diagram/shape) | オプション: 返されたシェイプがさらに貼り付けられる追加のシェイプで、[Shape](../../com.aspose.diagram/shape) または null にできます。 |

**Returns:**
long[] - IDs arraylong.
### hasThemeColor() {#hasThemeColor--}
```
public boolean hasThemeColor()
```


シェイプがテーマカラーを持つかどうかを取得します。

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isConnected(Shape shape) {#isConnected-com.aspose.diagram.Shape-}
```
public boolean isConnected(Shape shape)
```


この 2 つのシェイプが接続されているかどうかを示します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | シェイプ |

**Returns:**
boolean
### isContain(Shape shape) {#isContain-com.aspose.diagram.Shape-}
```
public boolean isContain(Shape shape)
```


このシェイプが別のシェイプを含んでいるかどうかを示します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### isGlued(Shape shape) {#isGlued-com.aspose.diagram.Shape-}
```
public boolean isGlued(Shape shape)
```


この 2 つのシェイプが貼り付けられているかどうかを示します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) | シェイプ |

**Returns:**
boolean
### isInGroup() {#isInGroup--}
```
public boolean isInGroup()
```


このシェイプがグループシェイプ内にあるかどうかを示します。

**Returns:**
boolean
### isIntersect(Shape shape) {#isIntersect-com.aspose.diagram.Shape-}
```
public boolean isIntersect(Shape shape)
```


このシェイプが別のシェイプと交差しているかどうかを示します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| shape | [Shape](../../com.aspose.diagram/shape) |  |

**Returns:**
boolean
### move(double dX, double dY) {#move-double-double-}
```
public void move(double dX, double dY)
```


シェイプを現在位置から dX および dY インチだけ移動させます。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| dX | double | X オフセットdouble. |
| dY | double | Y オフセットdouble. |

### moveTo(double newPinX, double newPinY) {#moveTo-double-double-}
```
public void moveTo(double newPinX, double newPinY)
```


シェイプをページ上の新しい絶対位置に移動させます。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| newPinX | double | 新しい x 座標（回転の中心）は、親の原点に対するシェイプのピンの位置です。double. |
| newPinY | double | 新しい y 座標（回転の中心）は、親の原点に対するシェイプのピンの位置です。double. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### refreshData() {#refreshData--}
```
public void refreshData()
```




### refreshData(CalculateOptions options) {#refreshData-com.aspose.diagram.CalculateOptions-}
```
public void refreshData(CalculateOptions options)
```


シェイプのテキストやその他を変更したときに、xform、connection、geom を含むシェイプの位置を更新します。シェイプのテキストなどのデータを取得し、シェイプの位置を計算します。このメソッドはシェイプのデータを更新するためだけに使用されます。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| options | [CalculateOptions](../../com.aspose.diagram/calculateoptions) |  |

### replaceText(String text, String replaceText) {#replaceText-java.lang.String-java.lang.String-}
```
public void replaceText(String text, String replaceText)
```


シェイプのテキスト文字列を置換します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| テキスト | java.lang.String |  |
| replaceText | java.lang.String |  |

### sendBackward() {#sendBackward--}
```
public void sendBackward()
```


シェイプを z オーダーで 1 つ後ろに移動させます。

### sendToBack() {#sendToBack--}
```
public void sendToBack()
```


シェイプを z オーダーの最背面に移動させます。

### setAngle(double angle) {#setAngle-double-}
```
public void setAngle(double angle)
```


シェイプの新しい角度を設定します。角度の単位はラジアンです。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 角度 | double | ラジアン単位の新しい角度です（度ではありません）。double. |

### setClippingPath(String value) {#setClippingPath-java.lang.String-}
```
public void setClippingPath(String value)
```


このプロパティの説明については、[getClippingPath()](../../com.aspose.diagram/shape\#getClippingPath--) を参照してください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setConnectorJumpValue(int code, int style) {#setConnectorJumpValue-int-int-}
```
public void setConnectorJumpValue(int code, int style)
```


コネクタのジャンプコード値とジャンプスタイル値を設定します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| コード | int | ジャンプコード値 |
| スタイル | int | ジャンプコードスタイル |

### setConnectorsType(int type) {#setConnectorsType-int-}
```
public void setConnectorsType(int type)
```


コネクタのタイプを設定

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 型 | int | コネクタのタイプ値 |

### setContainerProperties(ContainerProperties value) {#setContainerProperties-com.aspose.diagram.ContainerProperties-}
```
public void setContainerProperties(ContainerProperties value)
```


このプロパティの説明については、[getContainerProperties()](../../com.aspose.diagram/shape\#getContainerProperties--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [ContainerProperties](../../com.aspose.diagram/containerproperties) |  |

### setData1(String value) {#setData1-java.lang.String-}
```
public void setData1(String value)
```


このプロパティの説明については、[getData1()](../../com.aspose.diagram/shape\#getData1--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setData2(String value) {#setData2-java.lang.String-}
```
public void setData2(String value)
```


このプロパティの説明については、[getData2()](../../com.aspose.diagram/shape\#getData2--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setData3(String value) {#setData3-java.lang.String-}
```
public void setData3(String value)
```


このプロパティの説明については、[getData3()](../../com.aspose.diagram/shape\#getData3--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setDel(int value) {#setDel-int-}
```
public void setDel(int value)
```


このプロパティの説明については、[getDel()](../../com.aspose.diagram/shape\#getDel--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setDiagram(Diagram value) {#setDiagram-com.aspose.diagram.Diagram-}
```
public void setDiagram(Diagram value)
```


このプロパティの説明については、[getDiagram()](../../com.aspose.diagram/shape\#getDiagram--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [Diagram](../../com.aspose.diagram/diagram) |  |

### setEvent(Event value) {#setEvent-com.aspose.diagram.Event-}
```
public void setEvent(Event value)
```


このプロパティの説明については、[getEvent()](../../com.aspose.diagram/shape\#getEvent--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [Event](../../com.aspose.diagram/event) |  |

### setFillStyle(StyleSheet value) {#setFillStyle-com.aspose.diagram.StyleSheet-}
```
public void setFillStyle(StyleSheet value)
```


このプロパティの説明については、[getFillStyle()](../../com.aspose.diagram/shape\#getFillStyle--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setHeight(double height) {#setHeight-double-}
```
public void setHeight(double height)
```


シェイプの新しい高さを設定します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 高さ | double | 新しい高さdouble. |

### setID(long value) {#setID-long-}
```
public void setID(long value)
```


このプロパティの説明については、[getID()](../../com.aspose.diagram/shape\#getID--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | long |  |

### setLineStyle(StyleSheet value) {#setLineStyle-com.aspose.diagram.StyleSheet-}
```
public void setLineStyle(StyleSheet value)
```


このプロパティの説明については、[getLineStyle()](../../com.aspose.diagram/shape\#getLineStyle--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setMaster(Master value) {#setMaster-com.aspose.diagram.Master-}
```
public void setMaster(Master value)
```


このプロパティの説明については、[getMaster()](../../com.aspose.diagram/shape\#getMaster--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [Master](../../com.aspose.diagram/master) |  |

### setMasterShape(Shape value) {#setMasterShape-com.aspose.diagram.Shape-}
```
public void setMasterShape(Shape value)
```


このプロパティの説明については、[getMasterShape()](../../com.aspose.diagram/shape\#getMasterShape--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


このプロパティの説明については、[getName()](../../com.aspose.diagram/shape\#getName--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setNameU(String value) {#setNameU-java.lang.String-}
```
public void setNameU(String value)
```


このプロパティの説明については、[getNameU()](../../com.aspose.diagram/shape\#getNameU--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.lang.String |  |

### setPage(Page value) {#setPage-com.aspose.diagram.Page-}
```
public void setPage(Page value)
```


このプロパティの説明については、[getPage()](../../com.aspose.diagram/shape\#getPage--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [Page](../../com.aspose.diagram/page) |  |

### setParentShape(Shape value) {#setParentShape-com.aspose.diagram.Shape-}
```
public void setParentShape(Shape value)
```


このプロパティの説明については、[getParentShape()](../../com.aspose.diagram/shape\#getParentShape--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [Shape](../../com.aspose.diagram/shape) |  |

### setPresetTheme(int value) {#setPresetTheme-int-}
```
public void setPresetTheme(int value)
```


このシェイプにプリセットテーマを適用します

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setPresetThemeQuickStyle(int value) {#setPresetThemeQuickStyle-int-}
```
public void setPresetThemeQuickStyle(int value)
```


このシェイプにプリセットテーマバリアントのクイックスタイルを適用します

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setPresetThemeStyleMatrics(int styleIndex, int colorIndex) {#setPresetThemeStyleMatrics-int-int-}
```
public void setPresetThemeStyleMatrics(int styleIndex, int colorIndex)
```


このシェイプにプリセットテーマバリアントのクイックスタイルを適用します。シェイプスタイルのドロップダウンリストにあるテーマスタイルオプションのように

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| styleIndex | int | スタイル行列の行 |
| colorIndex | int | スタイル行列の列 |

### setPresetThemeVariant(int value) {#setPresetThemeVariant-int-}
```
public void setPresetThemeVariant(int value)
```


このシェイプにプリセットテーマバリアントを適用します

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setProps(PropCollection value) {#setProps-com.aspose.diagram.PropCollection-}
```
public void setProps(PropCollection value)
```


このプロパティの説明については、[getProps()](../../com.aspose.diagram/shape\#getProps--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [PropCollection](../../com.aspose.diagram/propcollection) |  |

### setText(Text value) {#setText-com.aspose.diagram.Text-}
```
public void setText(Text value)
```


このプロパティの説明については、[getText()](../../com.aspose.diagram/shape\#getText--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [Text](../../com.aspose.diagram/text) |  |

### setTextStyle(StyleSheet value) {#setTextStyle-com.aspose.diagram.StyleSheet-}
```
public void setTextStyle(StyleSheet value)
```


このプロパティの説明については、[getTextStyle()](../../com.aspose.diagram/shape\#getTextStyle--)をご覧ください

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [StyleSheet](../../com.aspose.diagram/stylesheet) |  |

### setTwoD(boolean value) {#setTwoD-boolean-}
```
public void setTwoD(boolean value)
```


このプロパティの説明については、[getTwoD()](../../com.aspose.diagram/shape\#getTwoD--)をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | boolean |  |

### setType(int value) {#setType-int-}
```
public void setType(int value)
```


このプロパティの説明については、[getType()](../../com.aspose.diagram/shape\#getType--)をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | int |  |

### setUniqueID(UUID value) {#setUniqueID-java.util.UUID-}
```
public void setUniqueID(UUID value)
```


このプロパティの説明については、[getUniqueID()](../../com.aspose.diagram/shape\#getUniqueID--)をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 値 | java.util.UUID |  |

### setWidth(double width) {#setWidth-double-}
```
public void setWidth(double width)
```


シェイプの新しい幅を設定します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| width | double | 新しい widthdouble。 |

### setXForm(XForm value) {#setXForm-com.aspose.diagram.XForm-}
```
public void setXForm(XForm value)
```


このプロパティの説明については、[getXForm()](../../com.aspose.diagram/shape\#getXForm--)をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [XForm](../../com.aspose.diagram/xform) |  |

### setXForm1D(XForm1D value) {#setXForm1D-com.aspose.diagram.XForm1D-}
```
public void setXForm1D(XForm1D value)
```


このプロパティの説明については、[getXForm1D()](../../com.aspose.diagram/shape\#getXForm1D--)をご覧ください。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| value | [XForm1D](../../com.aspose.diagram/xform1d) |  |

### toHTML(InputStream stream, HTMLSaveOptions options) {#toHTML-java.io.InputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(InputStream stream, HTMLSaveOptions options)
```


シェイプの HTML を作成し、指定された形式でストリームに保存します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ストリーム | java.io.InputStream | 出力ストリーム。 |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | 追加の HTML 作成オプション |

### toHTML(OutputStream stream, HTMLSaveOptions options) {#toHTML-java.io.OutputStream-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(OutputStream stream, HTMLSaveOptions options)
```


シェイプの HTML を作成し、指定された形式でストリームに保存します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ストリーム | java.io.OutputStream | 出力ストリーム。 |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | 追加の HTML 作成オプション |

### toHTML(String fileName, HTMLSaveOptions options) {#toHTML-java.lang.String-com.aspose.diagram.HTMLSaveOptions-}
```
public void toHTML(String fileName, HTMLSaveOptions options)
```


HTML を作成し、ファイルに保存します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| fileName | java.lang.String | 完全パスを含むファイル名。 |
| options | [HTMLSaveOptions](../../com.aspose.diagram/htmlsaveoptions) | HTML 保存オプション |

### toImage(InputStream stream, ImageSaveOptions options) {#toImage-java.io.InputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(InputStream stream, ImageSaveOptions options)
```


シェイプの画像を作成し、指定された形式でストリームに保存します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ストリーム | java.io.InputStream | 出力ストリーム。 |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | 追加の画像作成オプション |

### toImage(OutputStream stream, ImageSaveOptions options) {#toImage-java.io.OutputStream-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(OutputStream stream, ImageSaveOptions options)
```


シェイプの画像を作成し、指定された形式でストリームに保存します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ストリーム | java.io.OutputStream | 出力ストリーム。 |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | 追加の画像作成オプション |

### toImage(String imageFile, ImageSaveOptions options) {#toImage-java.lang.String-com.aspose.diagram.ImageSaveOptions-}
```
public void toImage(String imageFile, ImageSaveOptions options)
```


シェイプ画像を作成し、ファイルに保存します。ファイル名の拡張子が画像の形式を決定します。

画像の形式はファイル名の拡張子で指定します。たとえば "myfile.png" と指定すると、画像は PNG 形式で保存されます。認識されるファイル拡張子は次のとおりです: .bmp、.gif、.png、.jpg、.jpeg、.tiff、.tif、.emf。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| imageFile | java.lang.String | 完全パスを含む画像ファイル名。 |
| options | [ImageSaveOptions](../../com.aspose.diagram/imagesaveoptions) | 追加の画像作成オプション |

### toPdf(InputStream stream) {#toPdf-java.io.InputStream-}
```
public void toPdf(InputStream stream)
```


シェイプの PDF を作成し、ストリームに保存します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ストリーム | java.io.InputStream | 出力ストリーム。 |

### toPdf(OutputStream stream) {#toPdf-java.io.OutputStream-}
```
public void toPdf(OutputStream stream)
```


シェイプの PDF を作成し、ストリームに保存します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ストリーム | java.io.OutputStream | 出力ストリーム。 |

### toPdf(String fileName) {#toPdf-java.lang.String-}
```
public void toPdf(String fileName)
```


シェイプを PDF ファイルに保存します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| fileName | java.lang.String | 完全パスを含む PDF ファイル名 |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toSvg(String fileName, SVGSaveOptions options) {#toSvg-java.lang.String-com.aspose.diagram.SVGSaveOptions-}
```
public void toSvg(String fileName, SVGSaveOptions options)
```


シェイプを SVG ファイルに保存します。

**Parameters:**
| パラメータ | 型 | 説明 |
| --- | --- | --- |
| fileName | java.lang.String | 完全パスを含む SVG ファイル名 |
| options | [SVGSaveOptions](../../com.aspose.diagram/svgsaveoptions) | SVG 保存オプション |

### ungroup() {#ungroup--}
```
public void ungroup()
```


シェイプのグループ解除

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

