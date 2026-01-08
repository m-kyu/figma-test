# 배포 체크리스트 ✅

배포 전에 다음 사항들을 확인하세요.

## 🔧 배포 전 필수 확인사항

### 1. 프로젝트 빌드 테스트
- [ ] `npm install` 실행하여 모든 의존성 설치 확인
- [ ] `npm run build` 실행하여 빌드 성공 확인
- [ ] `npm run preview` 실행하여 로컬에서 빌드 결과 확인
- [ ] 브라우저에서 모든 페이지가 정상적으로 보이는지 확인

### 2. 코드 확인
- [ ] 콘솔 에러가 없는지 확인 (F12 개발자 도구)
- [ ] 모바일 반응형이 정상 작동하는지 확인
- [ ] 모든 이미지가 정상적으로 로드되는지 확인
- [ ] 폰트가 올바르게 적용되었는지 확인

### 3. Git 저장소 준비 (선택사항)
- [ ] `.gitignore` 파일 확인
- [ ] 민감한 정보(API 키 등)가 코드에 포함되지 않았는지 확인
- [ ] GitHub/GitLab/Bitbucket에 저장소 생성
- [ ] 코드 푸시 완료

```bash
git init
git add .
git commit -m "Initial commit: SANGREEN Pension website"
git branch -M main
git remote add origin <your-repository-url>
git push -u origin main
```

## 🚀 배포 플랫폼 선택

### Option A: Vercel (가장 추천)
- [ ] [vercel.com](https://vercel.com)에 로그인
- [ ] "Add New Project" 클릭
- [ ] GitHub 저장소 선택
- [ ] 빌드 설정 확인 (자동 감지됨)
- [ ] "Deploy" 클릭
- [ ] 배포 완료 URL 확인

**예상 소요 시간**: 2-3분

### Option B: Netlify
- [ ] [netlify.com](https://netlify.com)에 로그인
- [ ] "Add new site" 클릭
- [ ] GitHub 저장소 연결 또는 드래그 앤 드롭
- [ ] 빌드 설정 확인
- [ ] 배포 완료 URL 확인

**예상 소요 시간**: 2-3분

### Option C: 기타 플랫폼
- [ ] AWS S3 + CloudFront
- [ ] Firebase Hosting
- [ ] Cloudflare Pages
- [ ] GitHub Pages

자세한 방법은 `DEPLOYMENT.md` 참고

## 🌐 배포 후 확인사항

### 1. 기능 테스트
- [ ] 배포된 URL 접속 확인
- [ ] 모든 섹션이 정상적으로 표시되는지 확인
  - [ ] 헤더 (로고, 메뉴)
  - [ ] 히어로 섹션 ("THE DAY OF REST.")
  - [ ] 객실 리스트 (101~106호)
  - [ ] 부대시설 섹션
  - [ ] 관광지 정보
  - [ ] 푸터 (연락처, 소셜 미디어)
- [ ] 예약 바가 정상적으로 표시되는지 확인

### 2. 반응형 테스트
- [ ] 모바일 (375px)
- [ ] 태블릿 (768px)
- [ ] 데스크톱 (1920px)

### 3. 브라우저 호환성
- [ ] Chrome
- [ ] Safari
- [ ] Firefox
- [ ] Edge

### 4. 성능 확인
- [ ] [PageSpeed Insights](https://pagespeed.web.dev/) 테스트
- [ ] Lighthouse 점수 확인
  - Performance: 목표 90+
  - Accessibility: 목표 90+
  - Best Practices: 목표 90+
  - SEO: 목표 90+

## 🎨 커스텀 도메인 설정 (선택사항)

### Vercel
- [ ] 프로젝트 설정 → Domains
- [ ] 도메인 추가 (예: www.sangreen.com)
- [ ] DNS 설정:
  - CNAME: www → cname.vercel-dns.com
- [ ] SSL 인증서 자동 발급 확인

### Netlify
- [ ] Site settings → Domain management
- [ ] Add custom domain
- [ ] DNS 설정:
  - CNAME: www → your-site.netlify.app
- [ ] SSL 인증서 자동 발급 확인

## 📊 추가 설정 (선택사항)

### Google Analytics
- [ ] GA4 계정 생성
- [ ] 추적 ID 발급
- [ ] index.html에 스크립트 추가
- [ ] 배포 후 데이터 수집 확인

### SEO 최적화
- [ ] Google Search Console 등록
- [ ] 사이트맵 생성 및 제출
- [ ] robots.txt 설정
- [ ] 메타 태그 최적화 확인

### 소셜 미디어
- [ ] Instagram 프로필 링크 업데이트
- [ ] Facebook 페이지 링크 업데이트
- [ ] Open Graph 이미지 설정

## 🔒 보안 체크

- [ ] HTTPS 적용 확인
- [ ] API 키가 노출되지 않았는지 확인
- [ ] 환경 변수 설정 (필요한 경우)
- [ ] CORS 설정 확인 (API 사용 시)

## 📱 마케팅 준비

- [ ] 배포 URL을 명함/홍보물에 추가
- [ ] 네이버 플레이스/지도 업데이트
- [ ] 카카오맵 업데이트
- [ ] 구글 마이 비즈니스 업데이트

## 🎯 최종 점검

- [ ] 모든 링크가 작동하는지 확인
- [ ] 연락처 정보가 정확한지 확인
  - 전화번호: 031-584-5748
  - 휴대폰: 010-2206-5748
  - 이메일: sidezzz@naver.com
- [ ] 주소가 정확한지 확인
  - 경기도 가평군 조종면 현등사길 35-9
- [ ] 모든 이미지가 정상적으로 로드되는지 확인
- [ ] 폰트가 올바르게 적용되었는지 확인

## ✅ 배포 완료!

축하합니다! 산그린펜션 웹사이트가 성공적으로 배포되었습니다.

### 다음 단계
1. 고객들에게 새 웹사이트 URL 공유
2. 정기적으로 사이트 모니터링
3. 고객 피드백 수집
4. 필요시 업데이트 및 개선

### 지속적인 관리
- 주기적으로 사이트 접속 확인
- 예약 시스템 동작 확인
- 이미지 및 콘텐츠 업데이트
- 성수기/비수기 프로모션 배너 추가

---

문제가 발생하면 `DEPLOYMENT.md`의 문제 해결 섹션을 참고하세요.
