# safe-git

커밋하기 전에 스테이징된 변경에서 API 키, 비밀번호, 토큰을 찾아 주고, 안전할 때만 커밋과 push를 돕는 Claude Code 플러그인입니다.

## 설치

```
/plugin marketplace add ziieun978/safe-git
/plugin install safe-git@safe-git
```

## 사용

```
/safe-git:safe-commit
```

1. 변경된 파일 목록을 보여 줍니다.
2. `.gitignore`에 `.env`가 있는지 확인합니다.
3. `secret-scanner` 에이전트가 스테이징된 변경을 검사합니다. 비밀키가 나오면 멈춥니다.
4. 커밋 메시지를 보여 주고 OK를 받은 뒤 커밋합니다. push는 한 번 더 물어봅니다.

## 주의

- 검사는 패턴 기반이라 모든 비밀정보를 잡지는 못합니다. 마지막 확인은 직접 해 주세요.
- 이미 push한 키는 파일에서 지워도 남아 있습니다. 키를 폐기(rotate/revoke)하세요.

## 라이선스

MIT
