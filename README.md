# 은쵸 보드

은총 님의 장학금·근로, 기프티콘 설문, 네이버페이, 뷰티 샘플, 택배, 관심사를 한 화면에 모은
아이소메트릭 대시보드입니다. 외부 이미지·폰트 없이 HTML/CSS/JS와 직접 그린 SVG만으로 동작해요.

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 화면 전체 (방 SVG·CSS·JS가 모두 안에 들어 있어요) |
| `data.json` | **매일 바뀌는 데이터.** 요약·분류·항목이 여기에만 있어요 |
| `manifest.webmanifest` | 홈 화면 앱(PWA) 설정 |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-180.png` | 홈 화면 아이콘 |
| `README.md` | 이 문서 |

`index.html` 안에는 `data.json`의 사본이 `#fallback-data`로 들어 있습니다.
페이지를 열면 `fetch('data.json')`을 먼저 시도하고, 실패하면(예: 파일로 직접 열기) 내장 사본을 씁니다.
그래서 인터넷에 올리지 않아도 열리지만, **매일 갱신은 `data.json`만 고치면** 됩니다.

## 매일 아침 갱신하는 법

1. `data.json`의 `updatedAt`(ISO 시각, +09:00)과 `updatedLabel`(사람이 읽는 시각)을 오늘로 바꿉니다.
2. `items`에서 끝난 일은 `"status": "done"`으로, 새 일은 항목을 추가합니다.
3. `summary`의 숫자(설문 건수·포인트 잔액·배송 건수)를 갱신합니다. `"value": "auto"`인 항목은 화면이 직접 계산합니다.
4. (선택) `index.html`의 내장 사본도 맞추려면 이 저장소 밖의 빌드 스크립트를 실행합니다:
   `python3 handoffs/🎨-아이소메트릭-대시보드-웹앱-제작/build/build.py`
   — `data.json`을 읽어 `index.html`의 fallback 블록만 다시 씁니다. (안 해도 웹에서는 최신)
5. 커밋 & 푸시하면 GitHub Pages가 1분 안에 반영합니다.

### `items` 한 항목의 모양

```json
{
  "id": "dit-work-career",            // 고유 id
  "cat": "desk",                      // desk | gift | coin | beauty | parcel | window
  "status": "progress",               // progress(진행중) | waiting(대기) | done(완료)
  "title": "동계방학 취업지원센터 국가근로",
  "meta": "방문접수 · 1명 · 진리관 1층 051-860-3075",
  "deadline": "2026-12-03T17:00:00+09:00",  // 없으면 null
  "deadlineLabel": "12/3(목) 17:00",        // 화면에 보이는 문구
  "note": "…",                         // 2~3줄 설명
  "prize": "커피 1만 원 · 200명",      // 설문 경품 (없으면 생략)
  "url": "https://…",                  // 없으면 null
  "tags": ["근로", "교내"]              // 검색에만 쓰임
}
```

`deadline`은 `+09:00` 형식이어야 D-day가 한국 시간 기준으로 계산됩니다.
`status`가 `done`이면 D-day 대신 '완료'로 표시되고 목록 뒤로 정렬됩니다.

## 방 안의 가구 → 영역

| 가구 | 영역 | 내용 |
|---|---|---|
| 💻 책상·노트북 | `desk` | 장학금·국가근로·청년 지원 |
| 🎁 선물상자·메모판 | `gift` | 공공기관 기프티콘 설문 |
| 💰 돼지저금통 | `coin` | 네이버페이 포인트 |
| 💄 화장대·거울 | `beauty` | 화장품 무료샘플·체험단 |
| 📦 택배 상자 | `parcel` | 배송·쇼핑·카드 |
| 🌿 창문 | `window` | 관심사·부업·방학 계획 |

가구를 누르면 아래 목록이 그 영역으로 필터링되고, 주소에 `#desk`처럼 남아 링크로 공유할 수 있어요.

## GitHub Pages에 올리기

1. 이 폴더를 저장소에 올립니다. (`index.html`이 `dashboard/index.html`에 있다면 그대로)
2. 저장소 → Settings → Pages → **Deploy from a branch**
3. Branch: `main`, Folder: `/ (root)` 또는 `/dashboard`
4. 잠시 뒤 `https://<아이디>.github.io/<저장소>/` (또는 `…/dashboard/`)로 열립니다.
5. 아이폰 Safari에서 열고 **공유 → 홈 화면에 추가** → 이름이 `은쵸 보드`인지 확인 → 추가

`.nojekyll` 파일이 있어서 Jekyll 처리 없이 그대로 올라갑니다.

## 아이폰 홈 화면(PWA)

- `apple-mobile-web-app-capable`, `apple-mobile-web-app-title=은쵸 보드`, `viewport-fit=cover`,
  `env(safe-area-inset-*)` 패딩이 적용되어 있어요.
- 홈 화면에서 열면 주소창 없이 전체 화면으로 뜨고, 상태바와 노치를 피해서 그려집니다.
- 서비스 워커는 넣지 않았습니다. 매일 데이터가 바뀌므로 캐시가 남는 것보다 항상 새로 받는 편이 안전해요.
  (오프라인에서는 마지막으로 내장된 사본이 보입니다.)

## 화면 기능

- 방 가구 탭 → 영역 필터 + 부드러운 스크롤 + 강조 애니메이션
- 검색(제목·설명·경품·태그), 상태 필터(전체/진행중/대기/완료), 영역 탭
- D-day 자동 계산 (`D-3`, `내일`, `D-DAY`, `기간 지남`)
- 다크/라이트 전환 (시스템 설정을 따르고, 바꾸면 기억합니다)
- 📱 버튼 → 홈 화면 추가 안내, ↻ 버튼 → `data.json` 다시 불러오기
- 날씨·미세먼지는 Apple Weather / AirKorea 출처 표기를 함께 표시합니다.
