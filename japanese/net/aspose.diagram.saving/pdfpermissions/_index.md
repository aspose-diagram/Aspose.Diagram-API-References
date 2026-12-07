---
title: "列挙体 PdfPermissions"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "Aspose.Diagram.Saving.PdfPermissions 列挙体。PDF ドキュメントに対するユーザー権限を指定します。"
type: docs
url: /ja/net/aspose.diagram.saving/pdfpermissions/
---
## PdfPermissions enumeration

PDF ドキュメントのユーザー権限を指定します。

```csharp
[Flags]
public enum PdfPermissions
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| DisallowAll | `0` | PDF ドキュメント上のすべての操作を禁止します。これがデフォルト値です。 |
| Printing | `4` | ドキュメントの印刷を許可します。 |
| ModifyContents | `8` | ドキュメントの内容の変更を許可します。 |
| ContentCopy | `10` | ドキュメントからテキストやグラフィックをコピーまたは抽出することを許可します。アクセシビリティ目的の抽出も含まれます。 |
| ModifyAnnotations | `20` | テキスト注釈の追加または変更を許可します。RC4 40 ビット暗号化を使用する場合、このオプションはフォームフィールドへの入力も許可します。 |
| FillIn | `100` | フォームへの入力とドキュメントへの署名を許可します。RC4 40 ビット暗号化を使用する場合、このオプションは無視され、ModifyAnnotations が設定されているときは常にフォームへの入力が許可されます。 |
| ContentCopyForAccessibility | `200` | 障害者向けのアクセシビリティ支援やその他の目的でテキストとグラフィックの抽出を許可します。RC4 40 ビット暗号化を使用する場合、このオプションは無視され、ContentCopy が設定されているときはアクセシビリティが許可されます。 |
| DocumentAssembly | `400` | ドキュメントの組み立てを許可します：ページの挿入、回転、削除や、ブックマークやサムネイル画像などのナビゲーション要素の作成。RC4 40 ビット暗号化を使用する場合、このオプションは無視され、ModifyContents が設定されているときはドキュメントの組み立てが許可されます。 |
| HighResolutionPrinting | `804` | 可能な限り最高解像度でドキュメントの印刷を許可します。RC4 40 ビット暗号化を使用する場合、このオプションは無視され、Printing が設定されているときは高解像度印刷が許可されます。 |
| AllowAll | `FFFF` | PDF ドキュメント上のすべての操作を許可します。 |

### 関連項目

* namespace [Aspose.Diagram.Saving](../../aspose.diagram.saving/)
* assembly [Aspose.Diagram](../../)


