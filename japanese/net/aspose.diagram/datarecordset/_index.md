---
title: "クラス DataRecordSet"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.DataRecordSet クラス。Microsoft Visio のデータベースからクエリされたデータを保存、更新し、公開します。"
type: docs
url: /ja/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Microsoft Visio でデータベースから照会されたデータを保存、書式設定、更新、公開します。

```csharp
public class DataRecordSet
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [DataRecordSet](datarecordset/)() | コンストラクタ。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | ADO レコードセット用のクラシック XML スキーマに準拠し、データレコードセットのデータを記述する XML が含まれています。 |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | 親の DataRecordset 要素の列と、ユーザーインターフェイスで最後に成功した自動リンク操作から取得したシェイプ データ アイテムを比較するルールを定義します。 |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Visio が生成し、データレコードセットのプロパティに基づくチェックサム値です。この属性を 0 に設定してください。Visio は実行時にこの値を再計算します。 |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | データソースからデータをクエリするために使用されるコマンド文字列です。 |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | 関連付けられた DataConnection オブジェクトの接続 ID です。XML データソースには存在しません。 |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | データレコードセット内のすべての DataColumn 要素が含まれています。 |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | ドキュメント内で一意のデータレコードセット ID です。 |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | データレコードセットの表示名（または「フレンドリーネーム」）です。 |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | 次に利用可能な Visio 行 ID です。 |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | データレコードセットに適用するオプションです。可能な値は、以下の表に示されたものの 1 つ以上の組み合わせです。 |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | データレコードセット内の 1 つ以上の主キー列を識別します。 |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | データレコードセットが更新された後、競合状態にあるシェイプにリンクされた行を示します。RowID - データレコードセットが更新された後、競合状態にあるシェイプにリンクされた行を示します。ShapeID - 競合に関与するシェイプのシェイプ ID。PageID - 競合に関与するシェイプのページ ID。 |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Visio がデータレコードセットを自動的に更新する頻度（分単位）。この値は 1 以上でなければなりません。 |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | データ調整ユーザーインターフェイスを無効にするかどうか。True (1) は UI を無効にし、False (0) は UI を有効にします。 |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | データレコードセットが更新されたとき、データにリンクされたシェイプのシェイプデータ項目に対するユーザーの変更を上書きするかどうか。 |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | シェイプがコピーまたはカットされたときのシェイプデータリンクの取り扱いを定義します。1 は対象シェイプの既存リンクを置き換え、0 は既存リンクを保持します。この属性が存在しない場合、Visio はコピーまたはカット時にリンクを置き換えるかどうかユーザーに尋ねます。 |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | データレコードセットの行をシェイプにマッピングします。RowID - データレコードセット内で一意の行 ID。ShapeID - RowID で識別されたデータレコードセットの行にリンクされたシェイプのシェイプ ID。PageID - RowID で識別されたデータレコードセットの行にリンクされたシェイプのページ ID。 |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | データレコードセットの行順序を主キーとして使用するかどうか。行 ID が行順序で決定される場合は True (1)、データレコードセットの主キー列の値で決定される場合は False (0)。 |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | データレコードセットが最後に更新された日時。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | 接続された（XMLベースでない）DataRecordsetに関連付けられたクエリ文字列を実行し、クエリによって返されたデータソースからの新しいデータでリンクされたシェイプを更新します。 |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | 接続された（XMLベースでない）DataRecordsetに関連付けられたクエリ文字列を実行し、クエリによって返されたデータソースからの新しいデータでリンクされたシェイプを更新します。 |

### 関連項目

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


