# mdBook 룰

이 레포의 7권은 모두 [mdBook](https://rust-lang.github.io/mdBook/) 형식. 다음 컨벤션을 지킨다.

## 디렉토리 구조 (책 1권)
```
<book-name>/
├── book.toml          # mdBook 설정
├── src/
│   ├── SUMMARY.md     # 목차 (필수)
│   ├── chapter1.md
│   └── ...
└── (선택) mermaid-init.js, mermaid.min.js
```

## 새 책 추가 시
1. 기존 책(예: `python-book/`)을 참고로 구조 복사
2. `book.toml`의 title/author 변경
3. `src/SUMMARY.md` 작성 (목차)
4. 루트 `Cargo.toml` workspace `members`에 등록 안 함 (mdBook은 cargo crate 아님)
5. 빌드 검증: `cd <book-name> && mdbook build`

## SUMMARY.md 룰
- 항상 첫 줄: `# Summary`
- 챕터는 `[제목](파일.md)` 형식
- 부록은 `---` 후 `[부록](appendix.md)`
- 누락 파일 있으면 빌드 실패

## 한국어 트랙 (`*-book-ko/`)
- 원본 책의 SUMMARY.md 구조 그대로 유지
- 챕터 파일명도 동일 (번역하지 않음)
- 내용만 한국어
- 원본 영어 용어는 괄호 병기: "소유권 (ownership)"

## 절대 X
- `*-book/src/` 안의 원본 파일 직접 수정 (한국어 트랙은 별도 디렉토리)
- mdBook 외부 빌드 시스템 (Hugo, Jekyll 등) 도입
- `book.toml`의 `output.html.theme` 변경 (upstream 통일성)
