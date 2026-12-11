---
title: "DigitalSignature.DigitalSignature"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "DigitalSignature 생성자. digitalSignature의 생성자입니다. .Net 구현을 사용합니다"
type: docs
url: /ko/net/aspose.diagram.digitalsignatures/digitalsignature/digitalsignature/
---
## DigitalSignature(X509Certificate2, string, DateTime) {#constructor_1}

digitalSignature 생성자. .Net 구현을 사용합니다.

```csharp
public DigitalSignature(X509Certificate2 certificate, string comments, DateTime signTime)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 인증서 | X509Certificate2 | 문서 서명에 사용된 인증서 객체. |
| 주석 | 문자열 | 서명의 목적. |
| signTime | DateTime | 문서가 서명된 UTC 시간. |

## 예제

다음 예제는 디지털 서명을 만드는 방법을 보여줍니다.

```csharp
[C#]
//서명 컬렉션에는 서명에 필요한 하나 이상의 서명이 포함됩니다.
DigitalSignatureCollection dsc = new DigitalSignatureCollection();
//인증서는 개인 키를 포함해야 하며, 인증서 파일이나 Windows 인증서 컬렉션에서 구성될 수 있습니다.
//123456은 인증서 비밀번호입니다.
X509Certificate2 cert = new X509Certificate2("mykey2.pfx", "123456");
DigitalSignature ds = new DigitalSignature(cert, "test for sign", DateTime.Now);
dsc.Add(ds);
Workbook wb = new Workbook();
//모든 서명을 워크북에 설정합니다.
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

### 또 보기

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)

---

## DigitalSignature(byte[], string, string, DateTime) {#constructor}

digitalSignature 생성자. Bouncy Castle 구현을 사용합니다.

```csharp
public DigitalSignature(byte[] rawData, string password, string comments, DateTime signTime)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| rawData | Byte[] | X.509 인증서 데이터가 포함된 바이트 배열. |
| 비밀번호 | 문자열 | X.509 인증서 데이터에 접근하기 위해 필요한 비밀번호. |
| 주석 | 문자열 | 서명의 목적. |
| signTime | DateTime | 문서가 서명된 UTC 시간. |

### 또 보기

* class [DigitalSignature](../)
* namespace [Aspose.Diagram.DigitalSignatures](../../digitalsignature/)
* assembly [Aspose.Diagram](../../../)


