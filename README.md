# 임용 플래너

중등 임용고시 정보·컴퓨터 대비 학습 플래너예요. 휴대폰 홈 화면에 앱처럼 설치해서 쓸 수 있어요.

- 저장소 주소: https://github.com/CheeseIntheCode/planner
- 앱 주소: https://cheeseinthecode.github.io/planner/

저장소 주소는 파일을 올리고 관리하는 곳이에요. 플래너는 **앱 주소**로 열어요.

## GitHub에 올리고 휴대폰에 설치하기

1. 받은 zip 파일의 압축을 풀어요. 폴더 안에 파일 6개가 있어요.
   - `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`
2. https://github.com/CheeseIntheCode/planner 를 열어요.
3. 하늘색 Quick setup 상자의 **uploading an existing file**을 눌러요. 이미 파일이 있으면 **Add file → Upload files**를 눌러요.
4. 폴더가 아니라 **파일 6개만** 골라서 끌어다 놓고, 아래 초록색 **Commit changes**를 눌러요.
   - 저장소 첫 화면에 `index.html`이 바로 보이면 잘 올라간 거예요.
5. 저장소를 공개로 바꿔요. 무료 계정은 공개 저장소에서만 앱 주소가 만들어져요.
   - **Settings** → 맨 아래 **Danger Zone** → **Change visibility** → **Change to public**
6. **Settings → Pages**에서 Branch를 **main**, 옆 칸을 **/ (root)**로 정하고 **Save**를 눌러요.
7. 1~2분 뒤 같은 화면 위쪽에 `Your site is live at https://cheeseinthecode.github.io/planner/`가 나오면 완료예요.
   - 진행 상황은 위쪽 **Actions** 메뉴에서 볼 수 있어요. 초록 체크가 되면 완료예요.
8. 휴대폰에서 https://cheeseinthecode.github.io/planner/ 를 열고 홈 화면에 추가해요.
   - 아이폰(Safari): 공유 버튼 → **홈 화면에 추가**
   - 안드로이드(Chrome): 메뉴(⋮) → **홈 화면에 추가** 또는 **앱 설치**

## 앱 주소가 404로 나올 때

- 저장소 첫 화면에 `index.html`이 바로 보이는지 확인해요. `imyong-planner` 폴더 안에 들어가 있다면 앱 주소는 https://cheeseinthecode.github.io/planner/imyong-planner/ 가 돼요.
- 저장소 이름 옆에 **Private**가 보이면 5번을 다시 해요.
- **Settings → Pages**에 Branch가 **main**으로 저장돼 있는지 확인해요.
- **Actions**가 아직 노란 동그라미면 만드는 중이에요. 끝난 뒤 1~2분 지나서 새로고침해요.

## 수정사항 반영하기

새 `index.html`을 받으면 저장소에서 **Add file → Upload files**로 같은 이름으로 다시 올리고 **Commit changes**를 눌러요. 몇 분 뒤 휴대폰 앱을 껐다 켜면 새 버전이 적용돼요. 기록은 지워지지 않아요.

## 기록 저장에 대해

- 이 버전의 기록은 **휴대폰 브라우저 안에** 저장돼요. Claude 안에서 쓰는 플래너, 다른 기기와는 기록이 연결되지 않아요.
- 휴대폰을 바꾸거나 브라우저 데이터를 지우면 기록이 사라질 수 있어요. 앱의 **더보기 → 백업**에서 백업 파일을 자주 내려받아 두세요.
- 백업 파일은 저장소에서 **Add file → Upload files**를 누르고 위쪽 경로 칸에 `backup/`을 적은 뒤 올리면 backup 폴더에 보관돼요.
- 다른 기기로 옮길 때는 새 기기에서 **더보기 → 백업 → 백업 파일 불러오기**를 써요.
