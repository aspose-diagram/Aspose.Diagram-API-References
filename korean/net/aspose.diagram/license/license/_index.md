---
title: "License.License"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "License 생성자. 이 클래스의 새 인스턴스를 초기화합니다"
type: docs
url: /ko/net/aspose.diagram/license/license/
---
## License constructor

이 클래스의 새 인스턴스를 초기화합니다.

```csharp
public License()
```

## 예제

이 예제에서는 MyLicense.lic 라는 라이선스 파일을 구성 요소가 포함된 폴더, 호출 어셈블리가 포함된 폴더, 엔트리 어셈블리 폴더에서 찾은 다음 호출 어셈블리의 임베디드 리소스에서 찾으려고 시도합니다.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

구성 요소 jar 파일:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### 또 보기

* class [License](../)
* namespace [Aspose.Diagram](../../license/)
* assembly [Aspose.Diagram](../../../)


