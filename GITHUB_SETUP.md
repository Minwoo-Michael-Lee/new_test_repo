# GitHub 연동 가이드

## 1. GitHub 저장소 생성

1. [GitHub](https://github.com)에 로그인합니다.
2. 우측 상단의 `+` 버튼을 클릭하고 `New repository`를 선택합니다.
3. 저장소 이름을 입력합니다 (예: `SOAR_ACTIONTEST`)
4. Public 또는 Private을 선택합니다.
5. **중요**: "Initialize this repository with a README" 옵션은 **체크하지 마세요** (이미 로컬에 파일이 있으므로)
6. `Create repository`를 클릭합니다.

## 2. GitHub 저장소 연결

GitHub 저장소를 생성한 후, 다음 명령어를 실행하여 연결합니다:

```bash
# 원격 저장소 추가 (YOUR_USERNAME과 YOUR_REPO_NAME을 실제 값으로 변경하세요)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# 또는 SSH를 사용하는 경우:
git remote add origin git@github.com:YOUR_USERNAME/YOUR_REPO_NAME.git
```

## 3. 코드 푸시

연결 후 다음 명령어로 코드를 GitHub에 업로드합니다:

```bash
# 현재 브랜치 이름 확인 (일반적으로 master 또는 main)
git branch

# main 브랜치를 사용하는 경우
git branch -M main

# GitHub에 푸시
git push -u origin main
# 또는 master 브랜치를 사용하는 경우
git push -u origin master
```

## 4. 원격 저장소 확인

연결이 잘 되었는지 확인하려면:

```bash
git remote -v
```

## 5. 자주 사용하는 Git 명령어

```bash
# 변경사항 확인
git status

# 변경사항 추가
git add .

# 커밋
git commit -m "커밋 메시지"

# GitHub에 푸시
git push

# GitHub에서 변경사항 가져오기
git pull
```

