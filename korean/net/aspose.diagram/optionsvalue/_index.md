---
title: "열거형 OptionsValue"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.OptionsValue 열거형. 선택적 부호 없는 정수. 데이터 레코드셋에 적용할 옵션. 가능한 값은 아래 표에 표시된 하나 이상을 조합한 것이 될 수 있습니다."
type: docs
url: /ko/net/aspose.diagram/optionsvalue/
---
## OptionsValue enumeration

선택적 부호 없는 정수. 데이터 레코드셋에 적용할 옵션입니다. 가능한 값은 아래 표에 표시된 하나 이상을 조합한 것이 될 수 있습니다.

```csharp
[Flags]
public enum OptionsValue
```

### 값들

| 이름 | 값 | 설명 |
| --- | --- | --- |
| NoExternalDataUI | `1` | 데이터 레코드셋의 데이터가 외부 데이터 창에 표시되는 것을 방지합니다. |
| NoAdvConfig | `4` | 데이터 레코드셋에 대한 새로 고침 구성을 위한 대화 상자에서 데이터 레코드셋이 새로 고쳐지는 방식을 사용자가 제어하는 범위를 제한합니다. 특히, 사용자는 기본 키를 변경하거나 도형 데이터가 언제 덮어쓰기될지를 지정할 수 없지만, 새로 고침 간격을 설정하고 데이터 소스를 변경할 수 있습니다. |
| NoRefreshUI | `2` | 데이터 레코드셋이 데이터 새로 고침 대화 상자에 표시되는 것을 방지합니다. |
| NoLinkOnPaste | `10` | 도형을 복사하거나 잘라낼 때 도형-데이터 링크를 클립보드에 복사하지 않습니다. |
| DelayQuery | `8` | 데이터 레코드셋이 다음에 새로 고쳐질 때까지 명령 문자열 쿼리를 실행하지 않습니다. |
| Undefined | `FFFFFFFF80000000` | 정의되지 않음. |

### 또 보기

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


