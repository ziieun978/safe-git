---
name: safe-commit
description: 스테이징된 파일에서 비밀키를 검사한 뒤 안전하게 커밋하고 push한다. 커밋, push, 커밋해줘, 푸시해줘를 부탁받을 때 사용한다.
disable-model-invocation: true
---

1. `git status`를 실행하고 변경된 파일 목록을 보여 준다.
2. `.gitignore`에 `.env`가 있는지 확인한다. 없으면 추가해도 되는지 묻는다. 이미지, 모델 파일, 데이터셋, 출력 폴더도 올라가려 하면 알려 주고 `.gitignore`에 넣을지 묻는다.
3. 올리면 안 되는 파일이 스테이징돼 있으면 `git restore --staged <파일>`로 뺀다.
4. `secret-scanner` 서브에이전트에게 스테이징된 변경(`git diff --cached`)의 검사를 맡긴다. 비밀키가 하나라도 나오면 **멈춘다**. 그 값을 `.env`로 옮기라고 안내하고, 사용자가 옮기기 전에는 커밋하지 않는다. 이미 push한 적이 있는 키라면 키를 폐기(rotate/revoke)하라고 알린다. 파일에서 지우는 것만으로는 충분하지 않다.
5. 최종 스테이징 목록과 한 줄 커밋 메시지를 보여 주고 사용자의 OK를 기다린다. 메시지 형식은 프로젝트의 CLAUDE.md에 있으면 그것을 따르고, 없으면 Conventional Commits(`feat: ...`, `fix: ...`)로 쓴다.
6. OK를 받으면 커밋한다. `git push`는 다시 한 번 물어본 뒤에만 실행한다.
