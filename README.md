# 양혁준 · 프론트엔드 개발자

> 실제 사용자가 쓰는 화면을 만들고, 팀이 믿고 배포하는 장치를 만들어, 멈추지 않게 운영합니다.

**포트폴리오** https://hyeokjun001.github.io/portfolio/ · [PDF](https://hyeokjun001.github.io/portfolio/yanghyeokjun-portfolio.pdf) · yhjun5413@gmail.com

---

## 경력

- **(주)제이유컴퍼니 개발팀장 (프론트엔드)** · 2026.05 – 2026.11
  - 행사 인력 플랫폼 [프로모터](https://promotor.kr)의 구직자·기업·관리자 화면 47개를 맡아 설계·구현·배포·운영
  - 같은 웹 코드로 Android·iOS 앱 출시, 배포 전 자동 점검 187개를 묶은 배포 명령 운영

---

## 대표 프로젝트

### 프로모터 — 행사 인력 플랫폼 · [사례 정리](https://github.com/HyeokJun001/promotor-case-study)

공고 등록부터 지원, 근로계약 서명, 사진·위치 출퇴근, 정산까지 한 서비스에서 처리합니다.

- 실제 이용자 1,500명+, 채용 확정 100건+ (2026.11, 회사 공개 수치)
- 백엔드를 Supabase에서 Spring Boot로 바꿀 때 데이터 훅과 화면 사이에 어댑터를 두어 화면 코드를 다시 쓰지 않음
- 신규 가입 장애를 응답 코드부터 추적해 두 겹의 원인을 찾아 고치고, 같은 장애가 다시 나지 않게 배포 전 점검에 넣음
- **기술** React 19 · Vite · TanStack Query · Tailwind CSS · Capacitor · Playwright
- 🔗 [promotor.kr](https://promotor.kr) · [Google Play](https://play.google.com/store/apps/details?id=com.jucompany.promotor) · [App Store](https://apps.apple.com/kr/app/id6827445911)

### 솔이 — 사주·타로 AI 상담 서비스 (개인 서비스, 1인 운영)

- 기획부터 결제·환불·고객 응대까지 직접 운영, 누적 약 40명 이용·실결제 발생
- 실결제 첫날 결제 검증 401을 응답 코드별로 추적해 원인(결제사 비밀키 미발급)을 찾아 해결
- **기술** React · TypeScript · FastAPI · Supabase(PostgreSQL) · LLM API · Cloudflare Pages
- 🔗 [tarosoli.com](https://tarosoli.com) · [Google Play](https://play.google.com/store/apps/details?id=com.tarosoli.app)

### EARLY DOT — AI 피부암 진단 플랫폼 · NIPA 원장상 (팀장, 2025)

- React · Django API · FastAPI 모델 서버 · DB 4개 서비스를 Docker Compose로 배포
- 의사용 대시보드·진단 흐름 화면, Grad-CAM 진단 근거 표시 연동
- CNN+ViT 하이브리드 모델 설계 참여, 악성 흑색종 F1 65.1% → 84.6%
- 🔗 [저장소](https://github.com/earlydot25-cloud/early-dot-project) · [사례 정리](https://hyeokjun001.github.io/portfolio/earlydot/)

### DAKER — 해커톤 원스톱 플랫폼

- 해커톤 탐색부터 팀 빌딩·제출·랭킹까지 한 곳에서 관리
- **기술** Next.js(App Router) · TypeScript · Tailwind CSS · Zustand
- 🔗 [서비스](https://daker-platform.vercel.app) · [저장소](https://github.com/HyeokJun001/daker-platform)

---

## 수상

- **NIPA 원장상(최우수상)** — EARLY DOT, AI 피부암 진단 플랫폼 (팀장)
- **광주 인공지능사관학교 6기 최종 프로젝트 최우수상**
- **ESTsoft 최우수상** — 실시간 응급 병원 추천
- **2025 건양 헬스 데이터톤(KHD) 장려상** — CT 없이 PET 단독 영상으로 간·뇌 정량화, 평균 오차율 4.7%

## 교육

- 광주 인공지능사관학교 6기 AI 모델링(컴퓨터비전) 수료 (2025.06 – 2025.12)
- 제주대학교 관광경영학과 졸업 (2025.08) · ADsP

## 주로 쓰는 것

React · TypeScript · Next.js · TanStack Query · Zustand · Tailwind CSS · Capacitor · FastAPI · PostgreSQL · Playwright · Claude Code
