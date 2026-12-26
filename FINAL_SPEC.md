# 현행 확정 명세 · Final spec (이 파일이 정답)

이 파일은 현재 라이브 앱의 확정 상태만 기술한다. `WORKLOG.txt`는 이력이며,
폐기된 결정(위젯 출처 표기, 15분 재조회, 미세먼지 두 줄 칩, 위젯 범례 등)이
섞여 있으니 재현 시 이 파일과 충돌하면 이 파일이 우선한다.

## 화면 확정 구조
- 앱 헤더: 위치핀+장소명+현재위치 배지(해당 시)+▾ / 기준 시각 / 새로고침 버튼.
- 큰 온도: 아이콘+현재온도(반올림 정수, °).
- 보조줄(탭별 교체): 온도 탭="맑음 · 최저 -11° · 최고 1°",
  체감="맑음 · 체감 -15° · 북서풍 2.9m/s", 강수="맑음 · 오늘 예상 강수 1.7mm",
  바람="맑음 · 북서풍 2.9m/s · 약함", 습도="맑음 · 습도 52% · 쾌적함".
  어제 비교는 앱 보조줄이 아니라 위젯과 브리핑 맥락에 쓴다.
- 브리핑 한 줄, 칩 한 줄(미세먼지/옷차림), 시간별, 구분선, 일별, 상세 그리드, 출처 줄, 하단 탭.
- 상세 그리드(2열): 체감온도 / 자외선(오늘 최고·등급) / 바람(m/s+풍향·등급) /
  습도(%+등급) / 미세먼지(등급+PM2.5·PM10 µg/m³) / 일출·일몰(HH:MM · HH:MM).
- 위젯 medium(2×5): 장소/기준 시각, 아이콘+현재온도, 미세먼지 칩,
  어제 비교/최저·최고, 구분선, 5일(요일, 강수 mm, 아이콘, 최저/최고). 출처 없음.
- 위젯 small: 장소, 현재온도, 최저/최고, 미세먼지 등급, 기준 시각. 출처 없음.
- 위젯 large: medium 구성 + 시간별 일부 + 브리핑. 출처 없음.
- 라이트 위젯: 흰 배경, 검정 텍스트, 최저 파랑/최고 빨강 유지.
- 위치 시트: 검색 입력, 후보 목록(장소명+지역), 현재 위치 버튼("이 기기의 현재 위치"),
  최근/즐겨찾기 목록, 즐겨찾기 토글(별), 삭제. 선택 시 즉시 조회+시트 닫힘.
- 위치 미설정: 앱은 검색 안내+현재 위치 버튼만, 위젯은 "위치를 설정하세요".
- 오래된 값: 기준 시각 옆 "오래된 값" 호박색 작은 텍스트 한 번만.
- 조회 실패+캐시 없음: 실패 문구+다시 시도 버튼, 가짜 숫자 금지.

## 인터랙션 확정
- 일별 펼침: 한 번에 하나만. 같은 날짜 다시 누르면 접힘. 탭 전환 시 펼침 날짜 유지.
- 시간별 내부 스크롤: 핸들 드래그와 목록 스크롤 모두 가능, 페이지 스크롤과 분리.
  핸들 위치는 스크롤 비율을 따라감.
- 새로고침 버튼: 강제 조회, 진행 중 회전/비활성, 실패 시 오래된 값 표시 유지.
- 위젯 탭: 앱(스페이스) 열림. 탭 상태는 저장하지 않음(항상 온도 탭으로 시작).
- 칩: 미세먼지→상세 그리드로 스크롤, 옷차림→옷차림 탭.

## API 명세
### Open-Meteo 예보 (기본)
`GET https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&timezone=auto&past_days=1&forecast_days=11&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,weather_code,wind_speed_10m,wind_direction_10m,wind_gusts_10m&hourly=temperature_2m,relative_humidity_2m,apparent_temperature,precipitation_probability,precipitation,weather_code,wind_speed_10m,wind_direction_10m,wind_gusts_10m,uv_index,is_day&daily=weather_code,temperature_2m_max,temperature_2m_min,sunrise,sunset,uv_index_max,precipitation_sum,precipitation_probability_max`
- 현재값: current 필드. 시간별: hourly 배열을 현재 슬롯부터.
- 오늘 최저/최고: daily temperature_2m_min/max[오늘]. 어제 같은 시간: hourly에서 어제 같은 시각 temperature_2m.
- 체감: apparent_temperature 필드 그대로(자체 계산 금지).

### Open-Meteo 대기질 (미세먼지)
`GET https://air-quality-api.open-meteo.com/v1/air-quality?latitude={lat}&longitude={lon}&timezone=auto&hourly=pm2_5,pm10&forecast_days=2`
- 현재 슬롯 pm2_5/pm10 사용.

### MET Norway 폴백 (Open-Meteo 429 시)
`GET https://api.met.no/weatherapi/locationforecast/2.0/compact?lat={lat}&lon={lon}`
- User-Agent 헤더에 앱 이름/연락처 명시 필수(없으면 403).
- timeseries[].data.instant.details: air_temperature, relative_humidity,
  wind_speed(m/s→km/h 변환 시 ×3.6), wind_from_direction.
- next_1_hours/next_6_hours.summary.symbol_code → 날씨 코드로 매핑,
  details.precipitation_amount → 강수 mm. 강수확률 없음(null 유지).
- 체감: 아래 호주 기상청 공식으로 계산한다(단일 확정).
- 일별 최저/최고: timeseries를 현지 날짜로 집계. 먼 날짜는 6시간 간격.
- 429 이후 UTC 자정까지 Open-Meteo 예보 재시도 금지.

### 위치 검색/역지오코딩
- 기본: Open-Meteo Geocoding `https://geocoding-api.open-meteo.com/v1/search?name={q}&count=10&language=ko&format=json`
- 동 단위 보완: 아래 형제 동 의사코드(Nominatim) 참조. 수용: 이촌동→이촌1동·이촌2동 둘 다.
- 역지오코딩(현재 위치→동 이름): 좌표→행정동 이름을 주는 소스 사용,
  실패 시 구/시 이름까지만 표시하고 동을 지어내지 않는다.

## WMO 날씨 코드 → 아이콘/문구
| 코드 | 문구 | 아이콘 |
|---|---|---|
| 0 | 맑음 | 해/달 |
| 1,2 | 대체로 맑음/부분 흐림 | 해+구름/달+구름 |
| 3 | 흐림 | 구름 |
| 45,48 | 안개 | 안개 |
| 51,53,55 | 이슬비 | 구름+가는 비 |
| 56,57 | 언 이슬비 | 구름+비/눈 |
| 61,63,65 | 비 | 구름+비 (강도별 줄 수) |
| 66,67 | 언 비 | 구름+비/눈 |
| 71,73,75 | 눈 | 구름+큰 눈송이 하나 |
| 77 | 싸락눈 | 구름+눈송이 |
| 80,81,82 | 소나기 | 구름+굵은 비 |
| 85,86 | 눈 소나기 | 구름+눈송이 |
| 95,96,99 | 천둥번개 | 구름+번개 |
- 밤(is_day=0)에는 해 계열을 달 계열로 교체. 일별 아이콘은 낮 기준.

## 미세먼지 WHO 8단계 (PM2.5 기준, µg/m³)
| 단계 | PM2.5 | 등급명 | 색 | 얼굴 |
|---|---|---|---|---|
| 1 | 0–5 | 최고 | #2E7CF6 | 활짝 웃음 |
| 2 | 6–10 | 좋음 | #3FA9F5 | 웃음 |
| 3 | 11–15 | 양호 | #35C4A0 | 미소 |
| 4 | 16–25 | 보통 | #7AC74F | 무표정 |
| 5 | 26–37 | 약간 나쁨 | #F2C230 | 찡그림 |
| 6 | 38–50 | 나쁨 | #F08A24 | 찡그림 강하게 |
| 7 | 51–75 | 매우 나쁨 | #E5484D | 마스크 |
| 8 | 76+ | 최악 | #8E44AD | 마스크+경고 |
- PM10도 같은 단계표로 환산해 더 나쁜 쪽을 표시 등급으로.
  PM10 구간: 0–10/11–20/21–30/31–50/51–75/76–100/101–150/151+.
- 1–3단계 칩 고스트, 4단계부터 점차 솔리드, 5단계 이상 브리핑 경고 한 문장.

## 옷차림 규칙 (체감온도 기준)
| 체감 | 상의 | 아우터 | 하의 | 준비물 |
|---|---|---|---|---|
| 28°+ | 반팔 | 없음 | 반바지 | 선크림 |
| 23–27° | 반팔 | 얇은 셔츠 | 얇은 바지 | - |
| 20–22° | 긴팔 | 가디건 | 긴바지 | - |
| 17–19° | 맨투맨 | 자켓 | 긴바지 | - |
| 12–16° | 맨투맨 | 코트/자켓 | 긴바지 | - |
| 9–11° | 니트 | 코트 | 기모 바지 | 목도리 |
| 5–8° | 니트 | 패딩 | 기모 바지 | 목도리·장갑 |
| 0–4° | 맨투맨 | 롱패딩 | 기모 바지 | 목도리·장갑·핫팩 |
| -1° 이하 | 맨투맨 | 롱패딩 | 기모 바지 | 목도리·장갑·핫팩 |
- 강수 시 준비물에 우산 추가(눈이면 방한화). 바람 8m/s 이상이면 한 단계 따뜻하게.
- 시간별 아이콘 최대 4개: 상의·아우터·하의·준비물 순, 바뀔 때만 표시.
- 제목 예: "맨투맨 + 롱 패딩". 이유는 남은 오늘 최고 체감 기준 문구.

## 브리핑 문구 규칙 (우선순위 순, 한 줄만)
1. 미세먼지 5단계+: "미세먼지가 나빠요. 마스크 챙기세요."
2. 눈 시작: "오후 4시부터 눈이 와요. 미끄럼 조심하세요."
3. 비 시작: "오후 3시부터 비가 와요. 우산 챙기세요."
4. 일교차 10°+: "일교차가 12°로 커요."
5. 어제 비교 ±3°+: "어제보다 5° 낮아요." / "어제보다 3° 높아요."
6. 기본: 상태 기반 한 줄. 예 "맑고 쌀쌀한 하루예요."
- 두 문장 이상 금지. 숫자는 실제 데이터에서만.

## 등급 문구
- 바람 m/s: <1.5 고요, <3.3 약함, <5.5 산들, <8 강함, <10.8 매우 강함, 그 이상 강풍.
- 습도 %: <30 건조, 30–60 쾌적함, 61–75 약간 습함, 76+ 습함.
- 자외선: 0–2 낮음, 3–5 보통, 6–7 높음, 8–10 매우 높음, 11+ 위험.

## 디자인 토큰 (스크린샷 실측 기반)
- 앱 배경: #055995 (깊은 파랑). 상세/펼침 카드: rgba(255,255,255,0.12).
- 텍스트: #FFFFFF, 보조 rgba(255,255,255,0.75).
- 최저 #8FD0FF, 최고 #FF9A7A (앱/위젯 공통 단일값).
  규칙은 최저 파랑/최고 빨강, 배경 대비 AA 확보.
- 위젯 다크 배경 #000000, 라이트 #FFFFFF. 위젯 텍스트 다크 #FFF/라이트 #111.
- pill: rgba(255,255,255,0.85) 배경, #055995 텍스트.
- 칩: 투명 배경, rgba(255,255,255,0.5) 테두리, 높이 44px, 반경 999px.
- 구분선: rgba(255,255,255,0.25) 1px.
- 타이포 확정값은 아래 토큰 확정 섹션 참조(현재온도 80px 등 단일값).
- 행 높이/패딩 확정값은 아래 토큰 확정 섹션 참조.
- 아이콘: SVG 자체 제작, 이모지 금지(옷 칩의 작은 옷 아이콘 제외 가능).
  날씨 아이콘 종류는 WMO 표, 옷 아이콘은 상의/아우터/하의/목도리/장갑/우산/방한화.

## 아키텍처 메모 (Muse 스페이스 전제)
- 저장 모델: places(id, label, region, lat, lon, timezone, isFavorite, isCurrentLocation, lastUsedAt),
  settings(selectedPlaceId 등), snapshots(날씨 캐시+fetchedAt+source+status).
- 액션: getstate, refreshweather, searchplaces, selectplace,
  selectexistingplace, reverseplace, togglefavorite, removeplace.
- 위젯은 스냅샷 렌더: 캐시 먼저 그리고, 경계 지났으면 조회 후 갱신.
- 개인 위치/좌표는 공유 패키지에 넣지 않는다.

## 검증 픽스처
픽스처 A (추운 맑음, 스크린샷 상태): 현재 -10°, 체감 -15°, 맑음, 최저 -11/최고 1,
일교차 12 → 브리핑 "일교차가 12°로 커요.", 옷차림 "맨투맨 + 롱 패딩",
미세먼지 PM2.5 9/PM10 11 → 좋음 고스트 칩.
픽스처 B (비): 오후 3시부터 비 0.6mm/h, 체감 14° → 브리핑 우산 문구,
강수 탭 접기 줄 "오후 3시부터 강수", 준비물 우산.
픽스처 C (미세먼지 나쁨): PM2.5 42 → 나쁨 솔리드 칩, 브리핑 마스크 경고.
경계 픽스처: fetchedAt 11:05/현재 11:09→캐시, 현재 11:10→재조회.


## 동 단위 지오코딩 실해법
- 1차: Open-Meteo Geocoding (language=ko).
- 2차(동 단위): OpenStreetMap Nominatim
  `GET https://nominatim.openstreetmap.org/search?q={검색어}&format=json&addressdetails=1&limit=10&accept-language=ko`
  User-Agent 필수, 초당 1회 이하. 응답 address의 suburb/quarter/neighbourhood에서 동 이름 추출.
- 검색어 정규화: 공백 제거 후 "이촌1동"→["이촌1동","이촌 1동","이촌동"] 변형으로 조회,
  결과에서 동 이름이 검색어 동과 일치/포함하는 후보를 우선 정렬, 중복 좌표 제거.
- 후보 합성: 동 후보가 1개만 나오면 같은 구 안의 형제 동(숫자만 다른 동)을
  Nominatim으로 추가 조회해 목록에 넣는다. 수용: "이촌동"→이촌1동·이촌2동 둘 다.
- 참고 좌표(중심 근사): 이촌1동 37.5225,126.9730 / 이촌2동 37.5160,126.9760.
  실제 선택 시에는 검색 결과 좌표를 쓴다.
- 역지오코딩: Nominatim reverse
  `GET https://nominatim.openstreetmap.org/reverse?lat={lat}&lon={lon}&format=json&addressdetails=1&accept-language=ko&zoom=14`
  address.suburb/quarter에서 동 이름, 없으면 borough/city_district, 없으면 city.
  동을 지어내지 않는다.

## MET symbol_code → WMO 코드
clearsky→0, fair→1, partlycloudy→2, cloudy→3, fog→45,
lightrain→61, rain→63, heavyrain→65, lightrainshowers→80, rainshowers→81,
heavyrainshowers→82, lightsnow→71, snow→73, heavysnow→75,
lightsnowshowers→85, snowshowers→85, heavysnowshowers→86,
sleet→66, lightsleet→56, heavysleet→67, rainandthunder→95,
snowandthunder→95, sleetandthunder→95. 접미사 _day/_night/_polartwilight 제거 후 매핑.
- 체감 공식 하나로 확정: 호주 기상청 apparent temperature
  AT = T + 0.33e − 0.70ws − 4.00, e = rh/100 × 6.105 × exp(17.27T/(237.7+T)),
  T=기온°C, ws=풍속 m/s, rh=상대습도%.
- 일별 집계: 강수는 next_1_hours가 있는 구간만 합산하고 next_6_hours와 중복 합산 금지.
  1시간 해상도가 끝난 뒤 날짜는 next_6_hours만 합산. 일출/일몰/UV 결측 시 비움.

## 공식 명세
- 반올림: 온도는 Math.round(0.5 올림, 음수는 -10.5→-10). mm 소수 1자리.
  m/s 소수 1자리. % 정수.
- 온도 pill 위치: 표시 구간 시간별 전체 최저~최고에 양쪽 2° 패딩,
  pct = (값-구간최저)/(구간최고-구간최저), 트랙 왼쪽 0%~오른쪽 100%로 선형.
  체감/바람/습도 pill도 같은 방식(각 지표 구간).
- 일별 막대: 전체 일별 최저의 최소~최고의 최대를 공통 스케일로,
  각 날짜 최저~최고 구간을 막대로. 강수 막대: min(mm,10)/10.
- 강수확률 표시: 확률 20% 미만이면 % 숨기고 mm만. 20% 이상 %와 mm 병기.
  확률 null이면 mm만.
- 풍향 16방위: 북, 북북동, 북동, 동북동, 동, 동남동, 남동, 남남동,
  남, 남남서, 남서, 서남서, 서, 서북서, 북서, 북북서. 각 22.5°, 북=337.5–22.5°.
  표기는 "북서풍"처럼 방위+풍.
- 시각 표기: "오전 12:00 기준", 시간별 "지금/오전 1시/오후 4시",
  자정은 일별 펼침에서 "자정", 날짜 "12.27", 요일 한 글자.
- 시간별 목록 높이: 5행 표시 후 내부 스크롤. 핸들 높이 64px, 너비 18px,
  오른쪽 가장자리 안쪽 4px, 위치는 스크롤 비율 선형.
- 자동 스크롤: 펼친 날짜 헤더가 탭바 위 16px 지점에 오게.

## 디자인 토큰 확정값
- 폰트: Pretendard CDN 고정(아래 링크), 굵기 제목 700/본문 500/보조 400.
- 현재온도 80px/700, 섹션 제목 17px/700, 본문 16px, 보조 14px, 캡션 13px.
- 위젯 현재온도 52px/700, 위젯 장소 16px/600, 5일 요일 14px/600, 5일 온도 15px/600.
- 패딩: 화면 좌우 18px, 섹션 간격 24px, 행 높이 시간별 52px/일별 60px.
- pill: 높이 36px, 최소 너비 64px, 반경 999px. 칩 높이 44px.
- 위젯 medium 내부: 상단 행 24px, 온도 행 64px, 비교 행 24px, 구분선, 5일 행 나머지.
  small: 장소 18px, 온도 40px, 최저/최고 15px, 칩 32px.
  large: medium + 브리핑 20px + 시간별 4행.
- 아이콘 형태: 달은 초승달 실루엣 #DCEEFF, 해는 원+8방향 광선 #FFC531,
  구름은 둥근 뭉게 실루엣 #FFFFFF, 비는 파란 사선 3줄, 눈은 큰 눈송이 하나,
  얼굴은 원+눈/입 곡선으로 등급 표정, 옷은 단색 실루엣(상의 노랑, 아우터 회청,
  하의 흰색, 목도리 빨강). 이모지 대체 금지.

## 옷차림/브리핑 세부
- 옷차림 제목 기준 체감: 남은 오늘 중 최고 체감. 이유 문구도 같은 기준 명시.
- 준비물 우선순위(4개 초과 시): 우산/방한화 > 목도리 > 장갑 > 핫팩 > 선크림.
- 비/눈 시작 탐지: 현재 슬롯 이후 24시간 내 precipMm>0인 첫 슬롯 시각.
  코드가 눈 계열이면 눈 문구, 비 계열이면 비 문구.
- 브리핑 기본 템플릿: 맑음 "맑은 하루예요.", 흐림 "흐린 하루예요.",
  추위(체감 -10 이하) "매서운 추위예요. 따뜻하게 입으세요.",
  더위(체감 30+) "무더운 하루예요. 수분 챙기세요."

## 상태 화면 (screenshots/states/ 렌더 참조)
- 위치 시트: 하단 시트, 검색 입력(돋보기+placeholder "동네 검색"),
  현재 위치 버튼 행, 최근/즐겨찾기 섹션, 후보 행(장소명 bold+지역 보조+별 토글).
  검색 디바운스 300ms, 후보 정렬은 동 일치 우선→거리/인구순.
- 위치 미설정: 중앙 아이콘+"위치를 설정하세요"+검색 버튼+현재 위치 버튼.
- 조회 실패: 중앙 문구+"다시 시도" 버튼, 캐시 있으면 캐시+오래된 값 표시.
- 미세먼지 나쁨: 칩 솔리드 등급색+흰 텍스트, 브리핑 마스크 경고.
- 라이트 위젯: 흰 배경, 검정 텍스트, 칩 아웃라인 회색, 최저/최고 색 유지.
- 비 오는 낮: 배경은 같은 파랑, 아이콘 구름+비, 강수 탭 접기 줄 없음(바로 강수 행).

## 아키텍처 스키마
- getstate() → {places[], selectedPlace, weather{current,hourly[],daily[],air,source,yesterdaySameHourTemp}, fetchedAt, status{error,attemptedAt}}
- refreshweather() → getstate와 동일, 강제 조회.
- searchplaces({query}) → [{label, region, latitude, longitude, timezone}]
- selectplace({label,region,latitude,longitude,timezone}) → getstate
- selectexistingplace({placeId}) → getstate
- reverseplace({latitude,longitude}) → {label, region, timezone}
- togglefavorite({placeId}) / removeplace({placeId}) → getstate
- 저장: places 테이블, settings 키값, snapshots 1행(날씨 JSON+fetchedAt+source).
- 위젯 스냅샷: 캐시 JSON으로 즉시 렌더, 경계 지났으면 조회 후 재렌더.


## 지오코딩 형제 동 알고리즘 (의사코드)
```
normalize(q): 공백 제거
candidates = openMeteoGeocoding(q) + nominatim(q)
if 동 패턴(/(.+?)(\d+)동$/ 또는 /(.+?)동$/):
  base = 동 이름에서 숫자 제거한 부분
  for n in 1..4: candidates += nominatim(f"{base}{n}동 {구/시 힌트}")
채택: label에 동 이름 포함, 좌표가 기준 후보 5km 이내, 중복 label 제거
정렬: 동 이름 정확 일치 > 숫자 동 > 그 외, 같은 등급은 인구/거리순
실패: 후보 0건이면 "검색 결과가 없어요" + 현재 위치 버튼만 표시
```
- 좌표 검증: 후보 좌표가 검색 지역 중심에서 30km 넘게 벗어나면 제외.
- 참고 좌표는 검증용일 뿐 하드코딩해 반환하지 않는다.

## MET 일별 집계 확정
- 대표 코드: 현지 09–18시 슬롯 코드 중 가장 심한 날씨 우선
  (천둥>눈>비>안개>흐림>부분흐림>맑음), 동률이면 최빈값.
- 현재 슬롯: 현재 시각 이하 가장 가까운 timeseries 항목.
  Open-Meteo current.time과 hourly 슬롯이 다르면 current를 현재값으로,
  시간별은 현재 슬롯부터.
- 대기질 결측: 등급 칩 숨김, 상세 미세먼지 칸 비움. 지어내지 않음.
- 시간대: geocoding timezone 필드 우선, 없으면 좌표로 시간대 역산.
  기준 시각은 위치 현지 시간으로 표기.
- 옷차림 바람 보정: 제목과 시간별 모두 적용.

## 토큰 잔여 확정
- 최저 #8FD0FF, 최고 #FF9A7A (앱/위젯 공통 단일값).
- 칩 간격 10px, 헤더 내부 간격 8px, 상세 그리드 셀 패딩 16px 0, 열 간격 24px.
- 솔리드 칩 텍스트: 4단계(#7AC74F) 검정, 5단계(#F2C230) 검정, 6단계 이상 흰색.
- 옷 아이콘 색: 반팔/맨투맨 #FFC531, 니트 #C9A227, 자켓 #5E7488, 코트 #8FA6B8,
  패딩/롱패딩 #A8BCD0, 반바지 #6EC1FF, 긴바지/기모 #FFFFFF, 목도리 #E5484D,
  장갑 #7AC74F, 핫팩 #F08A24, 우산 #3FA9F5, 방한화 #8E6B4F, 선크림 #F2C230.
- 브리핑 기본 템플릿 추가: 부분흐림 "구름 조금 있는 하루예요.",
  비 그침 "비가 그치고 있어요.", 바람 강함 "바람이 강해요. 체감이 더 추워요.",
  습함 "습한 하루예요.", 건조 "건조해요. 물 자주 마시세요."

## 인터랙션 잔여 확정
- 현재 위치 권한 거부: 검색 안내로 폴백, 오류 문구 한 줄, 재요청 버튼 없음.
- 검색 0건: "검색 결과가 없어요". 검색 실패: "검색에 실패했어요. 다시 시도하세요."
- 위치 삭제: 스와이프/길게 눌러 삭제, 확인 다이얼로그 1회. 선택 중 위치는 삭제 불가.
- 최근 최대 5개, 즐겨찾기 최대 10개. 초과 시 오래된 최근부터 제거.
- 스크롤 체이닝: 시간별 내부 스크롤 끝에서도 페이지로 넘어가지 않음(핸들/목록 분리).
- 탭 전환: 애니메이션 없음, 페이지 스크롤 위치는 탭마다 유지.
- 위젯 small 배치: 좌측 정렬, 장소→온도→최저/최고→칩 순. large: medium+브리핑+시간별 4행 좌측 정렬.

## 잔여 확정 (4차)
- 위젯 브레이크포인트: 너비 <220dp small, 220–420dp medium(2×5 기준), 그 이상/높이 3행+ large.
- 긴 위치 이름: 기본 20px에서 최소 13px까지 축소, 그래도 넘치면 두 줄 허용, 말줄임 금지.
- 시트 애니메이션 240ms ease-out, 핸들 드래그 1:1 추적+관성 없음,
  새로고침 실패 시 토스트 없이 오래된 값 표시만.
- 구/시 힌트 획득: 1차 후보의 region에서 구/시 추출, 없으면 검색어 토큰 중 구/시로 끝나는 단어,
  그래도 없으면 힌트 없이 조회 후 30km 규칙으로 거른다. 기준 후보는 1차 결과 첫 항목.
- MET 6시간 구간 min/max: 구간 양끝 instant 온도와 구간 내 극값 추정으로
  min은 양끝 중 낮은 값-1°, max는 높은 값+1° 보정. 대표 코드 동률은 심한 날씨 우선.
- 대기질 슬롯: 현재 시각 이하 가장 가까운 pm 슬롯, 2시간 넘게 오래되면 결측 처리.
- 시간대 역산: tz-lookup(JS), 실패 시 기기 시간대.
- API 원본 픽스처는 fixtures.json의 apiSamples 참조.
- 새로고침 중: 기존 값 유지 + 새로고침 아이콘 회전, 스켈레톤 없음.
  위치 전환 시에도 기존 화면 유지 후 새 값으로 교체.
- 탭 인디케이터: 선택 탭 아이콘+라벨 흰색 볼드, 비선택 흰색 55%, 밑줄 없음.
- 페이드 힌트: 하단 24px, 배경색→투명 그라데이션.
- 폰트 단일 확정: Pretendard CDN 고정.
- MET 어제 비교: 직전 스냅샷의 어제 같은 시간 값을 최대 48시간 이어받기,
  없으면 어제 비교 숨김.
- 지오코딩 검증: Nominatim "이촌동" 조회 시 용산구 이촌1동/이촌2동 후보가
  fixtures.json geocodingValidation에 기록한다.

- 검색/위치 전환 로딩: 입력 옆 스피너, 후보 영역 기존 유지, 전환 중 칩/탭 비활성 아님.
- ΔE 측정: 캡처에서 배경/칩 중심 픽셀 샘플링해 토큰과 비교, 주요 요소 좌표는 이미지 좌표로 ±8px.

- 브리핑 어제 비교: 우선순위 5번으로만 쓰며, 위젯 어제 비교와 같은 문장을 반복하지 않는다.
- 지오코딩 실검증(2026-12-27): Nominatim 이촌동 조회는 법정동 이촌동과 이촌1동(suburb)만 반환, 이촌2동 없음. 형제 동 보완 필수. 상세 fixtures.json geocodingValidation.

- 핸들 끝 거동: 상/하단 끝에서 멈추고 튕김 없음. 검색 중 후보 영역은 기존 목록 유지+스피너.
- 실 API 픽스처: fixtures.json apiSamples.realOpenMeteo20261227 (실조회 응답).

- 픽스처 우선순위: apiSamples.realOpenMeteo20261227(실응답) > fixtureA(합성, 화면 문구 검증용) > apiSamples 축약본(형태 참고용).

## 앱 상태 화면 치수 확정 (간이 렌더 보완)
- 비/나쁨/에러 앱 화면은 온도 탭과 동일 레이아웃(헤더 폰트 20px·높이 32px, 온도 80px, 보조줄 20px,
  브리핑 18px, 칩 44px, 시간별 5행 52px, 구분선, 일별 60px, 상세 2열 그리드, 탭바 56px).
  상태별로 바뀌는 것은 아이콘, 보조줄 문구, 브리핑, 칩 색/문구, 상세 수치뿐이다.
- 위치 시트: 하단 시트 높이 화면 62%, 검색 입력 56px, 행 높이 52px, 섹션 제목 14px.
- 미설정: 중앙 정렬, 아이콘 72px, 제목 28px, 버튼 56px 높이 반경 28px.
- 아이콘 인상: 둥근 모서리, 2px 외곽선, 단색 채움+한 단계 진한 음영선. icons/ SVG가 정답.

- 옷 아이콘 매핑: 얇은 셔츠=outfit-shirt, 가디건=outfit-cardigan, 긴팔=outfit-longsleeve, 얇은 바지=outfit-thinpants. 전종 2px 외곽선+linejoin round.

- 신규 옷 색 등재: 셔츠 #FFFFFF, 가디건 #C9A227(니트와 색 같고 앞트임 흰선으로 구분), 긴팔 #7AC74F, 얇은 바지 #DCEEFF.

- 새로고침 경계: 정시+10분 경계를 지난 뒤 첫 열람/렌더에서만 재조회, 그 전 캐시. 오래된 값 판정도 같은 경계.
- 폰트 로딩: Pretendard CDN https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css 를 링크해 폴백 폭 차이를 제거한다. 오프라인 폴백은 허용 오차 내로 간주.
