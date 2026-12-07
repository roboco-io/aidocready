# Kordoc 4.25.52 대응 공개 문서 초안

상태: 미출시. 공개 사이트의 0.3.0 안내와 실제 변환 사례는 그대로 유지한다. npm 릴리스 후 실제 배포본으로 다시 검증한 뒤 매뉴얼·FAQ에 반영한다.

## 변경 배경

- `aidocready`의 Kordoc 의존성을 4.21.9에서 4.25.52로 올린다.
- `aidocready`의 CLI 명령·옵션, 공개 API, 규칙, JSON 스키마와 예제 명령은 바뀌지 않는다. Kordoc의 새 옵션도 새로 사용하지 않는다.
- Kordoc 4.25.52 릴리스 노트의 수정은 XLSX·XLS 경과 시간 서식과 DOCX 탭·숨은 글·각주 처리이며, `aidocready`가 직접 지원하는 입력 형식은 아니다.
- 다만 4.21.9에서 4.25.52로 올리는 동안 HWPX 구조 인식과 경고 동작이 바뀌었다. 그 결과 일부 HWPX 문서에서는 `checks` 상태나 `parserWarnings`가 이전 개발 의존성과 달라질 수 있다. 공개 변환 사례의 HWPX 원본을 확인했을 때 `ADR-HEADING-LEVEL` 상태가 `not-applicable`에서 `checked`로 달라졌고, `findings`와 `summary`는 같았다.

## 매뉴얼 반영 초안

HWPX는 Kordoc으로 읽습니다. Kordoc 버전에 따라 같은 문서의 제목 구조 인식, 규칙별 검사 상태(`checks`), 파서 경고(`parserWarnings`)가 달라질 수 있습니다. 진단 결과는 원문과 함께 검토하고, 검사 상태를 공식 준수 판정으로 해석하지 마세요. 이 릴리스는 Kordoc 4.25.52를 사용합니다.

## FAQ 반영 초안

**Q. Kordoc 업데이트로 검사 결과가 달라질 수 있나요?**

A. AI Doc Ready는 Kordoc을 포크하지 않고 문서 파싱 의존성으로 사용합니다. Kordoc의 HWPX 구조 인식이나 경고 동작이 바뀌면 일부 문서의 `checks` 상태와 `parserWarnings`가 달라질 수 있습니다. AI Doc Ready의 규칙 ID, 심각도, JSON 스키마와 CLI 옵션은 이번 의존성 갱신에서 바뀌지 않습니다.

## 보도자료

새 명령이나 공개 기능이 추가된 릴리스가 아니므로 보도자료의 제품 설명은 바꾸지 않는다. npm 릴리스 후 Kordoc 버전을 명시할 필요가 있는 경우에만 실제 배포본과 검증 결과를 확인해 반영한다.

## 공개 전 확인

- 새 npm 배포본으로 Markdown·HWPX 예제 CLI와 전체 테스트를 다시 실행한다.
- 실제 변환 사례의 원본·변환 결과·JSON·provenance를 새 공개 버전 기준으로 다시 검사한다.
- 확인하지 않은 정확도 수치나 개선 효과를 추가하지 않는다.
