# 지우의 추천템 · Jiwoo's Picks

지우(Jiwoo, @jiwoo.daily.kr)의 무료 상품 추천 링크 모음 페이지입니다.
정적 파일만으로 동작하며 GitHub Pages에 그대로 배포됩니다.

- 라이브: https://sayomura1433-dot.github.io/jiwoo-picks/
- 구성: `index.html` (화면·스타일·스크립트), `items.json` (아이템 데이터), `assets/` (프로필·무드 이미지)

## 아이템 추가·수정

`items.json` 의 `items` 배열만 고치면 페이지가 바로 반영됩니다.

```json
{
  "id": "lipbalm-stick",
  "name": "고보습 립밤 스틱",
  "nameEn": "Moisture Lip Balm Stick",
  "category": "beauty",            // daily | beauty | cafe
  "emoji": "💄",
  "colors": ["#f7d2c9", "#dd8b83"], // 썸네일 그라데이션
  "desc": "카드에 보이는 한 줄 설명",
  "tags": ["#립밤", "#고보습"],
  "badge": null,                   // "지우 PICK" 같은 배지, 없으면 null
  "searchQuery": "고보습 립밤 스틱",
  "links": { "coupang": null, "naver": null },
  "affiliate": false
}
```

카테고리를 새로 만들려면 `categories` 배열에 `{ "key": "...", "label": "..." }` 를 추가하고
`CAT_LABEL` 은 자동으로 채워지므로 `index.html` 수정은 필요 없습니다.

## 제휴 링크 연결 (쿠팡 파트너스 · 네이버 쇼핑 커넥트)

개별 상품 링크가 발급되면 해당 아이템에만 아래처럼 넣습니다.

```json
"links": {
  "coupang": "https://link.coupang.com/a/...",
  "naver": "https://naver.me/..."
},
"affiliate": true
```

- `affiliate: true` 이면 카드 하단 문구가 제휴 안내로 바뀌고 링크에 `rel="sponsored"` 가 붙습니다.
- `links` 가 `null` 이면 `searchQuery` 로 쿠팡·네이버 **검색 결과**에 연결됩니다. (허위 링크 없음)
- 고지 문구는 `index.html` 하단 Disclosure 에 있습니다.
  "이 페이지의 제휴 링크를 통해 구매 시 일정액의 수수료를 제공받을 수 있습니다."

## 배포

`main` 브랜치에 push 하면 GitHub Pages가 자동 반영됩니다 (Settings → Pages: `main` / `/ (root)`).
