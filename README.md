# 마이오브공방 공식 1페이지 웹사이트 (MYOF Wood Studio)

서울 광진구 건대입구역 4번 출구 도보 8분, 마이오브공방(MYOF Wood Studio)의 공식 1페이지 웹사이트입니다.
외부 의존성(폰트·CDN·프레임워크·스크립트) 없이 단일 HTML 파일로 동작합니다.

## 구성 파일

```
myof_site/
├── index.html                 # 단일 페이지 (CSS·JS·JSON-LD 내장, 한·영 전환 토글, 모바일·데스크톱 반응형)
├── robots.txt                 # 모든 검색엔진·AI 크롤러 허용 + Sitemap 명시
├── sitemap.xml                # 사이트맵 (이미지 사이트맵 포함)
├── llms.txt                   # AI 검색·LLM용 사이트 요약 (한·영 핵심 정보, 클래스 7종, FAQ 요약, 링크)
├── README.md                  # 이 문서
└── assets/
    ├── board3-2-feed-20261216.png/.jpg   # 손잡이 원목 도마 · 월넛 (대표/히어로)
    ├── board3-1-feed-20261216.png/.jpg   # 원형 원목 도마 · 월넛
    ├── board3-3-feed-20261216.png/.jpg   # 패턴 원목 도마 · 월넛
    ├── board2-1-walnut-20261215.png/.jpg # 각인 도마 · 월넛
    ├── tray-panda-std.png/.jpg           # 픽셀 타일 트레이 · 팬더
    ├── tray2-handle-sky-20261215.png/.jpg# 타일 트레이 · 스카이
    └── og-image.jpg                      # Open Graph 대표 이미지 1200×630
```

- `.png` = `downloads/`에서 복사한 원본(1080×1350, 고화질).
- `.jpg` = 페이지에서 실제로 불러오는 웹 최적화본(900×1125, 품질 84, progressive). 원본 대비 총 용량 약 8MB → 0.6MB.
- 페이지 안 이미지 경로는 모두 상대경로 `./assets/...` 입니다.

## llms.txt (2026-12-29 추가)

- `https://khc901115.github.io/myof-studio/llms.txt` — llmstxt.org 형식의 AI/LLM 안내 파일. H1 제목, 한·영 요약, 기본 정보(주소·좌표·영업시간·전화·예약), 원데이클래스 7종(가격·소요시간), 정규반·창업반·주문제작·단체 출강, FAQ 8문항 요약, 공식 채널·섹션 앵커 링크를 담았습니다.
- `robots.txt` 주석에 llms.txt 주소를 안내합니다. `sitemap.xml`에는 넣지 않았습니다(사이트맵은 검색 색인용 HTML 페이지 목록이고, llms.txt는 AI 안내 파일).
- 가격·소요시간·영업시간이 바뀌면 `index.html`과 함께 `llms.txt`도 고쳐 주세요.

## 페이지에 담긴 내용

- 상호, 한 줄 소개, 위치·가는 법, 영업시간, 전화, 무료 주차 안내
- 원데이클래스 가격표 7종 (가격·소요시간·설명 — 2026-12-16 자작나무 스툴 90,000원 추가)
- 작품 갤러리 6장
- 정규반·창업반·주문제작·기업/학교 단체 출강 안내 — 2026-12-29 실측 업그레이드: 누적 160건+ 출장·단체 강의(2022~2026, 블로그 확인 104건 + 캘린더 기록 56건), 반복·재의뢰 기관 16곳(블로그 기록의 51.9%), SK하이닉스 24회, 단일 회차 최대 81명, 서울·경기·인천 전 지역 출강, 인기 단체 품목(원목 도마·타일 트레이)
- 위치·오시는 길 (주소 복사 버튼 포함), 예약·공식 채널 링크 5개
- FAQ 8문항 (초보자 참여, 소요시간·당일 수령, 레이저/우드버닝 각인, 커플/데이트, 주차, 단체 출강, 예약 방법, 정규반·창업반 차이)
- `<head>` 구조화 데이터
  - `LocalBusiness` — 주소(PostalAddress), 좌표(37.538072, 127.074986), 영업시간(매일 09:00–21:00), priceRange, sameAs(인스타 2·카카오맵·블로그·예약), `hasOfferCatalog`(원데이클래스 Offer 7종), `potentialAction`(ReserveAction)
  - `FAQPage` — FAQ 8문항
- 한국어 기본 + 상단 **EN / 한국어** 토글 (전환 시 `<html lang>`, `<title>`, meta description도 함께 변경)

## 배포 주소 — GitHub Pages

- 실제 주소: `https://khc901115.github.io/myof-studio/` (저장소 `khc901115/myof-studio`, `main` 브랜치 루트 · GitHub Pages)
- `index.html`의 canonical·og:url·og:image·twitter:image·JSON-LD(LocalBusiness `@id`/`url`/`image`, Offer itemOffered provider, FAQPage `@id`), `robots.txt`의 Sitemap, `sitemap.xml`의 loc·image:loc에 위 주소가 반영되어 있습니다.
- IndexNow 키 파일: `090961c3817d863abce6d0652e02eb80.txt` (내용: `090961c3817d863abce6d0652e02eb80`)

## 검증 기록 (2026-12-16)

- **구문 검증(Python)**: JSON-LD 2블록 `json.loads` 통과, HTML 태그 균형 오류 0, CSS 중괄호 243/243, ko/en 스팬 155/155, 내부 앵커·이미지 경로 누락 0, `robots.txt` 필수 크롤러 8종 + Sitemap 확인, `sitemap.xml` XML 파싱 통과.
- **로컬 HTTP 서버 테스트**: `python3 -m http.server`로 index.html·robots.txt·sitemap.xml·이미지 6장 모두 200 응답 확인 후 서버 종료(종료 후 접속 불가 확인).
- **브라우저 렌더링 확인**: 데스크톱 1920×945 · 모바일 390×844 뷰포트에서 확인.
  - 데스크톱: 전 섹션 렌더링, 이미지 9개 전부 로드, 가로 스크롤 없음, 한국어/영어 토글(제목·meta·lang 변경) 정상, FAQ 아코디언 정상.
  - 모바일(390px): 가로 스크롤 없음(`scrollWidth=390`), 햄버거 메뉴 열림/닫힘 정상, 갤러리 이미지 lazy 로드 정상, 주소 복사 → 토스트 정상.
  - 참고: 이 환경의 브라우저는 루프백(127.0.0.1) 주소를 열 수 없어, 로컬 서버로 파일 응답을 검증한 뒤 동일한 파일 묶음을 임시 공개 미리보기(anyshare, 1시간 만료)로 올려 렌더링·스크린샷을 확인했습니다.
- **스크린샷**: `downloads/myof-site-preview.png` (데스크톱 전체 페이지, 1920×7453)

## 확인·관리 메모

- 가격·소요시간·영업시간은 2026-12-16 기준입니다. 바뀌면 `index.html`의 가격 카드, `<title>`/description, JSON-LD `hasOfferCatalog`·`priceRange`를 함께 고쳐 주세요.
- JSON-LD에는 확인되지 않은 정보(평점·리뷰 수, 결제수단 등)를 넣지 않았습니다. 실제 데이터가 생기면 추가하면 좋습니다.
- 동작 스크립트: 언어 토글(새로고침 시 한국어 기본으로 시작), 모바일 메뉴, 주소 복사, FAQ 한 개씩 열기.
