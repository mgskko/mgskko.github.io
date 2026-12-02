<div align="center">

<img src="assets/logo.ico/web-app-manifest-192x192.png" width="96" alt="Study Note 로고">

# Study Note

**배우고, 기록하고, 데이터로 돌아봐요**

코딩테스트 · 데이터 분석 · AI/ML · CS 공부를 기록하는 개발 블로그

[**mgskko.github.io**](https://mgskko.github.io)

</div>

---

## 어떤 블로그예요?

공부한 내용을 글로 남기고, 그 기록 자체를 **데이터로 다시 보여 주는** 블로그예요.
Jekyll + GitHub Pages로 배포하고, 테마는 외부 테마 없이 처음부터 직접 만들었어요. 라이브러리 없이 HTML·CSS·바닐라 JS로만 구성해요.

| 분야 | 다루는 내용 |
|---|---|
| 코딩테스트 | 프로그래머스, 백준 문제 풀이 |
| CS | 운영체제, 데이터베이스 |
| 데이터 | 태블로, 파이썬 데이터 분석, 분석 지표, 데이터 운영 |
| AI · ML | 혼공 머신러닝·딥러닝, 머신러닝 개념, 선형대수, RAG·ReAct·멀티 에이전트 |
| 개발 | 파이썬, 프로젝트, 바이브코딩, GitHub |

## 눈에 띄는 기능

**홈**
- **지식 은하**: 글 전체를 3D 점으로 그려요. 분야별 은하 / 시간 나선 / 3D 산점도로 변형되고, 드래그로 돌려서 점을 누르면 글이 열려요.
- **기록 도시**: 월별 글 수를 3D 막대로 쌓아 보여 줘요.
- 3D 신경망 히어로, 카드 틸트와 스크롤 패럴랙스

**카테고리 · 태그**
- 분야별 비중을 보여 주는 3D 도넛 차트
- 자주 쓴 태그가 떠 있는 3D 태그 구 (누르면 그 태그의 글 목록)
- 배경에 은은하게 떠 있는 데이터 입자 공간 (스크롤하면 앞으로 나아가요)

**글**
- 글 내용에 맞춰 화면이 바뀌어요: 코딩테스트 글은 문제 탭·콜아웃·타임라인, 개념 글은 용어 카드·단계 카드, 시리즈는 이전/다음 네비게이터
- 핵심 요약 박스, 목차, 읽는 시간, 코드 접기, Mermaid 다이어그램, MathJax 수식
- 글 안에서 직접 움직여 볼 수 있는 시뮬레이터 (k-NN, 선형회귀, 경사하강법, k-평균, 활성화 함수, 신경망)

**손맛**
- 따라오는 커서 링, 자석 버튼, 카드 스포트라이트, 클릭 버스트, 드래그 스트림
- 직접 만든 마우스 커서 아이콘, 분야 색을 따라가는 스크롤바와 텍스트 선택 색
- 글 본문에서 문장을 선택하면 뜨는 "복사" 말풍선
- 검색 팔레트(`Ctrl K`), 다크 모드, 모바일 하단 탭바

> 모든 움직임은 기기의 "동작 줄이기" 설정을 따르고, 화면 밖이나 숨겨진 탭에서는 멈춰요.

## 폴더 구조

```text
.
├── _config.yml            # 사이트 설정 (작성자, 검색 소유 확인 태그, 플러그인)
├── _data/categories.yml   # 분야 그룹(색 슬롯)과 카테고리 목록
├── _layouts/              # default · home · single(글) · category · page
├── _includes/             # 헤더, 푸터, SEO, 카드, 시리즈 네비게이터 등
├── _pages/                # 카테고리·태그·아카이브 페이지
├── _posts/                # 글 (폴더는 자유, 분류는 front matter의 categories)
├── assets/
│   ├── css/main.css       # 디자인 토큰(토스 팔레트)과 모든 스타일
│   ├── js/
│   │   ├── app.js         # 테마, 검색, 목록 필터, 목차 등 공통 동작
│   │   ├── post.js        # 글 내용에 맞춘 렌더링
│   │   ├── charts.js      # 히트맵·막대·랭킹 차트
│   │   ├── fx.js          # 3D 히어로, 카드 틸트
│   │   ├── cosmos.js      # 지식 은하
│   │   ├── city.js        # 기록 도시
│   │   ├── donut3d.js     # 3D 도넛
│   │   ├── tagsphere.js   # 3D 태그 구
│   │   ├── bg3d.js        # 배경 입자 공간
│   │   ├── cursor.js      # 마우스 인터랙션
│   │   └── sims.js        # 글 안의 머신러닝 시뮬레이터
│   ├── cursors/           # 마우스 커서 SVG
│   └── logo.ico/          # 파비콘과 앱 아이콘
└── search.json            # 검색 색인 (빌드 때 생성)
```

## 글 쓰기

`_posts/폴더/YYYY-MM-DD-제목.md`로 만들어요.

```yaml
---
layout: single
title: "글 제목"
description: "검색 결과에 보이는 한 줄 설명"   # 없으면 첫 문단을 써요
categories: MachineLearning                      # _data/categories.yml의 키
tag: [python, Machine Learning]
toc: true
---
```

자주 쓰는 문법은 이래요.

````markdown
> **핵심 요약**
> - 한 줄 요약을 여기에 써요
{: .notice--primary}

<div class="mermaid">
flowchart LR
  A[입력] --> B[처리] --> C[출력]
</div>

수식은 $$ a^2 + b^2 = c^2 $$ 로 써요.

<div class="sim" data-sim="kmeans"></div>   <!-- 글 안의 시뮬레이터 -->
````

- 시뮬레이터 이름: `knn` `linreg` `gd` `kmeans` `activation` `nn`
- 시리즈로 묶으려면 front matter에 `series: "시리즈 이름"`을 넣거나, `_data/categories.yml`의 해당 카테고리에 `series: true`를 줘요.
- 날짜가 미래인 글은 빌드에서 빠지니 주의해요.
- 새 카테고리는 `_data/categories.yml`에 항목을 추가하고 `_pages/categories/`에 페이지 파일을 하나 만들어요.

## 로컬에서 실행

```bash
bundle install
bundle exec jekyll serve
```

`http://localhost:4000`에서 확인해요. GitHub Pages와 같은 환경(`github-pages` gem)으로 빌드돼요.

## 배포

`main` 브랜치에 올리면 GitHub Pages가 자동으로 빌드해요. 작업은 별도 브랜치에서 하고 PR로 합쳐요.

검색엔진 등록은 직접 해야 해요 (소유 확인 메타 태그는 `_config.yml`에 이미 넣어 두었어요).

1. Google Search Console, 네이버 서치어드바이저에서 사이트 소유 확인
2. `https://mgskko.github.io/sitemap.xml`, `https://mgskko.github.io/feed.xml` 제출
3. 주요 글은 색인 요청

## 디자인 메모

- 색은 토스 팔레트 기반이에요 (`#3182F6` 파랑, `#F2F4F6` 배경). 분야마다 고정 색 슬롯(`--s1` ~ `--s5`)이 있어서 차트, 뱃지, 스크롤바가 같은 색을 써요.
- 글꼴은 Pretendard예요.
- 3D 효과는 전부 `<canvas>` 2D와 CSS 변환으로 직접 구현했어요. 외부 3D 라이브러리는 쓰지 않아요.
- 정적 사이트라서 실제 LLM 호출은 하지 않아요. API 키가 노출되기 때문이고, AI 느낌의 요소는 브라우저 안에서 도는 시뮬레이터로 대신해요.

## 라이선스

`LICENSE` 파일은 예전에 쓰던 테마(Minimal Mistakes, MIT)의 것이 그대로 남아 있어요. 지금 테마는 직접 새로 만든 것이라, 필요하면 내용을 정리해 주세요.
