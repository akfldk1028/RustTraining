# 한국어 트랙 룰

`*-book-ko/` 접미사 디렉토리에 한국어 자료를 점진 추가한다.

## 우선순위
1. **`python-book-ko/`** ← 김동현님 배경(Python/JS/C++)에 가장 가까움. 첫 번역 대상.
2. `csharp-book-ko/`, `c-cpp-book-ko/` — 다른 한국 개발자에게 유용
3. `async-book-ko/`, `rust-patterns-book-ko/` — 심화
4. `engineering-book-ko/`, `type-driven-correctness-book-ko/` — 마지막

## 번역 원칙
- **의역 우선** — 직역하면 어색한 부분은 자연스럽게
- **Rust 용어는 영어 병기**: 소유권 (ownership), 빌림 (borrowing), 라이프타임 (lifetime)
- **코드 주석은 한국어 OK**, 식별자/타입은 영어 그대로
- 원본 영어 표현이 더 정확한 경우 그대로 (예: "zero-cost abstraction")

## 통합 자료 활용
- 기존 한국어 학습 자료: `D:\Data\31_RS\RUST\` (8000줄)
- python-book-ko 번역 시 31_RS/RUST/의 챕터 매핑:
  - 01_기초문법 → python-book의 basics 챕터
  - 02_소유권 → ownership 챕터
  - 03_구조체_열거형 → structs 챕터
  - 04_모듈_컬렉션_에러 → modules 챕터
  - 05_제네릭_트레이트_라이프타임 → generics 챕터
  - 06_함수형_고급 → functional 챕터
  - 07_동시성 → concurrency 챕터
  - 09_고급주제 → advanced 챕터

## 작업 단위
- **한 PR = 한 챕터** (큰 챕터는 더 쪼개기)
- 챕터당 200줄 이하면 통합 PR 가능
- SUMMARY.md 추가는 별도 PR (전체 책 시작 시점)

## 검증
- 번역 후 `mdbook build` 통과 확인
- 코드 예제는 실제 컴파일되는지 확인 (Rust 코드 블록은 mdBook이 자동 검증)

## 절대 X
- 원본 영어 챕터 삭제/덮어쓰기
- AI 번역 그대로 커밋 (반드시 사람 검토 후)
- 무리한 번역 (적절한 한국어 표현이 없으면 영어 그대로)
