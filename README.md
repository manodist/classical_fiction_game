# 📚 클래식 프리퀄 — 디지털 독서 게임 (Classical Fiction Game)

> 고전 소설을 읽기 전, 원작의 배경지식과 기대감을 키워 주는 **학년별 맞춤형 프롤로그(프리퀄) 인터랙티브 독서 게임** (`v1.5.1`)

🌐 **라이브 서비스**: https://classicprequel.netlify.app/  
🏢 **기획·운영**: 인블랭큐 (InblanQ)

---

## ✨ 주요 기능

### 1) 학년별 맞춤 고전 프롤로그 체험
- **학년 선택 → 작품 선택** 2단계로 직관적으로 시작할 수 있습니다.
- 고전 소설 본편에 앞서 원작 세계관과 인물을 자연스럽게 이해할 수 있는 선택지 기반 프롤로그 스토리를 제공합니다.

### 2) 선택지 성향 칭호 & 생각 나누기 분석
- **6대 성향 칭호**: 스토리 선택에 따라 `용기`·`지혜`·`공감`·`호기심`·`정의`·`신중` 스탯이 집계되어 맞춤형 플레이어 칭호(`용기있는 행동대장 🦁`, `지혜로운 사색가 🦉` 등)가 부여됩니다.
- **생각 나누기 종합 분석**: 이야기 도중 등장하는 질문 응답의 **참여도(60%)** 와 **생각의 깊이(40%)** 를 종합해 별점(최대 5점)과 맞춤 피드백을 제공합니다.

### 3) 오디오 몰입 기능
- 작품 분위기에 맞춘 배경음악(`BackgroundMusic`), 선택지 효과음(`useSoundEffect`), 그리고 스토리 음성 낭독(`useTTS`) 기능을 지원합니다.

### 4) 나의 독서 기록 · 배지 · 전체 랭킹
- 홈 화면 상단 **노란색 책 아이콘을 빠르게 2번 클릭**하면 `나의 독서 기록` 패널이 열립니다.
- 완료한 작품 기록, 획득한 배지, 그리고 Google Sheets와 연동된 **전체 참여자 상위 랭킹**을 확인할 수 있습니다.

### 5) 관리자 대시보드 (통계 · 후기 · CSV 내보내기)
- 홈 화면 하단 **인블랭큐 로고를 3번 클릭**하면 관리자 대시보드에 진입할 수 있습니다.
- Recharts 시각화 차트, 참여자 감상 후기 조회, Google Sheets 연동 통계 확인 및 CSV 다운로드 기능을 제공합니다.

### 6) 버전 업데이트 배너 & 캐시 초기화
- 새 버전 배포 시 업데이트 알림 배너가 표시되며, 우측 상단 **`최신 버전`** 버튼으로 Service Worker와 브라우저 캐시를 비우고 최신 패치를 즉시 적용할 수 있습니다.

---

## 📖 학년별 수록 작품 (총 40편)

| 학년군 | 편수 | 수록 작품 목록 |
| :--- | :---: | :--- |
| **초등학교 2~3학년** | 16편 | 톰 소여의 모험, 빨간머리 앤, 로빈슨 크루소, 홍당무, 보물섬, 오즈의 마법사, 해저 이만 리, 비밀의 정원, 15소년 표류기, 로미오와 줄리엣, 80일간의 세계 일주, 파브르 곤충기, 정글북, 아라비안 나이트, 지킬박사와 하이드, 허클베리 핀의 모험 |
| **초등학교 4~6학년** | 17편 | 흥부전, 심청전, 서사무가, 옹고집전, 홍계월전, 적성의전, 김원전, 장화홍련전, 삼국유사, 두껍전, 박씨전, 금방울전, 박문수전, 강림도령, 별주부전, 홍길동전, 허생전 |
| **중학교 1학년** | 5편 | 어린왕자, 노인과 바다, 레미제라블, 키다리아저씨, 안네의 일기 |
| **중학교 2학년** | 1편 | 파우스트 |
| **중학교 3학년** | 1편 | 프랑켄슈타인 |

---

## 📁 프로젝트 구조

```text
classical_fiction_game/
├── index.html                        # HTML 엔트리
├── netlify.toml                      # Netlify 독립 빌드(dist) 및 SPA 리다이렉트 설정
├── vite.config.ts                    # Vite 빌드 설정 (React SWC, 에셋 alias, 개발 서버 3000 포트)
└── src/
    ├── App.tsx                       # 메인 진입 화면, 학년/작품 선택, 버전 체크 및 히든 패널 진입
    ├── components/
    │   ├── GameScreen.tsx            # 인터랙티브 스토리 진행, 성향 칭호 및 생각 나누기 분석
    │   ├── MyRecordsPanel.tsx        # 나의 독서 기록, 배지 및 전체 랭킹 패널
    │   ├── AdminPanel.tsx            # Recharts 통계 차트, 후기 모달 및 CSV 내보내기 관리자 패널
    │   └── BackgroundMusic.tsx       # 배경음악 재생 컨트롤러
    ├── stories/                      # 학년군별 40편 고전 프롤로그 스토리 데이터
    ├── hooks/                        # 효과음(useSoundEffect), 음성 낭독(useTTS) 커스텀 훅
    └── utils/
        ├── storyGenerator.ts         # 작품별 스토리 데이터 로더/생성기
        ├── analytics.ts              # 세션 기록, 배지 해금, 통계 집계 및 CSV 변환
        └── googleSheets.ts           # Google Apps Script 기반 기록/랭킹 양방향 연동
```

---

## 🛠️ 기술 스택

| 구분 | 사용 기술 |
| :--- | :--- |
| **코어 / 언어** | React 18, TypeScript |
| **빌드 도구** | Vite 6 (`@vitejs/plugin-react-swc`) |
| **UI / 애니메이션** | Tailwind CSS, Radix UI, Framer Motion, Lucide React |
| **데이터 시각화 / 연동** | Recharts, Google Sheets (Apps Script) |
| **배포 / 호스팅** | Netlify (`master` 브랜치 연동 자동 배포) |

---

## 🚀 로컬 실행 및 배포 방법

### 1. 저장소 복제 및 패키지 설치
```bash
git clone https://github.com/manodist/classical_fiction_game.git
cd classical_fiction_game
npm install
```

### 2. 주요 스크립트
```bash
# 로컬 개발 서버 실행 (http://localhost:3000)
npm run dev

# 프로덕션 빌드 (dist/ 생성)
npm run build
```

### 3. 자동 배포 안내
- `master` 브랜치에 변경 사항을 푸시하면 [netlify.toml](./netlify.toml) 설정(`npm run build` → `dist`, SPA 리다이렉트 `/* -> /index.html 200`)에 따라 **https://classicprequel.netlify.app/** 에 자동으로 빌드 및 배포됩니다.

---

© **인블랭큐 (InblanQ)**. All rights reserved.
