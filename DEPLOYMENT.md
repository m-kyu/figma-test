# 배포 가이드

이 문서는 산그린 펜션 웹사이트를 다양한 플랫폼에 배포하는 방법을 안내합니다.

## 사전 준비

1. 프로젝트 빌드가 정상적으로 작동하는지 확인:
```bash
npm install
npm run build
```

2. 로컬에서 빌드 결과 미리보기:
```bash
npm run preview
```

## 1. Vercel 배포 (추천)

### 방법 1: Vercel CLI 사용

```bash
# Vercel CLI 설치
npm install -g vercel

# 프로젝트 디렉토리에서 실행
vercel

# 프로덕션 배포
vercel --prod
```

### 방법 2: Vercel 웹 인터페이스

1. [vercel.com](https://vercel.com) 접속 및 로그인
2. "Add New Project" 클릭
3. GitHub/GitLab/Bitbucket 저장소 연결
4. 프로젝트 선택
5. 설정 확인 (자동으로 감지됨):
   - Framework Preset: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. "Deploy" 클릭

배포 완료 후 자동으로 URL이 생성됩니다 (예: `your-project.vercel.app`)

커스텀 도메인 설정:
1. Vercel 프로젝트 설정 → Domains
2. 도메인 추가 및 DNS 설정

---

## 2. Netlify 배포

### 방법 1: Netlify CLI 사용

```bash
# Netlify CLI 설치
npm install -g netlify-cli

# 로그인
netlify login

# 배포
netlify deploy

# 프로덕션 배포
netlify deploy --prod
```

### 방법 2: Netlify 웹 인터페이스

1. [netlify.com](https://netlify.com) 접속 및 로그인
2. "Add new site" → "Import an existing project"
3. Git 제공자 선택 및 저장소 연결
4. 빌드 설정:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. "Deploy site" 클릭

### 방법 3: 드래그 앤 드롭

1. 로컬에서 빌드: `npm run build`
2. Netlify에 로그인
3. dist 폴더를 Netlify 대시보드로 드래그 앤 드롭

---

## 3. GitHub Pages 배포

### package.json 수정

```json
{
  "name": "sangreen-pension",
  "homepage": "https://your-username.github.io/repository-name"
}
```

### vite.config.ts 수정

```typescript
export default defineConfig({
  base: '/repository-name/',
  // ... 나머지 설정
})
```

### 배포 스크립트 추가

```bash
# gh-pages 패키지 설치
npm install --save-dev gh-pages

# package.json에 스크립트 추가
"scripts": {
  "deploy": "npm run build && gh-pages -d dist"
}

# 배포 실행
npm run deploy
```

---

## 4. AWS S3 + CloudFront 배포

### S3 버킷 생성 및 설정

1. AWS S3에서 새 버킷 생성
2. 정적 웹사이트 호스팅 활성화
3. 버킷 정책 설정:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    }
  ]
}
```

### 빌드 및 업로드

```bash
# 빌드
npm run build

# AWS CLI로 업로드
aws s3 sync dist/ s3://your-bucket-name --delete
```

### CloudFront 배포 생성

1. CloudFront에서 새 배포 생성
2. Origin으로 S3 버킷 선택
3. Default Root Object: `index.html`
4. Error Pages 설정:
   - HTTP Error Code: 403, 404
   - Response Page Path: `/index.html`
   - HTTP Response Code: 200

---

## 5. Firebase Hosting 배포

```bash
# Firebase CLI 설치
npm install -g firebase-tools

# 로그인
firebase login

# 프로젝트 초기화
firebase init hosting

# 설정:
# - Public directory: dist
# - Single-page app: Yes
# - Set up automatic builds: No

# 빌드
npm run build

# 배포
firebase deploy --only hosting
```

---

## 6. Cloudflare Pages 배포

1. [Cloudflare Dashboard](https://dash.cloudflare.com) 접속
2. "Pages" → "Create a project"
3. Git 저장소 연결
4. 빌드 설정:
   - Framework preset: Vite
   - Build command: `npm run build`
   - Build output directory: `dist`
5. "Save and Deploy"

---

## 환경 변수 설정 (필요한 경우)

각 플랫폼별 환경 변수 설정:

### Vercel
- 프로젝트 설정 → Environment Variables

### Netlify
- Site settings → Build & deploy → Environment

### GitHub Actions
- Repository → Settings → Secrets and variables → Actions

환경 변수 예시:
```
VITE_API_URL=https://api.example.com
VITE_GA_ID=UA-XXXXXXXXX-X
```

---

## 도메인 연결

### DNS 설정 (예: 가비아, 카페24 등)

**A Record** 또는 **CNAME Record** 추가:

- Vercel: CNAME → `cname.vercel-dns.com`
- Netlify: CNAME → `your-site.netlify.app`
- Cloudflare: 자동 감지

### SSL/TLS 인증서

대부분의 플랫폼에서 Let's Encrypt를 통한 무료 SSL 자동 제공

---

## 배포 체크리스트

- [ ] 빌드 성공 확인
- [ ] 로컬 미리보기 정상 작동 확인
- [ ] 환경 변수 설정 (필요한 경우)
- [ ] .gitignore 파일 확인
- [ ] README.md 업데이트
- [ ] 도메인 DNS 설정 (커스텀 도메인 사용 시)
- [ ] 배포 후 실제 사이트 테스트
- [ ] Google Analytics 등 분석 도구 연결 (선택사항)
- [ ] SEO 메타 태그 확인 (선택사항)

---

## 문제 해결

### 빌드 실패
```bash
# 캐시 삭제 후 재시도
rm -rf node_modules
rm package-lock.json
npm install
npm run build
```

### 라우팅 404 오류
- SPA 리다이렉트 설정 확인 (vercel.json, netlify.toml)
- 서버 설정에서 모든 경로를 index.html로 리다이렉트

### 이미지 로딩 실패
- 이미지 경로 확인
- public 폴더 사용 권장
- 빌드 후 dist 폴더에 이미지 포함 여부 확인

---

## 추가 최적화

1. **이미지 최적화**: WebP 포맷 사용, lazy loading 적용
2. **코드 스플리팅**: React.lazy() 사용
3. **CDN 활용**: 정적 자산을 CDN으로 제공
4. **Gzip/Brotli 압축**: 서버 설정에서 활성화
5. **캐싱 전략**: 적절한 Cache-Control 헤더 설정

---

## 지원

배포 중 문제가 발생하면:
- Vercel: [vercel.com/docs](https://vercel.com/docs)
- Netlify: [docs.netlify.com](https://docs.netlify.com)
- 프로젝트 이슈: GitHub Issues 활용
