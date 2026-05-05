# TDD 룰

## red/green/refactor 사이클
1. 실패하는 테스트 작성 (red)
2. 통과시키는 최소 코드 (green)
3. 리팩터 (선택)

## 강제사항
- 모든 코드 변경은 테스트부터
- 한 사이클 = 한 가지 동작
- 기존 테스트 깨면 즉시 멈추고 보고
- 테스트 없이 PR 만들지 마라

## 프롬프트 단축어
- `red/green TDD` → 위 사이클 자동 적용
- `pytest 스타일로` → 기존 테스트 스타일 모방

## 테스트 위치
- 단위 테스트: `tests/unit/`
- 통합 테스트: `tests/integration/`
- 픽스처: `tests/fixtures/`