```
💡 깃헙 컨벤션 가이드
```

# 1. Git 브랜치 전략

기본적으로 Git Flow를 따릅니다.

<img src="https://user-images.githubusercontent.com/72081383/200349614-7a6ee108-e87b-4c23-829c-fa42d2d4d87c.png" width="30%" height="30%">

다만, 아래 브랜치만 사용합니다.

- `main` : 메인 브랜치
- `develop` : 전체적인 개발이 진행되고 있는 브랜치
- `feature` : 각 기능을 만들고 있는 브랜치
- `bugfix` : 버그 해결을 위한 브랜치 (`develop`에 PR)
- `hotfix` : 급하게 해결해야 하는 버그 해결을 위한 브랜치 (`main`에 PR)

# 2. Commit 메시지

- `Initial commit` : 프로젝트 생성 및 첫 커밋
- `feat` : 기능 추가
- `fix` : 기능 수정
- `add` : 파일 추가 / 스켈레톤 코드만 만들었을 때
- `refactor` : 리팩토링 (기능의 변화x)
- `docs` : 문서 수정 (README)
- `rename` : 패키지 구조 변경 및 파일명 수정
- `style` : 주석 추가 및 변수명 수정
- `design` : UI 구성 (xml 변경만 있을 시)
- `chore` : 의존성 추가
- `test` : 테스트 코드 관련 모든 작업

# 3. Branch 네이밍

- 모든 브랜치는 영문 소문자를 사용합니다.
- `feature/abc-abc-abc-abc`와 같이 띄워쓰기는 `-`를 사용하여 구분합니다.
- 가능하면 명사형을 사용합니다.

```
feature/blog-search
```

- `feature`의 경우 `ui`와 `data`를 항상 나눕니다.

```
feature/ui/blog-search
feature/data/blog-search
```