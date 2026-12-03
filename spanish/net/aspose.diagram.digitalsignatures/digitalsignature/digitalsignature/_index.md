---
title: "DigitalSignature.DigitalSignature"
second_title: "Referencia de API de Aspose.Diagram para .NET"
description: "Constructor DigitalSignature. Constructor de digitalSignature. Usa la implementación .Net"
type: docs
url: /es/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

Constructor de digitalSignature. Utiliza la implementación .Net.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| certificado | X509Certificate2 | Objeto Certificate que se utilizó para firmar el documento. |
| comentarios | String | El propósito de la firma. |
| signTime | DateTime | La hora UTC cuando se firmó el documento. |

## Ejemplos

El siguiente ejemplo muestra cómo crear una firma digital.

```csharp
[C#]
//La colección de firmas contiene una o más firmas necesarias para firmar
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//El certificado debe contener una clave privada, puede construirse a partir de un archivo de certificado o de la colección de certificados de Windows.
//123456 es la contraseña del certificado
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//establecer todas las firmas en el libro de trabajo
wb.SetDigitalSignature(dsc);
wb.Save(@"newfile.xlsx");


[Visual Basic]
'signature collection contains one or more signature needed to sign
Dim dsc As DigitalSignatureCollection = New DigitalSignatureCollection()
'The cert must contain private key, it can be contructed from cert file or windows certificate collection.
Dim cert As X509Certificate2 = New X509Certificate2("mykey2.pfx", "123456")
'create a signature with certificate, sign purpose and sign time
Dim ds As DigitalSignature = New DigitalSignature(cert, "test for sign", DateTime.Now)
dsc.Add(ds)
Dim wb As Workbook = New Workbook()
'set all signatures to workbook
wb.SetDigitalSignature(dsc)
wb.Save("newfile.xlsx")
```

### Ver también

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

Constructor de digitalSignature. Utiliza la implementación Bouncy Castle.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rawData | Byte[] | Una matriz de bytes que contiene datos de un certificado X.509. |
| password | String | La contraseña requerida para acceder a los datos del certificado X.509. |
| comentarios | String | El propósito de la firma. |
| signTime | DateTime | La hora UTC cuando se firmó el documento. |

### Ver también

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


