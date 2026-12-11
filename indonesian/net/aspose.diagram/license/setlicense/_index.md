---
title: "License.SetLicense"
second_title: "Referensi API Aspose.Diagram untuk .NET"
description: "Metode License. Mengaktifkan lisensi komponen"
type: docs
url: /id/net/aspose.diagram/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

Melisensikan komponen.

```csharp
public void SetLicense(string licenseName)
```

## Catatan

Mencoba menemukan lisensi di lokasi berikut:

1. Jalur eksplisit.

2. Folder assembly komponen.

3. Folder assembly pemanggil klien.

4. Folder assembly entri.

5. Sumber daya tersemat di assembly pemanggil klien.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Jalur eksplisit.

2. Sumber daya tersemat di assembly pemanggil klien.

2. Folder file jar komponen.

## Contoh

Dalam contoh ini, akan dilakukan upaya untuk menemukan file lisensi bernama MyLicense.lic di folder yang berisi komponen, di folder yang berisi assembly pemanggil, di folder assembly entri, dan kemudian di sumber daya tersemat dari assembly pemanggil.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

file jar komponen:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

Bisa berupa nama file lengkap atau singkat atau nama sumber daya tersemat. Gunakan string kosong untuk beralih ke mode evaluasi.

### Lihat Juga

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)

---

## SetLicense(Stream) {#setlicense}

Melisensikan komponen.

```csharp
public void SetLicense(Stream stream)
```

| Parameter | Type | Deskripsi |
| --- | --- | --- |
| stream | Stream | Aliran yang berisi lisensi. |

## Catatan

Gunakan metode ini untuk memuat lisensi dari aliran.

## Contoh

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

### Lihat Juga

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)


