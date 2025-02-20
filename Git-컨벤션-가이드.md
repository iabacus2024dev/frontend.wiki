Git 작업 시 일관성을 유지하기 위한 컨벤션입니다.  
</br>

## 1. Issue 만들기
 
**형식** 
 
```plaintext
[요구사항-기능사항] 작업 내용
대분류 없을 경우 common
```

**예시**
```plaintext
[REQ-01-01][FUN-01] 회원 등록 메인 화면
[COMMON] 헤더 컴포넌트
```
![Issue 작성법](https://github.com/user-attachments/assets/15053893-ecae-4685-9d9f-db187ffed324)


## 2. Branch 생성하기
 
**형식** 
 
```plaintext
{issue label 명}/{도메인명(대분류명)}#{issue 번호}
대분류 없을 경우 common
```

**예시**
```plaintext
feature/member/#001
feature/common/#100
```
![브랜치 생성](https://github.com/user-attachments/assets/7b291be6-6738-48fc-888d-e407c8212b94)   

 

## 3. Commit Message
 
**형식** 
 
```plaintext
{issue label 명}:{작업 내용}
```

**예시**
```plaintext
feature: 회원 등록 API 구현
refactor: 회원 수정 API 코드 리팩토링
```
![커밋 메시지](https://github.com/user-attachments/assets/e34cbe26-f999-45f0-ace4-01b0179891fc)   

 

## 4. Pull Request 
 
**형식** 
 
```plaintext
[요구사항-기능사항] 작업 내용
대분류 없을 경우 common
```

**예시**
```plaintext
[REQ01-FUN01] 회원 등록 메인 화면
[COMMON] 헤더 컴포넌트
```
![PR 작성법](https://github.com/user-attachments/assets/bd71a849-2f17-4c21-8da2-8f7dd53db164)

----------자꾸 헷갈려서 추가--------------

✅ PR 올리는 과정 (안전한 순서)
PR을 올릴 때는 보통 다음과 같은 순서로 진행하면 돼.

1️⃣ 작업할 브랜치 생성 및 이동

git checkout -b feature-branch

feature-branch는 새로운 기능을 개발하는 브랜치임.
-b 옵션을 주면 새 브랜치를 만들면서 동시에 이동함.

2️⃣ 코드 작업 후 git add & git commit

git add .
git commit -m "기능 추가"

파일을 수정한 후 스테이징(add) → 커밋하는 과정임.
아직 원격 저장소(GitHub)에는 올리지 않은 상태.

3️⃣ pull 받아서 최신 코드로 업데이트 (중요!)

git pull origin main
여기서 중요한 점!
main 브랜치의 최신 코드가 feature-branch로 들어오지만, 자동 병합(merge) 되기 때문에 내 코드가 날아가진 않음.
만약 충돌(conflict)이 발생하면 직접 수정해야 함.

📌 만약 pull 받았을 때 충돌이 발생하면?

Git이 <<<<<<< ======= >>>>>>> 표시로 충돌 난 부분을 알려줌.
직접 수정 후 다시 git add ., git commit -m "충돌 해결" 하면 됨.

4️⃣ 원격 저장소(GitHub)에 푸시

git push origin feature-branch
내 feature-branch 브랜치를 GitHub 원격 저장소로 보냄.

5️⃣ GitHub에서 PR 생성
GitHub에서 "New Pull Request" 버튼 클릭 => 제대로 했으면 보통 자동으로 나옴
base 브랜치(main 또는 develop)와 compare 브랜치(feature-branch) 선택
리뷰 요청 후 머지(Merge) 진행


✅ pull 받으면 내 작업 내용이 날아가는 경우
보통 git pull은 **자동으로 병합(merge)**을 해주기 때문에 내 작업이 날아가지 않음.
하지만, 다음과 같은 경우에는 작업 내용이 사라질 수도 있으니 주의해야 함!

❌ 1. git pull --rebase 사용 시 충돌 해결을 잘못하면
git pull --rebase는 커밋을 새롭게 정렬하는 방식이라 충돌이 발생했을 때 잘못 해결하면 코드가 사라질 수도 있음.
초보자라면 git pull --rebase 대신 git pull을 먼저 사용하는 게 좋음.

❌ 2. git reset --hard 사용 시
git reset --hard는 현재 작업한 내용을 강제로 삭제하고 특정 커밋 상태로 되돌리는 명령어임.
git pull 전에 reset --hard를 하면 변경사항이 날아갈 수 있음.

❌ 3. git stash를 안 하고 git pull 후 충돌 발생 시
만약 아직 커밋하지 않은 변경 사항이 있는데 git pull을 받으면, 충돌이 발생할 가능성이 있음.
해결 방법: git stash로 변경 사항을 임시 저장했다가 다시 적용하면 됨.

git stash       # 변경 사항 임시 저장
git pull origin main  # 최신 코드 가져오기
git stash pop   # 내 작업 복원

✅ 정리: PR 올리는 정확한 순서
브랜치 생성 및 이동
git checkout -b feature-branch

작업 후 커밋
git add .
git commit -m "기능 추가"

최신 코드 가져오기 (pull)
git pull origin main

원격 저장소로 푸시
git push origin feature-branch
GitHub에서 PR 생성 후 Merge

🚀 추가 TIP: 안전한 pull 방법

✅ pull 받기 전에 내 변경 사항을 먼저 커밋해 두기

✅ pull 받기 전에 git stash를 사용하면 임시 저장 가능

✅ 충돌 발생 시 수동으로 해결 후 add → commit 하면 됨


