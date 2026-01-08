# 프로젝트 구조

## 디렉토리 구조

```
sangreen-pension/
├── src/
│   ├── app/
│   │   ├── App.tsx                    # 메인 애플리케이션 컴포넌트
│   │   └── components/
│   │       ├── figma/
│   │       │   └── ImageWithFallback.tsx
│   │       └── ui/                    # Radix UI 컴포넌트
│   ├── imports/
│   │   ├── Frame53.tsx                # Figma에서 가져온 메인 프레임 컴포넌트
│   │   └── svg-u4t9x05m9j.ts          # SVG 경로 데이터
│   ├── styles/
│   │   ├── fonts.css                  # 폰트 임포트
│   │   ├── index.css                  # 메인 CSS (모든 스타일 통합)
│   │   ├── tailwind.css               # Tailwind CSS 설정
│   │   └── theme.css                  # 테마 토큰
│   └── main.tsx                       # 애플리케이션 진입점
├── index.html                         # HTML 템플릿
├── package.json                       # 프로젝트 의존성
├── vite.config.ts                     # Vite 설정
├── vercel.json                        # Vercel 배포 설정
├── netlify.toml                       # Netlify 배포 설정
├── .gitignore                         # Git 무시 파일
├── README.md                          # 프로젝트 문서
├── DEPLOYMENT.md                      # 상세 배포 가이드
├── QUICKSTART.md                      # 빠른 시작 가이드
└── PROJECT_STRUCTURE.md              # 이 파일
```

## 주요 파일 설명

### `/src/main.tsx`
- React 애플리케이션의 진입점
- ReactDOM을 사용하여 App 컴포넌트를 렌더링
- 모든 스타일시트를 임포트

### `/src/app/App.tsx`
- 메인 애플리케이션 컴포넌트
- Figma에서 가져온 Frame53 컴포넌트를 렌더링

### `/src/imports/Frame53.tsx`
- Figma 디자인에서 가져온 메인 컴포넌트
- 다음 섹션들을 포함:
  - 헤더 (로고, 언어 선택, 메뉴)
  - 히어로 섹션 ("THE DAY OF REST.")
  - 객실 리스트 (101호~106호)
  - 부대시설 (Special)
  - 관광지 정보 (Tour Spot)
  - 푸터 (연락처, 소셜 미디어)
  - 예약 바

### `/index.html`
- HTML 템플릿
- SEO 메타 태그 포함
- React 앱이 마운트될 root div 포함

### `/vite.config.ts`
- Vite 빌드 도구 설정
- React 및 Tailwind CSS 플러그인 설정
- 경로 별칭 설정

### `/package.json`
- 프로젝트 의존성 관리
- 빌드 및 개발 스크립트 정의

## 컴포넌트 구조

### Frame53 컴포넌트 계층

```
Frame (메인 컨테이너)
├── Frame40 (예약 바)
│   ├── Frame9 (예약 정보)
│   └── Btn (예약하기 버튼)
└── Frame45 (메인 콘텐츠)
    ├── Group6 (헤더 + 히어로)
    │   ├── Group (히어로 섹션)
    │   │   ├── Component3 (배경 이미지)
    │   │   └── "THE DAY OF REST." 텍스트
    │   └── Group5 (헤더)
    │       ├── Group3 (로고 바)
    │       │   └── Frame8
    │       └── Frame29 (네비게이션 메뉴)
    ├── Component2P (객실 리스트)
    │   └── Frame26
    │       ├── Frame6 (섹션 헤더)
    │       └── Frame25 (객실 카드 그리드)
    │           ├── Frame19 (101호)
    │           ├── Frame20 (102호)
    │           ├── Frame21 (103호)
    │           ├── Frame22 (104호)
    │           ├── Frame23 (105호)
    │           └── Frame24 (106호)
    ├── Group1 (부대시설)
    │   └── Frame30
    │       ├── Frame12 (섹션 헤더)
    │       └── Frame35 (시설 이미지 그리드)
    ├── Group4 (관광지)
    │   └── Frame43
    │       ├── Frame42 (텍스트 콘텐츠)
    │       └── Frame41 (관광지 이미지 그리드)
    └── Frame44 (푸터)
        └── Component5P
            ├── Frame18 (회사 정보)
            └── Frame17 (링크 + 소셜 미디어)
```

## 스타일링 시스템

### Tailwind CSS v4
- 유틸리티 우선 CSS 프레임워크
- `/src/styles/tailwind.css`에 설정
- `/src/styles/theme.css`에 커스텀 토큰 정의

### 폰트
- Montserrat (영문, 제목)
- Noto Sans (영문, 본문)
- Noto Sans KR (한글)
- Inter (추가 텍스트)

Google Fonts에서 로드 (`/src/styles/fonts.css`)

### 색상 팔레트
- 주요 배경: `#fff6ed` (따뜻한 베이지)
- 강조색: `#373500` (다크 올리브)
- 텍스트: `#333`, `#555`

## 이미지 자산

### Figma 자산 (figma:asset)
- 히어로 배경 이미지
- 객실 이미지 (101-106호)
- 부대시설 이미지
- 관광지 이미지

### SVG
- 소셜 미디어 아이콘 (Instagram, Facebook)
- 네비게이션 아이콘

## 빌드 프로세스

### 개발 모드
```bash
npm run dev
```
- Vite 개발 서버 실행
- Hot Module Replacement (HMR) 활성화
- 포트: 5173

### 프로덕션 빌드
```bash
npm run build
```
- TypeScript 컴파일
- 코드 번들링 및 최적화
- CSS 최소화
- 출력: `/dist` 디렉토리

### 미리보기
```bash
npm run preview
```
- 프로덕션 빌드 로컬 미리보기

## 배포 설정

### Vercel (`/vercel.json`)
- 빌드 명령: `npm run build`
- 출력 디렉토리: `dist`
- SPA 리라우팅 설정

### Netlify (`/netlify.toml`)
- 빌드 명령: `npm run build`
- 게시 디렉토리: `dist`
- 리다이렉트 규칙
- Node.js 버전: 18

## Git 워크플로우

### 브랜치 전략 (권장)
- `main`: 프로덕션 코드
- `develop`: 개발 브랜치
- `feature/*`: 기능 개발
- `hotfix/*`: 긴급 수정

### 커밋 메시지 컨벤션
```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포맷팅
refactor: 코드 리팩토링
test: 테스트 코드
chore: 빌드 설정 등
```

## 성능 최적화

### 현재 적용된 최적화
- Vite를 통한 빠른 빌드
- Tree-shaking으로 사용하지 않는 코드 제거
- CSS 최소화
- React production 빌드

### 추가 최적화 가능 사항
- 이미지 최적화 (WebP 변환)
- Lazy loading 적용
- Code splitting
- CDN 사용

## SEO 최적화

### 현재 설정
- 메타 태그 (description, keywords)
- Open Graph 태그
- 한국어 lang 속성

### 추가 가능 사항
- robots.txt
- sitemap.xml
- 구조화된 데이터 (JSON-LD)
- Google Analytics

## 보안

### 현재 설정
- HTTPS 자동 (배포 플랫폼 제공)
- 환경 변수를 통한 민감 정보 관리 준비

### 권장 사항
- Content Security Policy 설정
- CORS 설정
- Rate limiting (API 연동 시)

## 테스트 (추가 가능)

### 단위 테스트
```bash
npm install --save-dev vitest @testing-library/react
```

### E2E 테스트
```bash
npm install --save-dev playwright
```

## 모니터링 (추가 가능)

- Google Analytics
- Sentry (에러 추적)
- Vercel Analytics
- Lighthouse CI

## 라이선스

Copyright ⓒ 산그린펜션 All rights reserved.
