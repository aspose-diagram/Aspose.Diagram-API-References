---
title: "クラス図"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Diagram クラス。Visio オブジェクト階層のルート要素"
type: docs
url: /ja/net/aspose.diagram/diagram/
---
## Diagram class

Visio オブジェクト階層のルート要素。

```csharp
public class Diagram : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Diagram](diagram/#constructor)() | デフォルトコンストラクタです。 |
| [Diagram](diagram/#constructor_1)(Stream) | 公開クラスコンストラクタ、ストリームから図面をロードします。 |
| [Diagram](diagram/#constructor_4)(string) | 公開クラスコンストラクタ、ファイルから図面をロードします。 |
| [Diagram](diagram/#constructor_2)(Stream, LoadFileFormat) | 公開クラスコンストラクタ、事前定義された形式を使用してストリームから図面をロードします。 |
| [Diagram](diagram/#constructor_3)(Stream, LoadOptions) | 公開クラスコンストラクタ、事前定義されたロードファイルオプションを使用してストリームから図面をロードします。 |
| [Diagram](diagram/#constructor_5)(string, LoadFileFormat) | 公開クラスコンストラクタ、事前定義された形式を使用してファイルから図面をロードします。 |
| [Diagram](diagram/#constructor_6)(string, LoadOptions) | 公開クラスコンストラクタ、事前定義されたロードファイルオプションを使用してファイルから図面をロードします。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [ActivePage](../../aspose.diagram/diagram/activepage/) { get; } | アクティブページを指定します |
| [Buildnum](../../aspose.diagram/diagram/buildnum/) { get; set; } | ドキュメント作成に使用された Visio インスタンスのビルド番号です。 |
| [Colors](../../aspose.diagram/diagram/colors/) { get; } | 文書のカラーテーブルが含まれています。各文書には 1 つのカラーテーブルがあり、シェイプ、テキスト、レイヤーなどのオブジェクトに適用できる 24 の標準色が一覧表示されます。 |
| [DataConnections](../../aspose.diagram/diagram/dataconnections/) { get; } | ドキュメントの DataConnection 要素を含みます。 |
| [DataRecordSets](../../aspose.diagram/diagram/datarecordsets/) { get; } | Document オブジェクトに関連付けられた DataRecordset オブジェクトのコレクションです。 |
| [DocLangID](../../aspose.diagram/diagram/doclangid/) { get; set; } | Microsoft Office 2010 言語設定でユーザーが指定したユーザーインターフェイス言語の一意の ID です。 |
| [DocumentProps](../../aspose.diagram/diagram/documentprops/) { get; } | ドキュメントのタイトル、作者などのプロパティ要素を含みます。 |
| [DocumentSettings](../../aspose.diagram/diagram/documentsettings/) { get; } | ドキュメント設定を指定する要素を含みます。 |
| [DocumentSheet](../../aspose.diagram/diagram/documentsheet/) { get; } | ドキュメントの ShapeSheet 構造を指定します。 |
| [EmailRoutingData](../../aspose.diagram/diagram/emailroutingdata/) { get; set; } | ドキュメント用の MIME（Multipurpose Internet Mail Extensions）エンコードされた MAPI 電子メールルーティングスリップを含みます。 |
| [EventItems](../../aspose.diagram/diagram/eventitems/) { get; } | オブジェクトが応答すべき各イベントに対する EventItem 要素を含みます。 |
| [FontDirs](../../aspose.diagram/diagram/fontdirs/) { set; } | フォント フォルダーのパスを示します |
| [Fonts](../../aspose.diagram/diagram/fonts/) { get; } | Font 要素のコレクションを含みます |
| [HeaderFooter](../../aspose.diagram/diagram/headerfooter/) { get; } | ドキュメントのヘッダーとフッターの要素を含みます。 |
| [InterruptMonitor](../../aspose.diagram/diagram/interruptmonitor/) { get; set; } | 割り込みモニターを取得および設定します。 |
| [Key](../../aspose.diagram/diagram/key/) { get; set; } | ドキュメントが Visio の外部で変更されたかどうかを示します。存在する場合、Visio はファイルの内容を完全にテストします。Visio の外部で作成したファイルについては省略してください。 |
| [Masters](../../aspose.diagram/diagram/masters/) { get; } | マスター オブジェクトのコレクションです。 |
| [Metric](../../aspose.diagram/diagram/metric/) { get; set; } | 図面でメートル法単位を使用するかどうか。メートル法単位を使用する場合はこの属性を True（1）に設定し、英語単位を使用する場合は False（0）に設定します。 |
| [Pages](../../aspose.diagram/diagram/pages/) { get; } | ページ オブジェクトのコレクションです。 |
| [RibbonX](../../aspose.diagram/diagram/ribbonx/) { get; set; } | リボン ユーザーインターフェイスをカスタマイズするためにドキュメントに渡される Ribbon XML 文字列です。 |
| [SolutionXMLs](../../aspose.diagram/diagram/solutionxmls/) { get; } | XML 値。 |
| [Start](../../aspose.diagram/diagram/start/) { get; set; } | ドキュメントが Visio の外部で変更されたかどうかを示します。存在する場合、Visio はファイルの内容を完全にテストします。Visio の外部で作成したファイルについては省略してください。 |
| [StyleSheets](../../aspose.diagram/diagram/stylesheets/) { get; } | コレクションの StyleSheet オブジェクトです。 |
| [UserCustomUI](../../aspose.diagram/diagram/usercustomui/) { get; set; } | ドキュメントに渡され、クイックアクセスツールバーまたはリボンをカスタマイズするための Ribbon XML 文字列です。 |
| [Validation](../../aspose.diagram/diagram/validation/) { get; } | ドキュメントの図表検証に関する情報を保存します。 |
| [VbaProject](../../aspose.diagram/diagram/vbaproject/) { get; } | VbaProject[`VbaProject`](./vbaproject/) を取得します。 |
| [VbProjectData](../../aspose.diagram/diagram/vbprojectdata/) { get; set; } | MIME（Multipurpose Internet Mail Extensions）エンコード形式で、Microsoft Visual Basic for Applications プロジェクト データを含みます。 |
| [Version](../../aspose.diagram/diagram/version/) { get; set; } | Visio インスタンスのバージョン番号です。Microsoft Visio 2010 = 14。 |
| [Windows](../../aspose.diagram/diagram/windows/) { get; } | ドキュメントの Window 要素を含みます。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster)(Diagram, string) | マスターの Name または NameU によって、ソース ダイアグラムからマスターをダイアグラムに追加します。 |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_1)(Stream, int) | マスターの ID によって、テンプレート ストリームからマスターをダイアグラムに追加します。 |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_2)(Stream, string) | マスターの Name または NameU によって、テンプレート ストリームからマスターをダイアグラムに追加します。 |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_3)(string, int) | マスターの ID によって、テンプレート ファイルからマスターをダイアグラムに追加します。 |
| [AddMaster](../../aspose.diagram/diagram/addmaster/#addmaster_4)(string, string) | マスターの Name または NameU によって、テンプレート ファイルからマスターをダイアグラムに追加します。 |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape)(Shape, string, int) | マスターで作成されたシェイプを特定のページに追加します。 |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_2)(double, double, string, int) | 定義された PinX と PinY を持つページ上にマスターで作成されたシェイプを追加します。 |
| [AddShape](../../aspose.diagram/diagram/addshape/#addshape_1)(double, double, double, double, string, int) | 定義された PinX、PinY、幅、そして高さを持つページ上にマスターで作成されたシェイプを追加します。 |
| [Combine](../../aspose.diagram/diagram/combine/)(Diagram) | 別の Diagram オブジェクトと結合します。 |
| [CopyTheme](../../aspose.diagram/diagram/copytheme/)(Diagram) | ソース Diagram からテーマをコピーします。 |
| [Dispose](../../aspose.diagram/diagram/dispose/)() | アンマネージド リソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [GetDefaultFontDir](../../aspose.diagram/diagram/getdefaultfontdir/)() | デフォルト フォント フォルダーのパスを取得します |
| [GetUnusedStyles](../../aspose.diagram/diagram/getunusedstyles/)() | 未使用のスタイルを取得します |
| [HasHiddenInfo](../../aspose.diagram/diagram/hashiddeninfo/)() | このダイアグラムに非表示情報があるかどうかを示します。 |
| [Layout](../../aspose.diagram/diagram/layout/)(LayoutOptions) | ダイアグラムのすべてのページのシェイプを配置し、またはコネクタの経路を再設定します。 |
| [Print](../../aspose.diagram/diagram/print/#print)() | ドキュメント全体をデフォルト プリンタに印刷します。 |
| [Print](../../aspose.diagram/diagram/print/#print_2)(PrinterSettings) |  |
| [Print](../../aspose.diagram/diagram/print/#print_1)(PrintSaveOptions) | ドキュメント全体をデフォルト プリンタに印刷します。 |
| [Print](../../aspose.diagram/diagram/print/#print_6)(string) | 標準（ユーザー インターフェイスなし）印刷コントローラを使用して、指定されたプリンタにドキュメント全体を印刷します。 |
| [Print](../../aspose.diagram/diagram/print/#print_3)(PrinterSettings, PrintSaveOptions) |  |
| [Print](../../aspose.diagram/diagram/print/#print_4)(PrinterSettings, string) | 標準（ユーザー インターフェイスなし）印刷コントローラとドキュメント名を使用して、指定されたプリンタ設定に従ってドキュメントを印刷します。 |
| [Print](../../aspose.diagram/diagram/print/#print_7)(string, PrintSaveOptions) | 標準（ユーザー インターフェイスなし）印刷コントローラを使用して、指定されたプリンタにドキュメント全体を印刷します。 |
| [Print](../../aspose.diagram/diagram/print/#print_8)(string, string) | 標準（ユーザー インターフェイスなし）印刷コントローラとドキュメント名を使用してドキュメントを印刷します。 |
| [Print](../../aspose.diagram/diagram/print/#print_5)(PrinterSettings, string, PrintSaveOptions) | 標準（ユーザー インターフェイスなし）印刷コントローラとドキュメント名を使用して、指定されたプリンタ設定に従ってドキュメントを印刷します。 |
| [Print](../../aspose.diagram/diagram/print/#print_9)(string, string, PrintSaveOptions) | 標準（ユーザー インターフェイスなし）印刷コントローラとドキュメント名を使用してドキュメントを印刷します。 |
| [Refresh](../../aspose.diagram/diagram/refresh/)() | Diagram 内のすべての DataRecordSet に対して Refresh メソッドを呼び出します。 |
| [RemoveHiddenInformation](../../aspose.diagram/diagram/removehiddeninformation/)(int) | 未使用情報を削除します |
| [RemoveMacro](../../aspose.diagram/diagram/removemacro/)() | このダイアグラムから VBA/マクロを削除します。 |
| [Save](../../aspose.diagram/diagram/save/#save)(Stream, SaveFileFormat) | ダイアグラム データをストリームに保存します。 |
| [Save](../../aspose.diagram/diagram/save/#save_1)(Stream, SaveOptions) | 指定された保存オプションを使用して、図をストリームに保存します。 |
| [Save](../../aspose.diagram/diagram/save/#save_2)(string, SaveFileFormat) | 図データをファイルに保存します。 |
| [Save](../../aspose.diagram/diagram/save/#save_3)(string, SaveOptions) | 指定された保存オプションを使用して、ドキュメントをファイルに保存します。 |
| static [Export](../../aspose.diagram/diagram/export/#export)(Stream, Stream) | vsd ストリームから vdw ストリーム形式へ図をエクスポートします。まだ実装されていません。 |
| static [Export](../../aspose.diagram/diagram/export/#export_1)(Stream, string) | vsd ストリームから *.vdw ファイル形式へ図をエクスポートします。まだ実装されていません。 |
| static [Export](../../aspose.diagram/diagram/export/#export_2)(string, Stream) | vsd ファイルから vdw ストリーム形式へ図をエクスポートします。まだ実装されていません。 |
| static [Export](../../aspose.diagram/diagram/export/#export_3)(string, string) | vsd から vdw 形式へ図をエクスポートします。まだ実装されていません。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


