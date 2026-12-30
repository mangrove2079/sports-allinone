# 스포츠올인원

시즌별 스포츠·아웃도어·안전 필수템을 모아 소개하는 모바일 퍼스트 셀렉트샵 페이지입니다.
정적 페이지 1장(`index.html`)과 상품 데이터(`data/items.json`)로 동작하며, 외부 라이브러리 없이 GitHub Pages에서 무료로 열립니다.

- 공개 주소: https://mangrove2079.github.io/sports-allinone/
- 문의: khslab0508@gmail.com

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 페이지 본체 (디자인·레이아웃·동작 포함) |
| `data/items.json` | 상품 목록·카테고리 탭·안내 문구 데이터 |
| `data/items.js` | `items.json` 미러 (`file://`로 열 때 쓰는 보조 파일) |

## 상품 정보 고치는 법

`data/items.json`의 해당 상품 항목에서 아래 항목을 채우면 카드가 자동으로 링크 카드로 바뀝니다.

```json
{
  "id": "ski-gloves",
  "category": "ski",
  "slot": "방수 스키장갑",
  "icon": "gloves",
  "title": "실제 상품명 그대로",
  "price": "12,900원",
  "image": "https://... (상품 이미지 주소, 없으면 null)",
  "url": "https://link.coupang.com/a/...",
  "note": null
}
```

- `url`이 `null`이면 "준비 중" 상태로 남습니다.
- `title`이 `null`이면 `slot` 이름이 제목으로 보입니다.
- `price`에는 실제 판매가만 적습니다.
- 수정 후 `data/items.js`의 `window.SPORTS_ITEMS` 값도 같은 내용으로 맞춰 주세요.

## 고지

이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
