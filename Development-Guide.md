# Development Guide

## 1. 개발 및 협업 규칙

본 프로젝트는 Feature 브랜치 전략과 Conventional Commits를 사용합니다.

## 2. Feature 브랜치 전략

새로운 작업을 진행할 때 main 브랜치에서 작업 브랜치를 생성합니다.

예시:

`git switch main`

`git pull origin main`

`git switch -c feature/add-documentation`

작업이 끝나면 Pull Request를 통해 변경 사항을 병합합니다.

## 3. Conventional Commits

커밋 메시지는 다음 형식을 사용합니다.

`type: description`

주요 타입:

- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서 수정
- `refactor`: 코드 구조 개선
- `test`: 테스트 추가
- `ci`: CI 설정 변경
- `chore`: 기타 작업

예시:

`git commit -m "docs: update development guide"`

## 4. Pull Request

1. Feature 브랜치를 생성합니다.
2. 변경 사항을 작성합니다.
3. Conventional Commits 규칙으로 커밋합니다.
4. GitHub에 Push합니다.
5. Pull Request를 생성합니다.
6. 변경 사항을 리뷰한 후 병합합니다.

## 5. 코드 리뷰 규칙

- **[MUST]** : 반드시 수정해야 하는 사항
- **[SHOULD]** : 수정을 권장하는 개선 사항

리뷰 시 문제점, 수정 이유, 개선 방향을 구체적으로 작성합니다.

## 6. GitHub Actions

GitHub Actions를 이용하여 DORA 지표 수집 등 반복 작업을 자동화합니다.

워크플로우 파일은 `.github/workflows/`에 저장합니다.

## 7. 관련 문서

- [[Getting Started](https://github.com/hyewon0405/practice-repo/wiki/Getting-Started)](https://github.com/hyewon0405/practice-repo/wiki/Getting-Started)
- [[Troubleshooting](https://github.com/hyewon0405/practice-repo/wiki/Troubleshooting)](https://github.com/hyewon0405/practice-repo/wiki/Troubleshooting)