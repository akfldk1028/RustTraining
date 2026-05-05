# RustTraining

> Microsoft의 7권 Rust 트레이닝 mdBook 시리즈 fork. 한국어 학습자(특히 Python/JS/C++ 배경)가 활용하기 위한 개인 작업 공간.

## Owner & Status
- 김동현 (akfldk1028)
- **upstream**: microsoft/RustTraining (MIT)
- 사용 목적: 개인 학습 + 점진적 한국어 트랙 추가

## 응답 룰
- 한국어로 응답. 코드/식별자/Rust 용어는 영어
- 응답 짧게 (불릿 5줄 이하 우선)
- 변경 요약은 1~2문장. 무엇을 왜
- 긴 분석은 별도 파일로 분리하고 링크만

## 작업 단위
- 한 세션 = 한 PR
- 한 PR = 한 concern
- 5개 이상 파일 변경 시 멈추고 알림
- diff 200줄 이상 시 분할 제안

## 핵심 원칙
@.claude/rules/fork-discipline.md
@.claude/rules/mdbook.md
@.claude/rules/korean-track.md
@.claude/rules/git.md

## 레포 구조
- `Cargo.toml`, `xtask/` — Rust workspace + 빌드 헬퍼
- `*-book/` — mdBook 7권:
  - `python-book/` ← 김동현님 배경에 가장 가까움 (우선순위 ★)
  - `c-cpp-book/`, `csharp-book/` — 다른 언어 배경자용
  - `async-book/`, `rust-patterns-book/` — 심화
  - `engineering-book/`, `type-driven-correctness-book/` — 엔지니어링
- 향후 추가될 한국어 트랙: `*-book-ko/` 접미사 사용 (예: `python-book-ko/`)

## 빌드/검증
- mdBook 설치 확인: `mdbook --version`
- 책 한 권 빌드: `cd <book-dir> && mdbook build`
- Cargo workspace: `cargo check --workspace`
- 새 책 추가 시 `Cargo.toml`의 `members`에 등록 여부 확인

## 모바일 세션 (claude.ai/code) 한정
- mdBook 빌드는 가능 (cargo workspace 환경)
- 한국어 번역/요약 작업에 적합
- GPU 작업 없음 (이 레포는 GPU 무관)

## 참고
- 한국어 학습 로드맵 (로컬): `D:\Data\31_RS\RUST\README.md`
- 메모리 폴더 가이드: `D:\Data\31_RS\AUTO\claude-memory-folder-structure.md`
