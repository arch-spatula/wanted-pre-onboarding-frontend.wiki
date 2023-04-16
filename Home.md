Welcome to the wanted-pre-onboarding-fronten wiki!

# 커밋 컨벤션입니다.

```text
type(scope): title #이슈번호

- body(3줄 이하 권장)
```

기본형식입니다.

## 커밋 유형

```txt
feat():
```

새로운 기능, 특징 추가

```text
fix():
```

- 수정, 버그 수정

```text
docs():
```

- 문서에 관련된 내용, 문서 수정

```text
refactor():
```

- 리팩토링

```text
test():
```

- 테스트 코드 수정, 누락된 테스트를 추가할 때, 리팩토링 테스트 추가

```text
chore():
```

- 빌드 업무 수정, 패키지 매니저 수정

<!--

어느게 더 편할지 간보고 있습니다.

`feat`: 새로운 기능, 특징 추가
`fix`: 수정, 버그 수정
`docs`: 문서에 관련된 내용, 문서 수정
`style`: 코드 포맷, 세미콜론 누락, 코드 변경이 없을 경우
`refactor`: 리팩토링
`test`: 테스트 코드 수정, 누락된 테스트를 추가할 때, 리팩토링 테스트 추가
`chore`: 빌드 업무 수정, 패키지 매니저 수정

-->

# 브랜치 생성 컨벤션입니다.

- 접두어 이후에 기능은 케밥케이스로 표기합니다. 예: `feat/login-logger`

```text
feat/
```

- 기능추가 브랜치입니다.

```text
hotfix/
```

- main 브랜치에서 발견한 문제를 급하게 해결하기 위한 브랜치입니다.

```text
refactor/
```

- 동작은 동일하지면 코드 퀄리티를 개선하기 위한 전용 브랜치입니다.

# 테스트용 아이디와 패스워드

```text
testuser@user.com
```

```test
12345678
```

