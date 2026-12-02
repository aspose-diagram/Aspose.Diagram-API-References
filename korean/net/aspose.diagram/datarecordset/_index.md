---
title: "클래스 DataRecordSet"
second_title: "Aspose.Diagram용 .NET API 참조"
description: "Aspose.Diagram.DataRecordSet 클래스. Microsoft Visio에서 데이터베이스에 쿼리된 데이터를 저장하고, 형식을 새로 고치며, 노출합니다."
type: docs
url: /ko/net/aspose.diagram/datarecordset/
---
## DataRecordSet class

Microsoft Visio에서 데이터베이스에 쿼리한 데이터를 저장, 서식 지정, 새로 고침 및 노출합니다.

```csharp
public class DataRecordSet
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [DataRecordSet](datarecordset/)() | 생성자. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [ADOData](../../aspose.diagram/datarecordset/adodata/) { get; set; } | ADO 레코드셋에 대한 ADO 클래식 XML 스키마에 부합하는 XML을 포함하며, 데이터 레코드셋의 데이터를 설명합니다. |
| [AutoLinkComparison](../../aspose.diagram/datarecordset/autolinkcomparison/) { get; } | 부모 DataRecordset 요소의 열을 사용자 인터페이스에서 수행된 마지막 성공적인 자동 연결 작업의 도형 데이터 항목과 비교하는 규칙을 정의합니다. |
| [Checksum](../../aspose.diagram/datarecordset/checksum/) { get; set; } | Visio에서 생성된 체크섬 값이며, data-recordset 속성을 기반으로 합니다. 이 속성을 0으로 설정하면 Visio가 실행 시 이 값을 다시 계산합니다. |
| [Command](../../aspose.diagram/datarecordset/command/) { get; set; } | 데이터 소스에서 데이터를 쿼리하는 데 사용되는 명령 문자열입니다. |
| [ConnectionID](../../aspose.diagram/datarecordset/connectionid/) { get; set; } | 연관된 DataConnection 객체의 연결 ID입니다. XML 데이터 소스에는 존재하지 않습니다. |
| [DataColumns](../../aspose.diagram/datarecordset/datacolumns/) { get; } | 데이터 레코드셋에 포함된 모든 DataColumn 요소를 포함합니다. |
| [ID](../../aspose.diagram/datarecordset/id/) { get; set; } | 문서 내에서 고유한 데이터 레코드셋 ID입니다. |
| [Name](../../aspose.diagram/datarecordset/name/) { get; set; } | 데이터 레코드셋의 표시(또는 "친숙한") 이름입니다. |
| [NextRowID](../../aspose.diagram/datarecordset/nextrowid/) { get; set; } | 다음 사용 가능한 Visio 행 ID입니다. |
| [Options](../../aspose.diagram/datarecordset/options/) { get; set; } | 데이터 레코드셋에 적용할 옵션입니다. 가능한 값은 아래 표에 표시된 하나 이상을 조합한 형태일 수 있습니다. |
| [PrimaryKeys](../../aspose.diagram/datarecordset/primarykeys/) { get; } | 데이터 레코드셋의 하나 이상의 기본 키 열을 식별합니다. |
| [RefreshConflicts](../../aspose.diagram/datarecordset/refreshconflicts/) { get; } | 데이터 레코드셋이 새로 고쳐진 후 충돌이 발생한 도형에 연결된 행을 나타냅니다. RowID - 데이터 레코드셋이 새로 고쳐진 후 충돌이 발생한 도형에 연결된 행을 나타냅니다. ShapeID - 충돌에 연관된 도형의 Shape ID입니다. PageID - 충돌에 연관된 도형의 Page ID입니다. |
| [RefreshInterval](../../aspose.diagram/datarecordset/refreshinterval/) { get; set; } | Visio가 데이터 레코드셋을 자동으로 새로 고치는 빈도(분)입니다. 이 값은 1 이상이어야 합니다. |
| [RefreshNoReconciliationUI](../../aspose.diagram/datarecordset/refreshnoreconciliationui/) { get; set; } | 데이터 조정 사용자 인터페이스를 비활성화할지 여부입니다. True(1)은 UI를 비활성화하고, False(0)은 UI를 활성화합니다. |
| [RefreshOverwriteAll](../../aspose.diagram/datarecordset/refreshoverwriteall/) { get; set; } | 데이터 레코드셋이 새로 고쳐질 때, 데이터에 연결된 도형의 도형 데이터 항목에 대한 사용자 변경을 덮어쓸지 여부입니다. |
| [ReplaceLinks](../../aspose.diagram/datarecordset/replacelinks/) { get; set; } | 도형을 복사하거나 잘라낼 때 도형-데이터 링크가 어떻게 처리되는지를 정의합니다. 1은 대상 도형의 기존 링크를 교체하고, 0은 기존 링크를 유지합니다. 이 속성이 없으면 Visio가 복사 또는 잘라낼 때 링크를 교체할지 사용자에게 묻습니다. |
| [RowMaps](../../aspose.diagram/datarecordset/rowmaps/) { get; } | 데이터 레코드셋 행을 도형에 매핑합니다. RowID - 데이터 레코드셋 내에서 고유한 행 ID입니다. ShapeID - 해당 RowID로 식별된 데이터 레코드셋 행에 연결된 도형의 Shape ID입니다. PageID - 해당 RowID로 식별된 데이터 레코드셋 행에 연결된 도형의 Page ID입니다. |
| [RowOrder](../../aspose.diagram/datarecordset/roworder/) { get; set; } | 데이터 레코드셋 행의 순서를 기본 키로 사용할지 여부입니다. 행 ID가 행 순서에 의해 결정되면 True(1), 데이터 레코드셋의 기본 키 열 값에 의해 결정되면 False(0)입니다. |
| [TimeRefreshed](../../aspose.diagram/datarecordset/timerefreshed/) { get; set; } | 데이터 레코드셋이 마지막으로 새로 고쳐진 날짜와 시간입니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh)() | 연결된 (XML 기반이 아닌) DataRecordset과 연결된 쿼리 문자열을 실행하고, 쿼리 결과로 반환된 데이터 소스의 새로운 데이터로 연결된 도형을 업데이트합니다. |
| [Refresh](../../aspose.diagram/datarecordset/refresh/#refresh_1)(DataConnectionType) | 연결된 (XML 기반이 아닌) DataRecordset과 연결된 쿼리 문자열을 실행하고, 쿼리 결과로 반환된 데이터 소스의 새로운 데이터로 연결된 도형을 업데이트합니다. |

### 또 보기

* namespace [Aspose.Diagram](../../aspose.diagram/)
* assembly [Aspose.Diagram](../../)


