# Tony's Cleaning Website

## 배포 방법 (Deployment)

### 방법 1: GitHub Pages (무료, 추천)

#### 단계별 가이드:

1. **GitHub에 로그인**
   - https://github.com 에서 로그인

2. **새 저장소 만들기**
   - 오른쪽 상단 "+" 아이콘 클릭 → "New repository" 선택
   - Repository name 입력: `tonys-cleaning-website` (또는 원하는 이름)
   - Description (선택사항): "Tony's Cleaning Professional Website"
   - **Public** 선택 (중요: Private은 무료 GitHub Pages 사용 불가)
   - "Add a README file" 체크 해제 (이미 README.md가 있음)
   - "Create repository" 클릭

3. **파일 업로드 (웹에서 직접)**
   - 저장소가 생성되면 "uploading an existing file" 링크 클릭
   - 또는 "Add file" → "Upload files" 클릭
   - 파일 탐색기에서 다음 파일들을 모두 선택:
     - `index.html`
     - `styles.css`
     - `script.js`
     - `logo.png`
     - `slide1.jpg`
     - `slide2.jpg`
     - `slide3.jpg`
     - `slide4.jpg`
     - `service-office.jpg`
     - `service-commercial.jpg`
     - `service-government.jpg` (있는 경우)
     - `service-industrial.jpg` (있는 경우)
     - `service-hvac.jpg` (있는 경우)
     - `README.md`
     - `.gitignore`
   - 파일들을 드래그 앤 드롭하거나 "choose your files" 클릭
   - 하단에 "Commit changes" 메시지 입력 (예: "Initial commit - Tony's Cleaning website")
   - "Commit changes" 버튼 클릭

4. **GitHub Pages 활성화**
   - 저장소 페이지에서 상단 메뉴의 **"Settings"** 클릭
   - 왼쪽 사이드바에서 **"Pages"** 클릭
   - "Source" 섹션에서:
     - Branch: **"main"** 선택
     - Folder: **"/ (root)"** 선택
   - **"Save"** 버튼 클릭

5. **웹사이트 접속**
   - 몇 분 후 (최대 5분) 저장소 Settings → Pages로 가면
   - "Your site is live at" 메시지와 함께 URL 표시
   - URL 형식: `https://사용자명.github.io/tonys-cleaning-website`
   - 이 URL을 다른 사람에게 공유하면 접속 가능!

#### 참고사항:
- 저장소 이름이 URL에 포함되므로 간단하고 기억하기 쉬운 이름 권장
- Public 저장소여야 무료 GitHub Pages 사용 가능
- 파일 업로드 후 변경사항이 반영되려면 몇 분 소요될 수 있음

### 방법 2: Netlify (무료, 매우 쉬움)

1. **Netlify 가입**
   - https://www.netlify.com 에서 계정 생성

2. **배포**
   - "Add new site" → "Deploy manually" 클릭
   - 프로젝트 폴더의 모든 파일을 드래그 앤 드롭
   - 자동으로 URL 생성됨 (예: `tonys-cleaning.netlify.app`)

### 방법 3: Vercel (무료, 매우 쉬움)

1. **Vercel 가입**
   - https://vercel.com 에서 계정 생성

2. **배포**
   - "Add New Project" 클릭
   - GitHub와 연결하거나 파일 업로드
   - 자동으로 URL 생성됨

### 방법 4: 로컬 서버로 임시 공유 (ngrok)

1. **ngrok 설치**
   - https://ngrok.com 에서 다운로드

2. **로컬 서버 실행**
   ```bash
   # Python이 설치되어 있다면
   python -m http.server 8000
   ```

3. **ngrok 실행**
   ```bash
   ngrok http 8000
   ```
   - 생성된 URL (예: `https://xxxxx.ngrok.io`)을 공유

## 필요한 파일들

웹사이트가 제대로 작동하려면 다음 이미지 파일들이 필요합니다:

- `logo.png` - 로고 이미지
- `slide1.jpg` ~ `slide4.jpg` - 메인 슬라이더 이미지
- `service-office.jpg` - 오피스 서비스 이미지
- `service-commercial.jpg` - 상업시설 서비스 이미지
- `service-government.jpg` - 정부/교육 서비스 이미지
- `service-industrial.jpg` - 산업/건물 서비스 이미지
- `service-hvac.jpg` - HVAC 서비스 이미지

## 로컬에서 테스트

브라우저에서 `index.html` 파일을 열거나, 로컬 서버를 실행하세요:

```bash
# Python 3
python -m http.server 8000

# Node.js (http-server 설치 필요)
npx http-server
```

그 후 브라우저에서 `http://localhost:8000` 접속

