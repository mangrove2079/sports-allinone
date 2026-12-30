# 스포츠올인원 — 시즌별 스포츠·안전 필수템 셀렉트샵

- 공개 주소: https://mangrove2079.github.io/sports-allinone/
- 인스타그램: https://www.instagram.com/sports_allinone_/ · 스레드: https://www.threads.com/@sports_allinone_ (`@sports_allinone_`)
- 문의: khslab0508@gmail.com

모바일 퍼스트 정적 웹페이지 1장 + 데이터 파일 1개 구조입니다. 외부 라이브러리 없이 GitHub Pages에서 무료로 열립니다.

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 페이지 본체 (디자인·레이아웃·동작 전부 포함) |
| `data/items.json` | **상품 슬롯 28개 · 카테고리 탭 8개 · 확장 플랫폼 데이터 (여기만 고치면 됨)** |
| `data/items.js` | `items.json` 미러 (파일을 더블클릭으로 열 때만 쓰는 보조 파일, 자동 생성) |
| `assets/logo.webp` · `assets/logo.jpg` | 공식 `스포츠올인원` 로고 (히어로 배지·푸터) |
| `assets/favicon.png` · `assets/apple-touch-icon.png` | 파비콘·홈화면 아이콘 |
| `assets/og-image.jpg` | SNS 공유 미리보기 이미지 (1200×630) |
| `tools/build_items_js.py` | `items.json` → `items.js` 미러 생성 스크립트 |
| `tools/shoot.mjs` | 로컬 검증 + 미리보기 캡처 스크립트 |
| `preview-mobile-v2.png` | 모바일 390×844 첫 화면 캡처 |
| `preview-mobile-v2-full.png` | 모바일 390px 전체 페이지 캡처 |
| `preview-desktop-v2.png` | 데스크톱(1200px) 캡처 |

## 로컬 미리보기

- **가장 쉬운 방법 (권장)**: 이 폴더에서
  ```
  python3 -m http.server 8000
  ```
  실행 후 브라우저에서 `http://localhost:8000` 열기 → `data/items.json`을 실시간으로 읽습니다.
- `index.html`을 더블클릭(file://)으로 열어도 `data/items.js` 미러로 화면은 그대로 보입니다.
  단, 이때는 `items.json`을 고쳐도 미러를 다시 만들어야 반영되니 서버로 여는 쪽이 안전합니다.
- 검증·캡처: `/workspace/.tools/node20/bin/node tools/shoot.mjs` (결과는 `tools/verify-report.json`)

## 카테고리 탭 순서 (1월 판매량 순)

`전체` → `🥗 다이어트·건강식(diet)` → `🏋️ 실내·홈트(fitness)` → `❄️ 스키·방한(ski)` → `⛳ 파크골프(parkgolf)` → `🏃 러닝(running)` → `🛟 안전·보호대(safety)` → `🌊 다이빙·수상(diving)`

- `data/items.json`의 `categories` 순서가 탭 순서, `items` 배열 순서가 `전체` 탭에서의 노출 순서입니다.
- 각 카테고리 4개씩, 총 28개 슬롯입니다.

## 쿠팡 파트너스 링크 붙이는 법

`data/items.json` 의 해당 상품 항목에서 네 칸만 채우면 카드가 **자동으로 `🔥 지금 바로 살 수 있는 PICK` 하이라이트 카드**로 바뀝니다.

```json
{
  "id": "ski-gloves",
  "category": "ski",
  "slot": "방수 스키장갑",
  "icon": "gloves",
  "placeholder": "상품명·가격·쿠팡 파트너스 링크 입력 예정",
  "title": "실제 상품명 그대로",
  "price": "12,800원",
  "image": "https://... (상품 이미지 주소, 없으면 null)",
  "url": "https://link.coupang.com/a/...",
  "note": "로켓배송 · 12/31 기준가"
}
```

- `url`이 있으면 상단 PICK 하이라이트 카드(코랄 레드 버튼·`쿠팡 파트너스` 배지·`로켓배송` 배지·큰 가격)로, 없으면 `준비 중` 카드로 표시됩니다.
- `note`에 `로켓`(예: `로켓배송` · `로켓프레시`)이 들어 있으면 골드 `🚀 로켓배송/로켓프레시` 배지가 붙고, 나머지 문구(`12/31 기준가` 등)는 가격 옆 골드 칩으로 표시됩니다.
- 주연님 규칙: **상품은 무조건 로켓으로** — 연결되는 상품은 모두 로켓배송·로켓프레시인지 확인해 주세요.
- `title`이 `null`이면 `slot`(추천 카테고리 이름)이 제목으로 보입니다.
- `price`는 실제 판매가를 그대로 적어 주세요(지어낸 가격 금지). `image`는 상품 이미지 URL, 없으면 아이콘으로 표시됩니다.
- 고친 뒤 서버로 보고 있다면 새로고침만 하면 끝. 더블클릭 미리보기라면 `python3 tools/build_items_js.py` 한 번 실행.
- 가짜 가격·가짜 리뷰·별점·임시 제휴 URL은 넣지 않습니다.

### 현재 연결된 실제 상품 3건 (유지 필수)

| id | 상품명 | 가격 | 링크 | 비고 |
|---|---|---|---|---|
| `diet-chicken` | 맛있닭 소스 통 닭가슴살 혼합, 100g, 50개 | 67,000원 | https://link.coupang.com/a/jUKTmeMjqS | 로켓프레시 · 100g당 1,340원 · 12/31 기준가 |
| `ski-gloves` | 스노우캘리 남여공용 터치 분실방지 스키 장갑 | 12,800원 | https://link.coupang.com/a/jUJMBlNi9c | 로켓배송 · 12/31 기준가 |
| `pg-case` | YASINDAYA 파크골프 멀티파우치 공 홀더 허리 힙색, 레드 | 25,970원 | https://link.coupang.com/a/jUJVLrFmeG | 로켓배송 · 12/31 기준 역대최저가 |

## 디자인 메모

- 톤: 야놀자·무신사처럼 선명한 쇼핑몰 카드 스타일 — 순백(`#FFFFFF`) + 연쿨그레이(`#F5F6F8`) 서피스
- 히어로 배너: 딥 블랙-네이비(`#111827`) → 일렉트릭 코발트(`#1D4ED8`) 그라디언트 + 공식 로고 흰색 둥근 카드 + 골드 포인트 배지
- 포인트 컬러: 코랄 레드(`#FF3459`, 바로 구매 PICK 배지·CTA), 골드(`#F59E0B`, 로켓배송·협업), 차콜(`#111827`)
- 탭: 스티키 필(pill) 바, 선택 탭은 볼드 블랙 + 코랄 카운트
- 카드: 모바일 2열 → 620px 이상 3열 → 960px 이상 4열, 시즌별 컬러 틴트(블루·그린·앰버·틸·코랄·스카이·라임)
- 보라색 계열 0건 (공식 로고 이미지 내 색상 제외)
- 폰트: Pretendard (CDN), 네트워크 없으면 시스템 한글 폰트로 대체

## 공개 전 체크리스트

1. 쿠팡 파트너스 승인 상품은 `data/items.json`에 링크 입력 후 `python3 tools/build_items_js.py`
2. 푸터 쿠팡 파트너스 고지 문구는 **그대로 유지** (필수)
3. 문의 이메일은 `khslab0508@gmail.com` 유지
4. GitHub Pages에 올릴 때 `index.html` + `data/` + `assets/` 함께 업로드
