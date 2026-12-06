# 한양대학교 ERICA 첨단융합대학 소개 웹사이트 (03조)

> 한양대학교 ERICA 첨단융합대학 신입생 및 재학생을 위해 **3개 학부(차세대반도체·바이오신약·국방지능정보), 주요 단과대 행사, 캠퍼스 주요 건물 이용 정보**를 직관적으로 안내하는 정적 웹 프로젝트입니다.

* **배포 주소 (GitHub Pages)**: https://kyy060421.github.io/oss-03-CollegeIntroduction/index.html
* **발표 자료 (`docs/`)**: `docs/` 폴더 내 최종 발표 자료 수록 *(업로드 후 실제 파일명 기입)*

---

## 1. 팀원 · 역할 · 담당 페이지 (총 27개 HTML 페이지)

| 이름 (GitHub ID) | 담당 역할 | 제작 페이지 수 | 담당 파트 및 구현 파일 상세 |
| :--- | :--- | :---: | :--- |
| **김예영** (`kyy060421`) | **팀장** · 총괄 및 학부/전공 소개 | **14개** | • **홈 및 허브 (2개)**: `index.html`, `pages/department.html`<br>• **차세대반도체융합공학부 (4개)**: `pages/department/semi/` (`index.html`, `major1.html`, `major2.html`, `curriculum.html`)<br>• **바이오신약융합학부 (4개)**: `pages/department/bio/` (`index.html`, `major1.html`, `major2.html`, `curriculum.html`)<br>• **국방지능정보융합공학부 (4개)**: `pages/department/defense/` (`index.html`, `major1.html`, `major2.html`, `curriculum.html`)<br>• **핵심 내용**: 학부 내 두 세부 전공(`major1`, `major2`)의 차이점을 핵심 키워드로 대비해 신입생 가독성을 높였으며, 전공별로 분리된 연구실 요약 표 및 외부 홈페이지 바로가기 링크 탭, 1~4학년 전체 이수과목 아코디언, 전 페이지 상단 위치 경로(`breadcrumb`)를 구현함. |
| **김윤지** (`yunji346`) | **품질담당** · 캠퍼스 건물 안내 | **7개** | • **건물 안내 허브 (1개)**: `pages/building.html`<br>• **제1·제2과학기술관 (2개)**: `pages/sci-tech-1.html`, `pages/sci-tech-2.html`<br>• **학술정보관 (2개)**: `pages/library-info.html`, `pages/library-study.html`<br>• **학생복지관 (2개)**: `pages/welfare-info.html`, `pages/welfare-food.html`<br>• **핵심 내용**: 주요 건물 4곳의 2×2 카드 메인 허브를 중심으로 강의실·연구실·북카페·실험실·오픈스페이스 소개, 층별 시설 및 운영시간, 목적별 학습 공간·예약 가이드, 식당·카페 이용 팁을 정리하고 Lighthouse 접근성 및 레이아웃 품질을 점검함. |
| **배시은** (`sieun56`) | **문서담당** · 단과대 행사 안내 | **9개** | • **단과대 행사 허브 (1개)**: `pages/departmental-events.html`<br>• **행사별 상세 페이지 (8개)**: `pages/events/` (`birthday.html`, `freshman.html`, `haeoreum.html`, `naeil-bio.html`, `night-festival.html`, `orientation.html`, `snack.html`, `sports.html`)<br>• **핵심 내용**: 신입생 오리엔테이션·새내기배움터·해오름식·첨융인의 밤·간식행사·체육대회 등 주요 행사별 참여 대상, 진행 방식 및 세부 프로그램을 안내하고 공식 SNS 채널을 연결하며 프로젝트 문서화를 담당함. |

*(※ `index.html` 및 각 파트 허브 3개 + 세부 23개 = 총 27개 HTML 페이지 구축)*

---

## 2. 사용 기술 · 페이지 구성

### 사용 기술 및 개발 도구
* **Markup & Styling**: HTML5 (시맨틱 태그 `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<details>` 아코디언), CSS3 (단일 외부 스타일시트 `css/style.css` 공유, `@keyframes` 순수 CSS 크로스페이드 슬라이더, Flexbox & Grid 레이아웃, 반응형 미디어 쿼리)
* **Editor & Version Control**: **VS Code**, Git, GitHub, GitHub Desktop, GitHub Pages

### 전체 디렉터리 구조
```text
oss-03-CollegeIntroduction/
├── index.html                        # 단과대학 소개 메인 허브 (순수 CSS 슬라이더 & Bento 런처)
├── LICENSE                           # 오픈소스 라이선스
├── README.md                         # 프로젝트 소개 및 협업 문서
├── .github/
│   └── pull_request_template.md      # 팀 공통 Pull Request 템플릿
├── css/
│   └── style.css                     # 전 페이지 공통 스타일시트 (반응형·레이아웃·컴포넌트)
├── docs/                             # 최종 발표 자료 저장 폴더
├── images/                           # 학부·건물·UI·와이어프레임 이미지 에셋
│   └── events/                       # 단과대 행사 관련 이미지 에셋
└── pages/
    ├── department.html               # 학부 소개 허브 페이지
    ├── department/
    │   ├── semi/                     # 차세대반도체융합공학부 (index, major1, major2, curriculum)
    │   ├── bio/                      # 바이오신약융합학부 (index, major1, major2, curriculum)
    │   └── defense/                  # 국방지능정보융합공학부 (index, major1, major2, curriculum)
    ├── building.html                 # 건물 안내 메인 페이지
    ├── sci-tech-1.html               # 제1과학기술관 상세
    ├── sci-tech-2.html               # 제2과학기술관 상세
    ├── library-info.html             # 학술정보관 시설·운영 안내
    ├── library-study.html            # 학술정보관 학습 공간·예약 가이드
    ├── welfare-info.html             # 학생복지관 층별 편의시설 안내
    ├── welfare-food.html             # 학생복지관 식당·카페 이용 팁
    ├── departmental-events.html      # 단과대 행사 메인 페이지
    └── events/                       # 행사별 상세 페이지 8종 (birthday ~ sports)
