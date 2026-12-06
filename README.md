# 한양대학교 ERICA 첨단융합대학 소개 웹사이트 (03조)

> 한양대학교 ERICA 첨단융합대학 신입생 및 재학생을 위해 **3개 학부(차세대반도체·바이오신약·국방지능정보), 주요 단과대 행사, 캠퍼스 주요 건물 이용 정보**를 직관적으로 안내하는 정적 웹 프로젝트입니다.

- **배포 주소 (GitHub Pages):** https://kyy060421.github.io/oss-03-CollegeIntroduction/index.html
---

## 1. 팀원 · 역할 · 담당 페이지

| 이름 | GitHub ID | 담당 역할 | 담당 페이지 | 제작 페이지 수 |
| --- | --- | --- | --- | --- |
| 김예영 | kyy060421 | 팀장 및 디자인 담당 | 메인 및 학부·전공 소개 | 14개 |
| 김윤지 | yunji346 | 품질 담당 | 캠퍼스 건물 안내 | 7개 |
| 배시은 | sieun56 | 문서 담당 | 단과대 행사 안내 | 9개 |
| **합계** | | | | **30개** |

### 김예영 — 메인 및 학부·전공 소개

**담당 파일**

- 홈 및 학부 소개 허브 (2개)
  - `index.html`
  - `pages/department.html`
- 차세대반도체융합공학부 (4개)
  - `pages/department/semi/index.html`
  - `pages/department/semi/major1.html`
  - `pages/department/semi/major2.html`
  - `pages/department/semi/curriculum.html`
- 바이오신약융합학부 (4개)
  - `pages/department/bio/index.html`
  - `pages/department/bio/major1.html`
  - `pages/department/bio/major2.html`
  - `pages/department/bio/curriculum.html`
- 국방지능정보융합공학부 (4개)
  - `pages/department/defense/index.html`
  - `pages/department/defense/major1.html`
  - `pages/department/defense/major2.html`
  - `pages/department/defense/curriculum.html`

**주요 구현 내용**

- 프로젝트 총괄 및 웹사이트 공통 디자인 구성
- 순수 CSS 크로스페이드 슬라이더 구현
- 학부별 세부 전공의 특징 및 차이점 안내
- 전공별 연구실 정보 표 및 외부 홈페이지 링크 구현
- 1~4학년 교육과정 아코디언 구현
- 페이지 상단 위치 경로(breadcrumb) 구현

### 김윤지 — 캠퍼스 건물 안내

**담당 파일**

- `pages/building.html`
- `pages/sci-tech-1.html`
- `pages/sci-tech-2.html`
- `pages/library-info.html`
- `pages/library-study.html`
- `pages/welfare-info.html`
- `pages/welfare-food.html`

**주요 구현 내용**

- 주요 건물 4곳의 2×2 카드형 안내 페이지 구현
- 강의실, 연구실, 북카페, 실험실 및 오픈스페이스 소개
- 건물별 층별 시설 및 운영시간 안내
- 목적별 학습 공간 및 예약 방법 안내
- 학생복지관 식당 및 카페 이용 정보 제공
- Lighthouse를 활용한 접근성 및 레이아웃 품질 점검

### 배시은 — 단과대 행사 안내

**담당 파일**

- `pages/departmental-events.html`
- `pages/events/orientation.html`
- `pages/events/freshman.html`
- `pages/events/haeoreum.html`
- `pages/events/naeil-bio.html`
- `pages/events/birthday.html`
- `pages/events/sports.html`
- `pages/events/snack.html`
- `pages/events/night-festival.html`

**주요 구현 내용**

- 단과대 주요 행사 8종의 카드형 메인 페이지 구현
- 입학식 및 신입생 오리엔테이션, 꿈꾸는 배움터, 해오름식, 내일 바이오, 생일 이벤트, 연합체육대회, 시험기간 야식사업, 첨융인의 밤 소개
- 행사별 참여 대상, 진행 방식 및 세부 프로그램 안내
- 표를 활용한 행사 정보 정리
- 실제 행사 사진 및 활동 자료 첨부
- 학생회 공식 SNS 게시물 연결
- 공통 CSS 적용 및 페이지 간 디자인 일관성 확보
- README, Wiki 회의록, 이미지 출처 및 AI 활용 내역 정리

---

## 2. 사용 기술 · 페이지 구성

### 사용 기술 및 개발 도구

- **HTML5:** 시맨틱 태그, 표, 아코디언 등 활용
- **CSS3:** 공통 스타일시트, Flexbox, Grid, 반응형 미디어 쿼리, `@keyframes` 애니메이션
- **개발 도구:** Visual Studio Code
- **버전 관리 및 협업:** Git, GitHub, GitHub Desktop
- **배포:** GitHub Pages
- **품질 점검:** Lighthouse
- **문서화:** Markdown, GitHub Wiki

### 전체 디렉터리 구조

```text
oss-03-CollegeIntroduction/
├── index.html                    # 메인 페이지
├── LICENSE                       # 오픈소스 라이선스
├── README.md                     # 프로젝트 소개 문서
├── .github/
│   └── pull_request_template.md  # 공통 PR 템플릿
├── css/
│   └── style.css                 # 공통 스타일시트
├── docs/                         # 최종 발표 자료
├── images/                       # 웹사이트 이미지
│   └── events/
│       ├── birthday/             # 생일 이벤트 이미지
│       ├── freshman/             # 꿈꾸는 배움터 이미지
│       └── naeil-bio/            # 내일 바이오 이미지
└── pages/
    ├── department.html           # 학부 소개 메인
    ├── department/
    │   ├── semi/                 # 차세대반도체융합공학부
    │   │   ├── index.html
    │   │   ├── major1.html
    │   │   ├── major2.html
    │   │   └── curriculum.html
    │   ├── bio/                  # 바이오신약융합학부
    │   │   ├── index.html
    │   │   ├── major1.html
    │   │   ├── major2.html
    │   │   └── curriculum.html
    │   └── defense/              # 국방지능정보융합공학부
    │       ├── index.html
    │       ├── major1.html
    │       ├── major2.html
    │       └── curriculum.html
    ├── building.html             # 건물 안내 메인
    ├── sci-tech-1.html           # 제1과학기술관
    ├── sci-tech-2.html           # 제2과학기술관
    ├── library-info.html         # 학술정보관 시설 안내
    ├── library-study.html        # 학술정보관 학습 공간
    ├── welfare-info.html         # 학생복지관 시설 안내
    ├── welfare-food.html         # 학생복지관 식당 및 카페
    ├── departmental-events.html  # 단과대 행사 메인
    └── events/
        ├── birthday.html         # 생일 이벤트
        ├── freshman.html         # 꿈꾸는 배움터
        ├── haeoreum.html         # 해오름식
        ├── naeil-bio.html        # 내일 바이오
        ├── night-festival.html   # 첨융인의 밤
        ├── orientation.html      # 신입생 오리엔테이션
        ├── snack.html            # 시험기간 야식사업
        └── sports.html           # 연합체육대회
```

---

## 3. 협업 방식

**Issue 생성 → Branch 생성 → Commit & Push → Pull Request → 코드 리뷰 및 1명 이상 승인 → main 병합 → 작업 브랜치 삭제**

- Issue를 활용한 작업 단위 및 진행 상황 관리
- 작업별 브랜치 생성 및 독립적인 개발 진행
- main 브랜치 보호 규칙 적용
- 공통 Pull Request 템플릿 사용
- 팀원 간 상호 코드 리뷰 및 승인
- 공통 CSS를 활용한 디자인 통일
- GitHub Wiki를 활용한 회의록 및 의사결정 과정 기록
---

## 4. 이미지 및 참고 자료 출처

- 팀원 직접 촬영 사진
- 바이오신약융합학부 26학번 단체 채팅방
- 첨단융합대학 학생회 공식 인스타그램
- 내일 바이오 조별 단체 채팅방
- 한양대학교 ERICA 공식 홈페이지
- 한양대학교 홍보실
- 한양대학교 ERICA 학술정보관 홈페이지 층별 안내
- 글꼴: Noto Sans KR (SIL Open Font License)

---

## 5. AI 활용 내역

| 팀원 | 활용 내용 |
| --- | --- |
| 김예영 | 협업 리뷰의 핵심 내용 파악, 웹 접근성 및 코드 점검, CSS 오류 원인 파악 및 개선 코드 작성 |
| 김윤지 | 코드 작성, 이미지 비율 조절, 목록 여백 오류 수정 |
| 배시은 | 공통 CSS 적용, Git 명령어 확인, 생성된 코드 점검, 이미지 및 링크 삽입 |

생성형 AI를 개발 보조 도구로 활용하였으며, 생성된 코드와 제안 사항은 팀원들이 직접 검토하고 프로젝트에 맞게 수정하였습니다.

---
