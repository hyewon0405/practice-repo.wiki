# Troubleshooting

## 1. Git 저장소 오류

### 오류 메시지

`fatal: not a git repository`

### 원인

Git 저장소가 아닌 폴더에서 Git 명령어를 실행했기 때문입니다.

### 해결 방법

Git Bash에서 저장소 폴더로 이동합니다.

`cd ~/practice-repo`

이후 다음 명령어를 실행합니다.

`git status`

## 2. 파일을 찾을 수 없는 오류

### 오류 메시지

`fatal: pathspec 'CONTRIBUTING.md' did not match any files`

### 원인

현재 작업 폴더에 해당 파일이 존재하지 않거나 파일 이름이 일치하지 않습니다.

### 해결 방법

`ls`

파일 목록을 확인하고 파일이 있는 올바른 폴더에서 명령어를 실행합니다.

원격 저장소에만 파일이 있다면 최신 변경 사항을 가져와야 합니다.

## 3. Pull Request 생성 불가

### 오류 메시지

`There isn't anything to compare`

### 원인

main 브랜치와 Feature 브랜치 사이에 비교할 변경 사항이 없습니다.

### 해결 방법

Feature 브랜치에서 파일을 수정하고 커밋합니다.

`git add .`

`git commit -m "docs: update documentation"`

`git push`

그다음 다시 PR을 생성합니다.

## 4. Git Push 오류

### 확인 사항

- GitHub 인증 상태
- 현재 브랜치
- 원격 저장소 연결 여부
- 로컬 및 원격 브랜치의 변경 사항

다음 명령어로 상태를 확인할 수 있습니다.

`git remote -v`

`git status`

## 5. GitHub Actions 오류

워크플로우 실행이 실패한 경우 GitHub의 Actions 탭에서 실행 로그를 확인합니다.

YAML 문법, 필요한 권한, 파일 경로 등을 확인합니다.

## 6. 관련 문서

- [[Getting Started](https://github.com/hyewon0405/practice-repo/wiki/Getting-Started)](https://github.com/hyewon0405/practice-repo/wiki/Getting-Started)
- [[Development Guide](https://github.com/hyewon0405/practice-repo/wiki/Development-Guide)](https://github.com/hyewon0405/practice-repo/wiki/Development-Guide)