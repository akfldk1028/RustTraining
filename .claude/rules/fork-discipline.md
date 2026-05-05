# Fork 보존 룰

이 레포는 **microsoft/RustTraining의 fork**다. upstream과의 머지 충돌을 방지하기 위해 다음을 지킨다.

## 절대 수정 금지 (upstream 파일)
- `LICENSE`, `LICENSE-DOCS`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `README.md` (수정 대신 `README.ko.md` 추가)

## 신중하게 수정 (upstream 변경 가능성 있음)
- `Cargo.toml`, `Cargo.lock` — workspace member 추가만 OK, 기존 항목 수정 X
- `*-book/book.toml` — 원본 그대로
- `*-book/src/**` — 원본 그대로
- `xtask/**` — 원본 그대로

## 자유롭게 추가/수정 (이 fork만의 파일)
- `CLAUDE.md` (신규)
- `.claude/**` (신규)
- `*-book-ko/` 접미사 디렉토리 (한국어 트랙)
- `*-ko.md` 접미사 파일 (한국어 버전)
- `docs/ko/**` (한국어 보충 문서)

## 충돌 대응
- upstream pull 시 충돌 발생하면 **upstream 우선**
- 본인 변경분은 별도 디렉토리/파일에만 두면 충돌 0
- 원본을 직접 번역하고 싶으면 fork 후 별도 파일(`README.ko.md`)로 두기, 원본 덮어쓰기 X

## upstream 동기화
```bash
git fetch upstream
git merge upstream/main
# 충돌 시: upstream 파일은 upstream 버전 유지
```
