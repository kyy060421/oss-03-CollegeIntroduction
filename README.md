# 한양대학교 ERICA 첨단융합대학 소개 웹사이트 (03조)

> 한양대학교 ERICA 첨단융합대학 신입생 및 재학생을 위해 3개 학부(차세대반도체·바이오신약·국방지능정보), 주요 단과대 행사, 캠퍼스 주요 건물 이용 정보를 직관적으로 안내하는 정적 웹 프로젝트입니다.

- **배포 주소 (GitHub Pages):** https://kyy060421.github.io/oss-03-CollegeIntroduction/index.html
  
---

## 1. 팀원 · 역할 · 담당 페이지

| 이름 | GitHub ID | 담당 역할 | 담당 페이지 | 제작 페이지 수 |
| --- | --- | --- | --- | --- |
| 김예영 | kyy060421 | 팀장 및 디자인 담당 | 메인 및 학부·전공 소개 | 14개 |
| 김윤지 | yunji346 | 품질 담당 | 캠퍼스 건물 안내 | 7개 |
| 배시은 | sieun56 | 문서 담당 | 단과대 행사 안내 | 9개 |
| **합계** | | | | **27개** |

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

## 2. 사용 기술 및 페이지 구성

### 사용 기술 및 개발 도구

| 구분 | 사용 기술 및 도구 |
| --- | --- |
| 마크업 | HTML5 |
| 스타일링 | CSS3 |
| 레이아웃 | Flexbox, CSS Grid |
| 반응형 디자인 | CSS Media Query |
| 애니메이션 | CSS @keyframes |
| 코드 편집기 | Visual Studio Code |
| 버전 관리 | Git |
| 협업 및 저장소 관리 | GitHub, GitHub Desktop |
| 웹사이트 배포 | GitHub Pages |
| 프로젝트 문서화 | Markdown, GitHub Wiki |
| 품질 점검 | Lighthouse |

### 주요 구현 특징

- HTML5 시맨틱 태그(`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) 활용
- 단일 외부 스타일시트(`css/style.css`)를 활용한 공통 디자인 적용
- Flexbox 및 Grid를 활용한 카드형 레이아웃 구성
- 미디어 쿼리를 활용한 반응형 웹 디자인
- 순수 CSS 기반 크로스페이드 슬라이더 구현
- `<details>` 및 `<summary>`를 활용한 아코디언 구현
- 표를 활용한 교육과정, 연구실, 시설 및 행사 정보 제공
- 이미지 대체 텍스트 및 출처 명시
- 내비게이션과 위치 경로를 활용한 페이지 이동 편의성 확보

### 전체 디렉터리 구조

```text
oss-03-CollegeIntroduction/
├── index.html
├── LICENSE
├── README.md
├── .github/
│   └── pull_request_template.md
├── css/
│   └── style.css
├── docs/
├── images/
│   └── events/
└── pages/
    ├── department.html
    ├── department/
    │   ├── semi/
    │   │   ├── index.html
    │   │   ├── major1.html
    │   │   ├── major2.html
    │   │   └── curriculum.html
    │   ├── bio/
    │   │   ├── index.html
    │   │   ├── major1.html
    │   │   ├── major2.html
    │   │   └── curriculum.html
    │   └── defense/
    │       ├── index.html
    │       ├── major1.html
    │       ├── major2.html
    │       └── curriculum.html
    ├── building.html
    ├── sci-tech-1.html
    ├── sci-tech-2.html
    ├── library-info.html
    ├── library-study.html
    ├── welfare-info.html
    ├── welfare-food.html
    ├── departmental-events.html
    └── events/
        ├── orientation.html
        ├── freshman.html
        ├── haeoreum.html
        ├── naeil-bio.html
        ├── birthday.html
        ├── sports.html
        ├── snack.html
        └── night-festival.html
```

---

## 3. 협업 방식

**Issue 생성 → Branch 생성 → Commit & Push → Pull Request → 코드 리뷰 및 1명 이상 승인 → main 병합 → 작업 브랜치 삭제**

### 브랜치 명명 규칙

- `feat/이슈번호-기능명`
- 작업 단위에 따라 브랜치를 생성하고 독립적으로 개발 진행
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

—
