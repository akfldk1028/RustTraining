---
description: 현재 변경분으로 작업 브랜치 + 커밋 + PR 생성
---

다음을 순서대로 수행하세요:

1. `git status`로 변경 확인
2. `git diff`로 변경 내용 검토
3. 의미있는 작업 브랜치 이름 제안 (`feat/<짧은-설명>` 형식)
4. 사용자에게 브랜치 이름 OK 확인
5. 브랜치 생성 + checkout
6. 커밋 메시지 작성 (한국어, `<type>: <설명>` 형식)
7. 커밋 (시크릿 파일 제외)
8. push (`-u` 플래그)
9. `gh pr create`로 PR 생성
   - 제목: 커밋 메시지와 동일
   - 본문: 변경 요약 + Test plan
10. PR URL 반환

## 절대 금지
- `master`/`main`에 직접 커밋
- `--no-verify`로 훅 우회
- `--force` push
- `.env`, 키 파일 추가