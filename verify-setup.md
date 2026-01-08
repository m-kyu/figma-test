# 설정 확인 가이드

배포 전에 모든 것이 올바르게 설정되었는지 확인하세요.

## ✅ 자동 확인 명령어

다음 명령어들을 순서대로 실행하여 프로젝트가 정상적으로 설정되었는지 확인하세요:

### 1. 의존성 설치 확인

```bash
npm install
```

**예상 결과**: 에러 없이 모든 패키지가 설치됨

---

### 2. TypeScript/타입 확인

```bash
npx tsc --noEmit
```

**예상 결과**: 타입 에러 없음 (또는 tsc 명령어가 없다는 메시지 - 정상)

---

### 3. 빌드 테스트

```bash
npm run build
```

**예상 결과**:
- ✓ 빌드 성공
- `dist` 폴더 생성됨
- 에러 메시지 없음

**확인사항**:
```bash
ls -la dist/
```
다음 파일들이 있어야 함:
- index.html
- assets/ (CSS, JS 파일들)

---

### 4. 로컬 미리보기

```bash
npm run preview
```

**예상 결과**:
- 서버가 시작됨 (보통 포트 4173)
- `http://localhost:4173` 접속 가능
- 웹사이트가 정상적으로 표시됨

---

### 5. 개발 서버 테스트

```bash
npm run dev
```

**예상 결과**:
- 개발 서버가 시작됨 (포트 5173)
- `http://localhost:5173` 접속 가능
- Hot Module Replacement (HMR) 작동

---

## 📋 수동 확인 체크리스트

### 파일 구조 확인

다음 파일들이 존재하는지 확인:

```bash
# 필수 파일
✓ index.html
✓ package.json
✓ vite.config.ts
✓ src/main.tsx
✓ src/app/App.tsx
✓ src/imports/Frame53.tsx
✓ src/styles/fonts.css
✓ src/styles/index.css

# 배포 설정
✓ vercel.json
✓ netlify.toml
✓ .gitignore

# 문서
✓ README.md
✓ DEPLOYMENT.md
✓ QUICKSTART.md
```

### 설정 파일 내용 확인

#### package.json
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

#### vite.config.ts
React와 Tailwind 플러그인이 포함되어야 함

#### src/main.tsx
App 컴포넌트를 import하고 렌더링해야 함

---

## 🖼️ 시각적 확인

### 로컬 개발 서버에서 확인할 사항

1. **헤더 섹션**
   - [ ] "SANGREEN" 로고 표시
   - [ ] "KO" / "EN" 언어 선택 버튼
   - [ ] 햄버거 메뉴 아이콘

2. **히어로 섹션**
   - [ ] 배경 이미지 로드
   - [ ] "THE DAY OF REST." 텍스트 표시
   - [ ] 텍스트가 이미지 하단에 올바르게 위치

3. **객실 리스트 (Room List)**
   - [ ] "Room List" 제목
   - [ ] 6개 객실 카드 표시 (101~106호)
   - [ ] 각 객실 이미지 로드
   - [ ] "Detail >" 링크

4. **부대시설 (Special)**
   - [ ] "Special" 제목
   - [ ] 4개 시설 이미지 카드
   - [ ] 이미지들이 오버레이 효과와 함께 표시

5. **관광지 (Tour Spot)**
   - [ ] "Tour Spot" 제목
   - [ ] "Main Swimming Pool" 설명
   - [ ] 4개 관광지 이미지 (2x2 그리드)

6. **푸터**
   - [ ] "SANGREEN" 로고
   - [ ] 연락처 정보:
     - 주소: 경기도 가평군 조종면 현등사길 35-9
     - 이메일: sidezzz@naver.com
     - 전화: 031-584-5748 / 010-2206-5748
   - [ ] 소셜 미디어 아이콘 (Instagram, Facebook)
   - [ ] Copyright 문구

7. **예약 바**
   - [ ] 화면 하단에 고정
   - [ ] "Reservation" 정보 표시
   - [ ] "예약하기" 버튼

---

## 🎨 스타일 확인

### 색상 테마
- 주 배경색: 따뜻한 베이지 (#fff6ed)
- 강조색: 다크 올리브 (#373500)
- 텍스트: #333, #555

### 폰트
브라우저 개발자 도구 (F12)에서 확인:
- Montserrat (영문 제목)
- Noto Sans KR (한글)
- Noto Sans (영문 본문)
- Inter (추가 텍스트)

---

## 🐛 일반적인 문제 해결

### 문제: "Module not found" 에러

**해결방법**:
```bash
rm -rf node_modules package-lock.json
npm install
```

### 문제: 빌드는 성공하지만 이미지가 안 보임

**확인사항**:
- `figma:asset/` 경로가 올바른지 확인
- 빌드 후 dist 폴더에 assets 폴더가 있는지 확인

### 문제: 폰트가 제대로 로드되지 ���음

**확인사항**:
- `/src/styles/fonts.css` 파일 존재 확인
- `/src/styles/index.css`에 fonts.css가 import 되어 있는지 확인
- 인터넷 연결 확인 (Google Fonts 사용)

### 문제: Tailwind 스타일이 적용되지 않음

**확인사항**:
- `/src/styles/tailwind.css` 파일 확인
- vite.config.ts에 @tailwindcss/vite 플러그인이 있는지 확인

---

## 📱 반응형 테스트

브라우저 개발자 도구에서 다음 해상도로 테스트:

1. **모바일** (375px x 667px)
   - [ ] 콘텐츠가 가로 스크롤 없이 표시됨
   - [ ] 이미지가 화면에 맞게 조절됨
   - [ ] 텍스트가 읽기 쉬움

2. **태블릿** (768px x 1024px)
   - [ ] 레이아웃이 적절히 조절됨
   - [ ] 모든 요소가 올바르게 표시됨

3. **데스크톱** (1920px x 1080px)
   - [ ] 전체 디자인이 의도대로 표시됨
   - [ ] 중앙 정렬이 올바름

---

## ✅ 최종 확인

모든 항목을 확인했다면:

```bash
# 1. 최종 빌드
npm run build

# 2. 빌드 결과 확인
npm run preview

# 3. 브라우저에서 전체 테스트
# http://localhost:4173
```

모든 것이 정상이라면 배포 준비가 완료되었습니다!

다음 단계:
1. `QUICKSTART.md` - 빠른 배포
2. `DEPLOYMENT.md` - 상세 배포 가이드
3. `DEPLOYMENT_CHECKLIST.md` - 배포 체크리스트

---

**문제가 계속되면**:
- `node_modules` 삭제 후 재설치
- Node.js 버전 확인 (18 이상 필요)
- npm 캐시 정리: `npm cache clean --force`
