# 마이오브공방 공식 1페이지 웹사이트 (MYOF Studio)

서울 광진구 건대입구역 1번 출구 도보 5분, 마이오브공방(MYOF Studio)의 공식 1페이지 웹사이트입니다.
외부 의존성(폰트·CDN·프레임워크·스크립트) 없이 단일 HTML 파일로 동작합니다.

## 2027-01-01 개편 — B2B 워크숍·기관·협회 GEO 전면 업그레이드

- **대상 검색 의도**: 기업 워크숍 목공 출장, 임직원 힐링 프로그램, 협회·단체 체험 원데이, 공공기관·복지관·도서관 문화프로그램 강사, 학교 진로체험 도마 만들기, 다회기(1~5회기) 출강
- **`index.html` `#groups`**: 상단에 핵심 수치 3종(공방 내 단체 최대 20명 / 외부 출장 최대 81명 / 기관 기안 서류 견적서·사업자등록증·통장 사본) 요약 스트립 추가. 검색 의도별 추천 6장 카드(`.b2b-fit`) 신설, 단체 소개문·서비스 카드·출강 권역에 공방 20명·기안 서류 반영(한국어·日本語 1:1 대응).
- **FAQ 3문항 추가**(한국어 + 日本語, HTML + `FAQPage` JSON-LD 동시 반영): ① 기업 워크숍·임직원 힐링 프로그램 출장과 공방 단체 체험 인원(20명/81명) ② 협회·공공기관·복지관·도서관 문화프로그램·학교 진로체험·다회기(1~5회기) ③ 단체 견적·기관 기안 서류(견적서·사업자등록증·통장 사본). 검증되지 않은 결제·환불 정보는 넣지 않음.
- **JSON-LD `LocalBusiness.makesOffer` 3종 추가**: 기업 워크숍·임직원 힐링 프로그램 목공 출장 / 협회·단체 체험 원데이·공방 단체 방문(공방 최대 20명) / 공공기관·복지관·도서관 문화프로그램·학교 진로체험·다회기(1~5회기) 출강. 각 `Service`에 `serviceType`·`areaServed`(서울·경기·인천)·`audience`·`availableLanguage`(ko, ja)·`offers`(견적 협의) 포함.
- **`llms.txt`·`llms-full.txt`**: 상단에 **B2B Workshop Organizer Quick Summary** 블록(검색 의도별 추천 표, 수용 인원 5~81명·공방 20명, 출강 권역, 기관 기안 서류, 실적 근거, 문의 방법) 추가. 단체 실적·FAQ·인용 주의사항에 20명·다회기·기안 서류 반영, 기준일 2027-01-01.
- **보존 확인**: GA4 `G-DFT2QHXLZR` 3회 유지, Google Search Console 메타·확인 파일 유지, 한국어·日本語 전환 및 모바일 390px 하단 빠른 문의 바 유지, 출구 표기 기존(1번 출구) 유지.
- **검증**: JSON-LD 4블록 `json.loads` 통과(FAQPage 23문항), CSS 중괄호 303/303, ko/ja 스팬 219/219, HTML 태그 균형 오류 0, 라이브 6종 URL HTTP 200, IndexNow 재제출 200.

## 2026-12-31 2차 개편 — SEO·GEO·문의전환(CRO) 풀업그레이드

- **구조화 데이터(JSON-LD) 4블록** (`json.loads` 문법 검증 통과: LocalBusiness · FAQPage · WebSite · BreadcrumbList)
  - `LocalBusiness`: `sameAs`(Instagram 2개·카카오톡 채널 `pf.kakao.com/_nAViG`·카카오맵·네이버 블로그·인포크), `areaServed`(광진구·성동구·송파구·강남구·서울·경기·인천·대한민국), `contactPoint`(전화 `+82-10-4429-6522`, `availableLanguage: ["Korean","Japanese"]`), `priceRange: "₩40,000–₩110,000"`, `currenciesAccepted: "KRW"`, `knowsLanguage: ["ko","ja"]`.
  - `hasOfferCatalog` → `OfferCatalog`(7개 `Offer` + `Offer`별 `priceSpecification`·`itemOffered` `["Course","Service"]` + `hasCourseInstance`(courseMode Onsite, courseWorkload ISO 8601 — 도마·타일 트레이·고재 트레이 `PT2H`, 스툴·무드등 `PT3H`, 인센스 하우스 `PT2H`, 티코스터 `PT1H30M`)).
  - `WebSite`(publisher·about → `#business`) · `BreadcrumbList`(홈 → 원데이클래스 → 정규반·단체 출강 → 오시는 길 → FAQ).
  - `paymentAccepted`는 검증된 결제수단 정보가 없어 넣지 않았습니다. Foursquare는 공개 URL 확인 불가로 `sameAs`에서 제외했습니다.
- **`llms-full.txt` 신설** (약 21KB): 공방 개요(KR/JP), 대표 강점, 원데이 7종 전체 스펙표(가격·시간·추천 대상·무드등 차별화), 정규반·창업반·주문제작, 단체 출강 160건+ 실적·단체 견적 사례·예산·문의 방법, 위치·주차·예약, FAQ 17문항 전문, 인용 시 주의사항. `llms.txt`·`robots.txt` 주석·`sitemap.xml`에서 연결합니다.
- **문의 전환(CRO)**
  - 주요 CTA에 UTM 부여(`utm_source=myof_site&utm_medium=web&utm_campaign=booking|kakao_channel|naver_blog|instagram&utm_content=헤더|히어로|가격표|채널|CTA|푸터|모바일바|b2b_helper`). `tel:`·`sms:`에는 UTM을 붙이지 않았습니다. 인포크·카카오톡 채널·네이버 블로그는 UTM 포함 200 응답, 페이지 내용 동일 확인.
  - `#groups`에 **원클릭 단체·출강 문의 도우미** 추가: '문의 양식 복사' 버튼 → 희망 일정·지역·인원·품목·예산·기관명·연락처 7줄이 클립보드에 복사(한국어·日本語), 전화 / 문자(`sms:01044296522?body=` 본문 미리 채움, iOS는 `&body=`) / 카카오톡 채널 / 카카오톡 채널 링크로 바로 연결.
  - **모바일(≤880px) 하단 고정 빠른 문의 바**(전화 / 예약 / 카카오톡) — 슬림 56px, 데스크톱 숨김, 본문 하단 여백·토스트 위치 보정으로 겹침 없음.
  - 채널 그리드에 **카카오톡 채널** 카드 추가(6개 → 3열), 푸터 공식 채널에 카카오톡 채널 링크 추가.
  - **원목 무드등 카드 문구 보강**: 원목 소재·손마감 조명·문구/이모티콘/그림 각인·약 2.5~3시간 완성 (과장 없이 실제 강점 중심).
- **검증**: JSON-LD 4블록 파싱 통과, HTML 태그 균형 오류 0, CSS 중괄호 283/283, ko/ja 스팬 192/192, `.en` 잔여 0, 라이브 HTTP 200(6종 URL), IndexNow 재제출 200, 데스크톱(1920)·모바일(390px) 한국어·日本語 화면 가로 스크롤 0·고정 바 겹침 없음 확인.

## 2026-12-31 개편 — 한국어·日本語(日本語対応OK) 전환

- **언어 구성**: 기존 `한국어 / EN(English)` 토글을 **`한국어 / 日本語` 토글**(`html lang="ko"` / `lang="ja"`)로 전면 교체했습니다. 영문 번역 스팬(`.en` 169개 + 가격 단위 7개)을 자연스러운 일본어(`.ja` 176개)로 바꿨습니다.
- **영어 오기 방지**: `한국어·일본어로 수업 진행(日本語対応OK)`을 히어로 배지·원데이클래스 안내·FAQ(9번째 질문)·CTA·푸터·JSON-LD(`knowsLanguage: ["ko","ja"]`)에 명시했습니다. 영어 진행 가능으로 읽힐 표현은 넣지 않았습니다.
- **전면 반영한 강점**:
  1. 일본 아이치현(愛知県) 정통 동양 목공 유학파 대표 운영
  2. 건대입구역 1번 출구 도보 5분 (서울 광진구 아차산로38길 7 지층) — 기존 '4번 출구 도보 8분(480m)' 표기를 전부 정정
  3. 체계화된 문구·이모티콘·그림 각인 시스템(레이저 각인·우드버닝)
  4. 실측 실적 유지: 누적 160건+(블로그 104 + 캘린더 56), SK하이닉스 24회, 재의뢰 16곳(51.9%), 단일 회차 최대 81명, 원데이 7종
- **연락처**: 대표 전화 `010-4429-6522` 유지(안심번호로 변경하지 않음). `자이언트얀 가방`은 추가하지 않음.
- **메타·구조화 데이터**: `<title>`·description·keywords·OG/Twitter·`og:locale:alternate=ja_JP`, `LocalBusiness`(description·alternateName에 MYOF Studio 추가, `knowsLanguage: ["ko","ja"]`), `FAQPage`(한국어 9문항 + 일본어 8문항, `inLanguage: ["ko","ja"]`).
- **llms.txt**: 언어 표기를 `한국어, 日本語 (日本語対応OK — 한국어·일본어로 수업 진행)`로 바꾸고, 영문 요약 단락을 일본어 요약·유학파·도보 5분·각인 시스템·일본어 FAQ·검색 태그로 교체했습니다.
- **sitemap.xml**: `lastmod` 2026-12-31, 이미지 title/caption의 영문 병기 제거.
- **검증**: JSON-LD 2블록 파싱 통과, HTML 태그 균형 오류 0, ko/ja 스팬 177/177, 라이브 HTTP 200 확인, IndexNow 재제출 완료.

## 구성 파일

```
myof_site/
├── index.html                 # 단일 페이지 (CSS·JS·JSON-LD 내장, 한국어·日本語 전환 토글, 모바일·데스크톱 반응형)
├── robots.txt                 # 모든 검색엔진·AI 크롤러 허용 + Sitemap 명시
├── sitemap.xml                # 사이트맵 (이미지 사이트맵 포함)
├── llms.txt                   # AI 검색·LLM용 사이트 요약 (한국어·日本語 핵심 정보, 클래스 7종, FAQ 요약, 링크)
├── llms-full.txt              # AI 검색·LLM용 전체 상세 안내 (7종 스펙·무드등 차별화·단체 출강 실적/견적/문의·FAQ 17문항 전문)
├── google6f782ffa38829d2f.html # Google Search Console 소유권 확인 파일 (보존)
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

## llms.txt (2026-12-29 추가, 2026-12-31 일본어 개편)

- `https://khc901115.github.io/myof-studio/llms.txt` — llmstxt.org 형식의 AI/LLM 안내 파일. H1 제목, 한국어·일본어 요약, 기본 정보(주소·좌표·영업시간·전화·예약·언어), 원데이클래스 7종(가격·소요시간), 정규반·창업반·주문제작·단체 출강, FAQ 9문항 요약, 日本語でのご案内, 공식 채널·섹션 앵커 링크를 담았습니다.
- `robots.txt` 주석에 llms.txt 주소를 안내합니다. `sitemap.xml`에는 넣지 않았습니다(사이트맵은 검색 색인용 HTML 페이지 목록이고, llms.txt는 AI 안내 파일).
- 가격·소요시간·영업시간·언어 정보가 바뀌면 `index.html`과 함께 `llms.txt`도 고쳐 주세요.

## 페이지에 담긴 내용

- 상호, 한 줄 소개, 위치·가는 법(건대입구역 1번 출구 도보 5분), 영업시간, 전화, 무료 주차 안내
- 강점: 일본 아이치현 정통 동양 목공 유학파 대표, 체계화된 문구·이모티콘·그림 각인 시스템, 한국어·일본어 진행(日本語対応OK)
- 원데이클래스 가격표 7종 (가격·소요시간·설명 — 2026-12-16 자작나무 스툴 90,000원 추가)
- 작품 갤러리 6장
- 정규반·창업반·주문제작·기업/학교 단체 출강 안내 — 2026-12-29 실측 업그레이드: 누적 160건+ 출장·단체 강의(2022~2026, 블로그 확인 104건 + 캘린더 기록 56건), 반복·재의뢰 기관 16곳(블로그 기록의 51.9%), SK하이닉스 24회, 단일 회차 최대 81명, 서울·경기·인천 전 지역 출강, 인기 단체 품목(원목 도마·타일 트레이)
- 위치·오시는 길 (주소 복사 버튼 포함), 예약·공식 채널 링크 5개
- FAQ 9문항 (초보자 참여, 소요시간·당일 수령, 레이저/우드버닝 각인, 커플/데이트, 주차, 단체 출강, 예약 방법, 정규반·창업반 차이, 한국어·일본어 수업)
- `<head>` 구조화 데이터
  - `LocalBusiness` — 주소(PostalAddress), 좌표(37.538072, 127.074986), 영업시간(매일 09:00–21:00), priceRange, sameAs(인스타 2·카카오맵·블로그·예약), `knowsLanguage: ["ko","ja"]`, `hasOfferCatalog`(원데이클래스 Offer 7종), `potentialAction`(ReserveAction)
  - `FAQPage` — 한국어 9문항 + 일본어 8문항, `inLanguage: ["ko","ja"]`
- 한국어 기본 + 상단 **日本語 / 한국어** 토글 (전환 시 `<html lang="ja">`, `<title>`, meta description도 함께 변경)

## 배포 주소 — GitHub Pages

- 실제 주소: `https://khc901115.github.io/myof-studio/` (저장소 `khc901115/myof-studio`, GitHub Pages 소스가 `gh-pages` 브랜치로 잡혀 있어 `main`과 `gh-pages` 양쪽에 같은 커밋을 푸시합니다)
- `index.html`의 canonical·og:url·og:image·twitter:image·JSON-LD(LocalBusiness `@id`/`url`/`image`, Offer itemOffered provider, FAQPage `@id`), `robots.txt`의 Sitemap, `sitemap.xml`의 loc·image:loc에 위 주소가 반영되어 있습니다.
- IndexNow 키 파일: `090961c3817d863abce6d0652e02eb80.txt` (내용: `090961c3817d863abce6d0652e02eb80`)

## 검증 기록

### 2026-12-31 (한국어·日本語 개편)

- JSON-LD 2블록 `json.loads` 통과(LocalBusiness·FAQPage), HTML 태그 균형 오류 0, `ko`/`ja` 스팬 177/177, `.en` 잔여 0.
- 라이브 URL HTTP 200: `/`, `/llms.txt`, `/sitemap.xml`, `/robots.txt`, `/google6f782ffa38829d2f.html`.
- IndexNow 재제출 확인, 라이브 브라우저에서 한국어 화면·`日本語` 토글 화면 스크린샷 저장(`downloads/myof-ko-20261231.png`, `downloads/myof-ja-20261231.png`).
- 상세: `handoffs/🇯🇵-공식-웹페이지-한국어-일본어-日本語ok-개편-배포/plan.md` 및 `projects/maiob-growth/STRATEGY.md`.

### 2026-12-16 (초기 배포)

- **구문 검증(Python)**: JSON-LD 2블록 `json.loads` 통과, HTML 태그 균형 오류 0, CSS 중괄호 243/243, ko/en 스팬 155/155, 내부 앵커·이미지 경로 누락 0, `robots.txt` 필수 크롤러 8종 + Sitemap 확인, `sitemap.xml` XML 파싱 통과.
- **로컬 HTTP 서버 테스트**: `python3 -m http.server`로 index.html·robots.txt·sitemap.xml·이미지 6장 모두 200 응답 확인.
- **브라우저 렌더링 확인**: 데스크톱 1920×945 · 모바일 390×844 뷰포트에서 확인.
- **스크린샷**: `downloads/myof-site-preview.png` (데스크톱 전체 페이지, 1920×7453)

## 확인·관리 메모

- 가격·소요시간·영업시간은 2026-12-16 기준입니다. 바뀌면 `index.html`의 가격 카드, `<title>`/description, JSON-LD `hasOfferCatalog`·`priceRange`를 함께 고쳐 주세요.
- JSON-LD에는 확인되지 않은 정보(평점·리뷰 수, 결제수단 등)를 넣지 않았습니다. 실제 데이터가 생기면 추가하면 좋습니다.
- 동작 스크립트: 언어 토글(새로고침 시 한국어 기본으로 시작), 모바일 메뉴, 주소 복사, FAQ 한 개씩 열기.
- Google Search Console 소유권 확인 메타태그(`google-site-verification`)와 `google6f782ffa38829d2f.html`은 반드시 보존합니다.
