# wonny-weather · 날씨 위젯

> **무료로 사용하세요.** 누구나 무료로 쓰고, 고치고, 나눌 수 있습니다. (MIT License)
>
> **Free to use.** Anyone may use, modify, and share this for free. (MIT License)

[한국어](#한국어) · [English](#english)

![홈화면 위젯 2×5](screenshots/widget.jpg)

| 온도 | 옷차림 | 체감 |
|---|---|---|
| ![온도](screenshots/app-temperature.jpg) | ![옷차림](screenshots/app-outfit.jpg) | ![체감](screenshots/app-feels-like.jpg) |

| 강수 | 바람 | 습도 |
|---|---|---|
| ![강수](screenshots/app-precipitation.jpg) | ![바람](screenshots/app-wind.jpg) | ![습도](screenshots/app-humidity.jpg) |

| 일별 펼침 | 상세 |
|---|---|
| ![일별 펼침](screenshots/app-daily-expanded.jpg) | ![상세](screenshots/app-detail.jpg) |

---

## 한국어

날씨날씨 스타일의 날씨 앱 + 홈화면 위젯입니다. Muse 스페이스로 만들어졌고, 이 저장소에는 같은 앱을 다시 만들 수 있는 **원샷 프롬프트**와 **상세 스펙**이 들어 있습니다.

### 무엇을 보여주나요

- **브리핑 한 줄** — "오늘은 약간 쌀쌀해요! 어제보다 3° 낮아요" 같은 아침/저녁 브리핑
- **옷차림 추천** — 체감온도·바람·습도·강수를 보고 아이콘으로, 이유와 함께
- **미세먼지** — WHO 기준 8단계 등급을 색으로 직관적으로 (좋을 땐 조용히, 나쁠 땐 강하게)
- **시간별 예보** — 지금부터 내일 24시까지, 그 뒤는 일별을 눌러서
- **일별 예보** — 날짜를 누르면 그날 0–23시 시간별이 펼쳐짐
- **하단 탭** — 온도 / 옷차림 / 체감 / 강수 / 바람 / 습도
- **홈화면 위젯 2×5** — 현재온도, 최저(파랑)·최고(빨강), 어제 비교, 미세먼지, 앞으로 5일. 배경은 순수 검정/흰색이라 홈화면과 자연스럽게 붙습니다.

### 위치

- 특정 동네에 고정되지 않습니다. **어디든 검색해서 정할 수 있고**, 앱과 위젯이 같은 위치를 따릅니다.
- 현재 위치 버튼은 누른 기기의 위치를 쓰고, 실제 동네 이름으로 표시됩니다.
- 최근/즐겨찾기 위치를 저장합니다.

### 데이터와 새로고침

- 실제 날씨 API를 씁니다: 기본 **Open-Meteo**, 한도 초과 시 **MET Norway**로 자동 전환 (미세먼지는 Open-Meteo).
- 데이터가 1시간 단위라 **매 정시+10분**이 지나야 다시 가져옵니다. 그 전에는 캐시를 써서 API 한도를 낭비하지 않습니다.
- 주기적으로 깨우는 작업은 없습니다. 앱을 열거나 위젯이 그려질 때만 조회합니다.
- 오래된 값은 "오래된 값"으로 표시합니다. 옛날 숫자가 새것처럼 보이지 않게요.
- 출처는 앱 하단에 표시됩니다. 기상청 원본과 다를 수 있습니다.

### 디자인 원칙

- **심플 이즈 더 베스트** — 더하기보다 빼기. 과한 요소는 감점.
- 최저는 파랑, 최고는 빨강 — 모든 화면에서 같은 규칙.
- 미세먼지는 좋을 때 조용하게, 나쁠 때 강하게.
- 없는 값은 비워둡니다. "정보 없음"도, 가짜 숫자도 없습니다.

### 어떻게 만드나요

1. [ `FINAL_SPEC.md`](FINAL_SPEC.md)(최우선) + [`PROMPT.md`](PROMPT.md) + [ `SPEC.md`](SPEC.md) + [`fixtures.json`](fixtures.json) + [`icons/`](icons/) + [`screenshots/`](screenshots/)를 Muse(또는 코딩 에이전트)에 함께 주세요. 프롬프트만으로는 레이아웃 감각과 엣지 케이스가 재현되지 않습니다.
2. SPEC의 수용 기준 체크리스트로 캡처 검증하고, 비판 루프를 95점까지 돌리세요. WORKLOG는 이력 참고용(폐기 결정 포함, 적용 금지), 충돌 시 FINAL_SPEC 우선.
3. 만들어진 스페이스를 홈화면에 위젯으로 추가하세요.

### 파일

| 파일 | 설명 |
|---|---|
| `README.md` | 이 설명 페이지 (한글/영어) |
| `PROMPT.md` | 원샷 제작 프롬프트 |
| `FINAL_SPEC.md` | 현행 확정 명세 (정답, 충돌 시 최우선) |
| `SPEC.md` | 상세 스펙 (화면·데이터·새로고침·엣지 케이스·수용 기준) |
| `WORKLOG.txt` | 전체 작업 내역 1,075줄 (비판 루프 35라운드 상세 포함) |
| `screenshots/` | 실기기 스크린샷 9장 (재현 정답 화면) |
| `fixtures.json` | 검증 픽스처 입력-기대 쌍 |
| `icons/` | 날씨/얼굴/옷 SVG 아이콘 에셋 |
| `screenshots/states/` | 상태 화면 실캡처+렌더 |
| `LICENSE` | MIT — 무료 사용 |

---

## English

A 날씨날씨-style weather app + home-screen widget, built as a Muse Space. This repository contains a **one-shot prompt** and a **detailed spec** so anyone can rebuild the same app.

### What it shows

- **One-line briefing** — e.g. "A bit chilly today! 3° lower than yesterday"
- **Outfit recommendation** — icons based on feels-like temperature, wind, humidity, and precipitation, with the reason
- **Fine dust** — WHO-based 8-step grade shown by color (quiet when good, strong when bad)
- **Hourly forecast** — from now to tomorrow 24:00; later days via the daily list
- **Daily forecast** — tap a day to expand its 0–23h hourly forecast
- **Bottom tabs** — Temperature / Outfit / Feels-like / Precipitation / Wind / Humidity
- **2×5 home-screen widget** — current temperature, low (blue) / high (red), yesterday comparison, fine dust, next 5 days. Pure black/white background blends with the home screen.

### Location

- Not fixed to any neighborhood. **Search and set any place**; app and widget follow the same saved location.
- The current-location button uses the device you press it on and shows the actual neighborhood name.
- Recent/favorite locations are saved.

### Data & refresh

- Real weather APIs: **Open-Meteo** by default, automatic fallback to **MET Norway** when the quota is exhausted (fine dust stays on Open-Meteo).
- Data is hourly, so it refetches only after **each hour + 10 minutes**; before that it uses cache and doesn't waste API quota.
- No periodic background jobs. It fetches only when the app opens or the widget renders.
- Stale values are labeled as stale — old numbers never pretend to be live.
- The source is shown at the bottom of the app. Values may differ from the Korea Meteorological Administration.

### Design principles

- **Simple is best** — subtract rather than add; excess is a deduction.
- Low = blue, high = red, on every surface.
- Fine dust: quiet when good, strong when bad.
- Missing values stay blank — no "no info", no fake numbers.

### How to build it

1. Give Muse (or a coding agent) [ `FINAL_SPEC.md`](FINAL_SPEC.md) (wins conflicts) + [`PROMPT.md`](PROMPT.md) + [ `SPEC.md`](SPEC.md) + [`fixtures.json`](fixtures.json) + [`icons/`](icons/) + [`screenshots/`](screenshots/) together. The prompt alone won't reproduce layout feel and edge cases.
2. Verify with SPEC's acceptance checklist and run the critique loop to 95. WORKLOG is history only (contains retired decisions, do not apply); FINAL_SPEC wins conflicts.
3. Add the resulting Space to your home screen as a widget.

### Files

| File | Description |
|---|---|
| `README.md` | This page (Korean/English) |
| `PROMPT.md` | One-shot build prompt |
| `FINAL_SPEC.md` | Final spec (source of truth, wins conflicts) |
| `SPEC.md` | Detailed spec (screens, data, refresh, edge cases, acceptance criteria) |
| `WORKLOG.txt` | Full work log, 1,075 lines (incl. 35 critique rounds in detail) |
| `screenshots/` | 9 real-device screenshots (reproduction reference) |
| `fixtures.json` | Verification fixtures (input/expected pairs) |
| `icons/` | Weather/face/outfit SVG icon assets |
| `screenshots/states/` | State-screen captures and renders |
| `LICENSE` | MIT — free to use |
