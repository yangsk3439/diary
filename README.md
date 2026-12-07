# 나의 일기장

어제 한 운동 · Like · Dislike · Thank · Think를 적으면 구글 시트에 저장되는 웹앱입니다.
GitHub Pages로 열고, 폰 홈 화면에 앱 아이콘으로 설치할 수 있어요.

## 1. 구글 시트 연결 (Apps Script, 약 3분)
1. https://script.google.com 접속 → **새 프로젝트**
2. `apps-script/Code.gs` 내용을 통째로 붙여넣고 저장
3. 오른쪽 위 **배포 → 새 배포** → 톱니바퀴에서 **웹 앱** 선택
   - 실행 사용자: **나**
   - 액세스 권한이 있는 사용자: **모든 사용자**
4. **배포** → 권한 승인(“고급 → 안전하지 않음으로 이동” 화면이 나오면 진행) → **웹 앱 URL** 복사

## 2. GitHub Pages에 올리기 (약 3분)
1. GitHub에서 **New repository** → 이름 `diary` → **Public** → Create
2. **Add file → Upload files**에서 이 폴더의 파일 전부를 끌어다 놓고 Commit
   (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`)
   `apps-script` 폴더와 README는 올리지 않아도 됩니다.
3. **Settings → Pages** → Branch: `main` / `(root)` → Save
4. 1~2분 뒤 주소: `https://<깃허브아이디>.github.io/diary/`

## 3. 기기마다 처음 한 번 연결
앱을 열면 연결 칸이 나옵니다. 1단계의 **웹 앱 URL**과 **비밀번호**(`Code.gs`의 SECRET 값)를 넣으면 그 기기에 기억됩니다.

한 번에 하려면 아래 형식의 링크를 각 기기에서 한 번 열어도 됩니다(주소창에서 바로 지워져요).

```
https://<깃허브아이디>.github.io/diary/#api=<웹앱URL>&key=<비밀번호>
```

## 4. 폰 홈 화면에 설치
- **아이폰**: Safari로 열기 → 공유 버튼 → **홈 화면에 추가**
- **안드로이드**: Chrome으로 열기 → 앱 안의 **홈 화면에 설치** 버튼, 또는 ⋮ 메뉴 → **앱 설치**
- **PC**: Chrome/Edge 주소창 오른쪽 설치 아이콘 → 바탕화면·작업표시줄에 아이콘 생성

## 보안 메모
- 공개 저장소에는 일기 내용이 없습니다. 일기는 구글 시트에만 저장됩니다.
- 시트를 읽고 쓰려면 웹 앱 URL과 비밀번호가 둘 다 필요합니다. 비밀번호를 바꾸려면 `Code.gs`의 SECRET을 고친 뒤 **배포 관리 → 수정 → 새 버전**으로 다시 배포하세요.
- `Code.gs`를 고친 뒤에는 꼭 **새 버전으로 배포**해야 반영됩니다.
