# 빠른 시작 가이드

## 5분 안에 배포하기

### 1단계: 프로젝트 준비

```bash
# 의존성 설치
npm install

# 빌드 테스트
npm run build

# 로컬 실행으로 확인
npm run dev
```

브라우저에서 `http://localhost:5173` 접속하여 사이트 확인

---

## 가장 빠른 배포 방법

### Vercel로 1분 배포 (추천)

1. **GitHub에 코드 푸시**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/your-username/sangreen-pension.git
   git push -u origin main
   ```

2. **Vercel 배포**
   - [vercel.com](https://vercel.com) 접속
   - "Add New Project" 클릭
   - GitHub 저장소 선택
   - "Deploy" 클릭
   - ✅ 완료! (약 1-2분 소요)

자동으로 URL이 생성됩니다: `https://your-project.vercel.app`

---

### Netlify 드래그 앤 드롭 배포

1. **빌드**
   ```bash
   npm run build
   ```

2. **배포**
   - [netlify.com](https://app.netlify.com/drop) 접속
   - `dist` 폴더를 드래그 앤 드롭
   - ✅ 완료! (약 30초 소요)

---

## 커스텀 도메인 연결 (선택사항)

### Vercel
1. 프로젝트 → Settings → Domains
2. 도메인 입력 (예: `www.sangreen.com`)
3. DNS 설정에서 CNAME 추가:
   - Name: `www`
   - Value: `cname.vercel-dns.com`

### Netlify
1. Site settings → Domain management
2. Add custom domain
3. DNS 설정에서 CNAME 추가:
   - Name: `www`
   - Value: `your-site.netlify.app`

---

## 자주 사용하는 명령어

```bash
# 개발 서버 실행
npm run dev

# 프로덕션 빌드
npm run build

# 빌드 결과 미리보기
npm run preview

# Vercel CLI로 배포
npx vercel --prod

# Netlify CLI로 배포
npx netlify deploy --prod
```

---

## 문제 해결

### "Module not found" 오류
```bash
rm -rf node_modules package-lock.json
npm install
```

### 이미지가 안 보임
- 이미지 경로가 올바른지 확인
- 빌드 후 `dist` 폴더에 이미지가 포함되었는지 확인

### 404 페이지 오류
- `vercel.json` 또는 `netlify.toml` 파일이 프로젝트 루트에 있는지 확인
- 이미 생성되어 있으므로 문제없습니다!

---

## 다음 단계

✅ 기본 배포 완료!

추가로 할 수 있는 것들:
- [ ] Google Analytics 연결
- [ ] 커스텀 도메인 설정
- [ ] SEO 최적화
- [ ] 성능 모니터링 설정

자세한 내용은 `DEPLOYMENT.md` 파일을 참고하세요.
