---
title: "License.SetLicense"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "License 메서드. 구성 요소에 라이선스를 적용합니다"
type: docs
url: /ko/net/aspose.diagram/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

구성 요소에 라이선스를 적용합니다.

```csharp
public void SetLicense(string licenseName)
```

## 비고

다음 위치에서 라이선스를 찾으려고 시도합니다:

1. 명시적 경로.

2. 구성 요소 어셈블리 폴더.

3. 클라이언트 호출 어셈블리 폴더.

4. 엔트리 어셈블리 폴더.

5. 클라이언트 호출 어셈블리의 임베디드 리소스.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. 명시적 경로.

2. 클라이언트 호출 어셈블리의 임베디드 리소스.

2. 구성 요소 jar 파일 폴더.

## 예제

이 예제에서는 MyLicense.lic 라는 라이선스 파일을 구성 요소가 포함된 폴더, 호출 어셈블리가 포함된 폴더, 엔트리 어셈블리 폴더에서 찾은 다음 호출 어셈블리의 임베디드 리소스에서 찾으려고 시도합니다.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

구성 요소 jar 파일:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

전체 파일 이름이든 짧은 파일 이름이든 임베디드 리소스 이름이든 사용할 수 있습니다. 빈 문자열을 사용하면 평가 모드로 전환됩니다.

### 또 보기

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)

---

## SetLicense(Stream) {#setlicense}

구성 요소에 라이선스를 적용합니다.

```csharp
public void SetLicense(Stream stream)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 스트림 | 스트림 | 라이선스를 포함하는 스트림. |

## 비고

이 메서드를 사용하여 스트림에서 라이선스를 로드합니다.

## 예제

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

### 또 보기

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)


