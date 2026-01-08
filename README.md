# SANGREEN 펜션 웹사이트

산그린 펜션의 공식 웹사이트입니다. React와 Tailwind CSS로 제작되었습니다.

## 🏔️ 프로젝트 소개

"THE DAY OF REST" - 지친 일상 속 자연을 느낄 수 있는 산그린펜션의 웹사이트입니다.

## ✨ 주요 기능

- 🏠 **객실 정보**: 101호부터 106호까지 6개 객실 소개
- 🏊 **부대시설 안내**: 수영장 등 다양한 편의시설 정보
- 🗺️ **주변 관광지**: 가평 지역 주요 관광지 안내
- 📅 **예약 시스템**: 실시간 예약 인터페이스
- 📱 **반응형 디자인**: 모바일, 태블릿, 데스크톱 모두 지원
- 🌐 **다국어 지원**: 한국어/영어 (준비 중)

## 🚀 빠른 시작

### 사전 요구사항

- Node.js 18 이상
- npm, pnpm, 또는 yarn

### 설치 및 실행

```bash
# 1. 저장소 클론
git clone <repository-url>
cd sangreen-pension

# 2. 의존성 설치
npm install

# 3. 개발 서버 실행
npm run dev
```

브라우저에서 `http://localhost:5173`을 열어 확인하세요.

## 📦 빌드 및 배포

### 로컬 빌드

```bash
# 프로덕션 빌드
npm run build

# 빌드 결과 미리보기
npm run preview
```

### 배포 방법

#### ⚡ Vercel (추천 - 가장 빠름)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

1. 위 버튼 클릭 또는 [vercel.com](https://vercel.com)에서 GitHub 저장소 연결
2. 자동 빌드 및 배포 (약 1분 소요)
3. 완료! 자동으로 URL 생성

#### 🌐 Netlify

1. [netlify.com](https://netlify.com)에서 "Add new site" 클릭
2. GitHub 저장소 연결 또는 `dist` 폴더 드래그 앤 드롭
3. 자동 배포 완료

#### 📖 기타 플랫폼

자세한 배포 가이드는 [DEPLOYMENT.md](./DEPLOYMENT.md)를 참고하세요:
- AWS S3 + CloudFront
- Firebase Hosting
- Cloudflare Pages
- GitHub Pages

## 📂 프로젝트 구조

```
sangreen-pension/
├── src/
│   ├── app/              # 애플리케이션 컴포넌트
│   ├── imports/          # Figma 임포트 컴포넌트
│   ├── styles/           # CSS 및 스타일
│   └── main.tsx          # 진입점
├── index.html            # HTML 템플릿
├── package.json          # 의존성
└── vite.config.ts        # Vite 설정
```

자세한 구조는 [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)를 참고하세요.

## 🛠️ 기술 스택

- **Frontend**: React 18.3.1 + TypeScript
- **Build Tool**: Vite 6.3.5
- **Styling**: Tailwind CSS 4.1.12
- **UI Components**: Radix UI
- **Fonts**: Google Fonts (Montserrat, Noto Sans, Noto Sans KR, Inter)

## 📝 사용 가능한 스크립트

```bash
npm run dev      # 개발 서버 실행 (포트 5173)
npm run build    # 프로덕션 빌드
npm run preview  # 빌드 결과 미리보기
```

## 📱 연락처 정보

- **주소**: 경기도 가평군 조종면 현등사길 35-9, 산그린펜션
- **대표자**: 이엽
- **이메일**: sidezzz@naver.com
- **전화**: 031-584-5748
- **휴대폰**: 010-2206-5748

## 🔗 관련 문서

- [빠른 시작 가이드](./QUICKSTART.md) - 5분 안에 배포하기
- [상세 배포 가이드](./DEPLOYMENT.md) - 플랫폼별 배포 방법
- [프로젝트 구조](./PROJECT_STRUCTURE.md) - 코드 구조 설명

## 🤝 기여

프로젝트 개선을 위한 제안이나 버그 리포트는 언제든 환영합니다!

## 📄 라이선스

Copyright ⓒ 산그린펜션 All rights reserved.

---

Made with ❤️ for SANGREEN Pension