---
title: "클래스 IssueTarget"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.IssueTarget 클래스. 상위 검증 이슈의 대상에 따라 페이지만 지정하거나 페이지와 해당 이슈와 연관된 도형을 모두 지정합니다. 상위 검증 이슈의 대상이 문서인 경우 IssueTarget은 페이지도 도형도 지정하지 않습니다."
type: docs
url: /ko/net/aspose.diagram/issuetarget/
---
## IssueTarget class

부모 검증 문제의 대상에 따라 해당 문제와 연관된 페이지 또는 페이지와 도형을 지정합니다. 부모 검증 문제의 대상이 문서인 경우, IssueTarget은 페이지와 도형 모두를 지정하지 않습니다.

```csharp
public class IssueTarget
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [IssueTarget](issuetarget/)(long, long) | 생성자. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [PageId](../../aspose.diagram/issuetarget/pageid/) { get; set; } | 부모 검증 문제와 연결된 페이지의 고유 식별자를 지정합니다. 대상이 문서인 경우, PageID 값은 0xFFFFFFFF일 수 있습니다. |
| [ShapeId](../../aspose.diagram/issuetarget/shapeid/) { get; set; } | 부모 검증 문제와 연결된 도형의 고유 식별자를 지정합니다. 대상이 문서 또는 페이지인 경우, ShapeID 값은 0xFFFFFFFF일 수 있습니다. |

### 또 보기

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


