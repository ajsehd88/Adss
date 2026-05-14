# ADSS v2 — AI 투자 의사결정 시스템
## Gemini AI + Netlify + PWA

---

## 배포 순서 (약 10분)

### 1단계 — Gemini API 키 발급 (무료)

1. https://aistudio.google.com 접속 → Google 로그인
2. 좌측 메뉴 **Get API key** 클릭
3. **Create API key** → 키 복사 (AIza...)

### 2단계 — GitHub 업로드

1. https://github.com → 로그인 → **New repository**
2. Repository name: `adss` → **Create repository**
3. **uploading an existing file** 클릭
4. 이 폴더 안의 파일 전체 드래그 앤 드롭 업로드
   - netlify.toml
   - netlify/functions/gemini.js
   - public/index.html
   - public/manifest.json
   - public/sw.js
   - public/icon-192.png
   - public/icon-512.png
5. **Commit changes** 클릭

### 3단계 — Netlify 배포

1. https://netlify.com → **GitHub으로 로그인**
2. **Add new site** → **Import an existing project**
3. GitHub → adss 저장소 선택
4. Build settings는 그대로 두고
5. **Environment variables** 섹션에서:
   - Key: `GEMINI_API_KEY`
   - Value: 1단계에서 복사한 API 키
6. **Deploy site** 클릭

### 완료!

- 자동 배포 후 URL 생성: `https://랜덤이름.netlify.app`
- 원하는 이름으로 변경 가능: Site settings → Change site name

---

## PWA 설치

### 모바일 (iOS/Android)
1. 생성된 URL을 Safari/Chrome으로 접속
2. 브라우저 메뉴 → **홈 화면에 추가**
3. 앱 아이콘이 생성되어 앱처럼 사용 가능

### PC (Chrome)
1. 주소창 우측 **설치 아이콘(⊕)** 클릭
2. 또는 메뉴 → **ADSS 설치**

---

## 비용

| 항목 | 비용 |
|------|------|
| Netlify 호스팅 | **무료** |
| Gemini API | **무료** (분당 15회, 하루 1,500회) |
| 1회 풀 실행 | ~8회 API 소모 |
| 하루 사용 가능 | **~180회** |

---

## 파일 구조

```
adss/
├── netlify.toml              ← Netlify 설정
├── netlify/
│   └── functions/
│       └── gemini.js         ← API 프록시 (API Key 여기 보관)
└── public/
    ├── index.html            ← 메인 앱
    ├── manifest.json         ← PWA 설정
    ├── sw.js                 ← Service Worker
    ├── icon-192.png          ← PWA 아이콘
    └── icon-512.png          ← PWA 아이콘
```
