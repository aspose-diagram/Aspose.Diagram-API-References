---
title: "License.SetLicense"
second_title: "Aspose.Diagram for .NET API リファレンス"
description: "License メソッド。コンポーネントにライセンスを付与します"
type: docs
url: /ja/net/aspose.diagram/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

コンポーネントにライセンスを付与します。

```csharp
public void SetLicense(string licenseName)
```

## 備考

次の場所でライセンスを検索しようとします：

1. 明示的なパス。

2. コンポーネント アセンブリのフォルダー。

3. クライアントの呼び出しアセンブリのフォルダー。

4. エントリ アセンブリのフォルダー。

5. クライアントの呼び出しアセンブリに埋め込まれたリソース。

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. 明示的なパス。

2. クライアントの呼び出しアセンブリに埋め込まれたリソース。

2. コンポーネント JAR ファイルのフォルダー。

## 例

この例では、コンポーネントが含まれるフォルダー、呼び出しアセンブリが含まれるフォルダー、エントリ アセンブリのフォルダー、そして呼び出しアセンブリの埋め込みリソースの順に、MyLicense.lic という名前のライセンス ファイルを探すことを試みます。

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

コンポーネント JAR ファイル：

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

完全または短いファイル名、または埋め込みリソースの名前にできます。空文字列を使用して評価モードに切り替えます。

### 関連項目

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)

---

## SetLicense(Stream) {#setlicense}

コンポーネントにライセンスを付与します。

```csharp
public void SetLicense(Stream stream)
```

| Parameter | Type | 説明 |
| --- | --- | --- |
| ストリーム | ストリーム | ライセンスを含むストリーム。 |

## 備考

このメソッドを使用してストリームからライセンスをロードします。

## 例

```csharp
[C#]

License license = new License();
license.SetLicense(myStream);


[Visual Basic]

Dim license as License = new License
license.SetLicense(myStream)

License license = new License();
license.setLicense(myStream);
```

### 関連項目

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)


