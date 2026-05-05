# Git 룰

## 커밋 메시지
- 형식: `<type>: <한국어 한 줄>`
- type: feat, fix, refactor, test, docs, chore
- 예) `fix: 인증 토큰 만료 처리`

## 본문 (선택)
- 변경 이유 (WHAT은 코드, WHY를 적어라)
- 모바일 세션이면 명시: `via mobile (claude.ai/code)`

## 브랜치
- `master`/`main`에 직접 푸시 금지
- 작업 브랜치: `feat/<설명>`, `fix/<설명>`
- PR 머지 후 브랜치 삭제

## 절대 금지
- `git push --force` (사용자 명시 요청 시만)
- `git reset --hard` (사용자 명시 요청 시만)
- `--no-verify` (훅 우회)
- 시크릿 있는 파일 추가