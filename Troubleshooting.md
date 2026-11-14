## 1. Git 명령어 오류
Git 명령어 실행 시 오류가 발생하면 현재 브랜치와 저장소 상태를 확인합니다.

```bash
git status
git branch
```

## 2. Push 오류
원격 저장소에 변경 사항을 업로드할 수 없는 경우 원격 저장소 연결 상태를 확인합니다.

```bash
git remote -v
git push
```

## 3. 브랜치 관련 오류
브랜치가 제대로 생성되었는지 확인합니다.

```bash
git branch
git switch main
```

## 4. GitHub Actions 오류
- Actions 탭에서 실행 기록 확인
- 실패한 작업(Job) 확인
- 오류 메시지를 확인하고 수정

## 관련 문서
- [[Getting Started](https://github.com/DODORING91923/donga/wiki/Getting-Started)](Getting-Started)
- [[Development Guide](https://github.com/DODORING91923/donga/wiki/Development-Guide)](Development-Guide)