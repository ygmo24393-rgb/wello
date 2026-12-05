# Wello — Solar-Optimized Appliance Scheduling

태양광 주택의 발전 상황에 맞춰 가전 사용 일정을 조율하는 홈 에너지 서비스 **Wello**의 인터랙션 디자인 케이스 스터디 사이트입니다.

- 사이트: https://ygmo24393-rgb.github.io/wello/
- 배포: `main` 브랜치에 push하면 GitHub Pages가 1~2분 안에 자동 배포합니다.
- 빌드 도구 없음. 정적 HTML/CSS/JS 그대로입니다.

> **AI·작업자에게:** 이 페이지는 위치가 정밀하게 맞물려 있습니다. 아래 "수정 시 주의"를 먼저 읽어 주세요. 문제가 생기면 `git revert`로 되돌리면 됩니다.

---

## 폴더 구조

| 경로 | 내용 |
|---|---|
| `index.html` | 메인 케이스 스터디 한 페이지 (약 2.6MB, 대부분 인라인 SVG) |
| `assets/` | 사진·영상·심볼 이미지 (webp/mp4) |
| `fonts/` | Creato Display (400 / 500–600 / 700) |
| `wallpad/` | 월패드 UI. `?static`, `?navonly`, `?expanded` 파라미터로 상태 고정 |
| `schedule/` | 일정·예약 화면 (`?nosheet`, `#new-booking`) |
| `report/` | 에너지 리포트 화면 |
| `adjust/` | 모바일 가전 일정 조정 화면 (`?bare`, `?auto`) |
| `alerts/` | 알림 카드 (`?h=&y=&r=`) |
| `island/` | 다이내믹 아일랜드 |
| `mock/` | 폰 목업 래퍼 (`?src=` 로 다른 화면을 감쌈) |
| 그 외 (`bento`, `done`, `live`, `rain`, `result`, `setup`, `ui`) | 이전 작업물·프로토타입. 메인 페이지에서 쓰지 않음 |

하위 화면들은 `index.html` 안에 `<iframe>`으로 들어갑니다. 링크의 `?v=숫자`는 캐시를 무효화하는 버전 값이며, 화면을 고치면 함께 올려 주세요.

---

## index.html 구성

`<div class="wrap">` 안에 섹션별 `<svg>`가 위에서 아래로 쌓여 있습니다. 모두 가로 1920 단위 기준이며 화면 너비에 맞춰 비율대로 늘어납니다.

| 순서 | id | 내용 |
|---|---|---|
| 1 | `#hero` (`.heroov`) | 메인 첫 화면. 선 그림 배경 + 가운데 줄 타이포 인터랙션 |
| 2 | `#page` | 비어 있는 자리 표시용 레이어 (높이만 차지). 삭제 금지 |
| 3 | `#secov` | OVERVIEW |
| 4 | `#secbg` | BACKGROUND · PROBLEM · INSIGHT(영상) |
| 5 | `#seccore` | CORE VALUE (그라데이션 + 카드 3장) |
| 6 | `#secdev` | DEVICE (sticky) |
| 7 | `#seclogo` | BRAND NAME 모션 · SYMBOL |
| 8 | `#secstm` | 슬로건 |
| 9 | `#secrdy` | OUR SERVICE 벤토 |
| 10 | `#sechome` | 01 HOME |
| 11 | `#secsch` | 02 SCHEDULE · 03 RESERVATION · 04 ENERGY REPORT |
| 12 | `#sec04` | 05 ALERT · ADJUST · DYNAMIC ISLAND |
| 13 | `#splw` | 스플래시 폰 목업 (HTML + 원근 변환) |
| 14 | `#secfoot` | 맨 아래 정보 |

각 섹션의 모션 스크립트는 파일 뒤쪽 `<script>` 블록에 `/* 섹션 이름: 설명 */` 주석과 함께 들어 있습니다.

---

## 수정 시 주의 (중요)

### 1. 오버레이 위치는 "전체 페이지 높이" 기준 퍼센트

라이브 화면(iframe), 영상, 그라데이션 박스 같은 요소는 `.wrap` 위에 `position:absolute`로 얹혀 있습니다.

- `top: X%`는 **페이지 전체 높이 W(현재 34704.4538 단위)** 에 대한 퍼센트입니다.
- `left`는 `x / 19.2 %` 입니다.

그래서 **어떤 섹션의 높이를 바꾸면(여백 추가, 섹션 삽입 등) 그 아래 오버레이가 전부 어긋납니다.** 높이를 D만큼 바꿨다면 다음을 모두 함께 고쳐야 합니다.

1. 바뀐 위치 Y0 아래에 있는 모든 `top:NN.NNNN%` 값을 `(old% × W + D) / (W + D) × 100`으로 다시 계산합니다. Y0 위쪽 값은 `old% × W / (W + D) × 100`입니다.
2. 스크립트 안의 W 상수(`1620/34704.4538`, `/ 100 * 34704.4538`)를 새 W로 바꿉니다.
3. 스크롤 등장 스크립트의 좌표 변환 체인(`((vX)=>vX >= 1220 ? vX + 120 : vX)(…)` 형태)에 새 단계를 하나 더 감쌉니다.
4. `dataset.q='[[x,y],…]'` 좌표의 y에 D를 더합니다.

수정한 뒤에는 반드시 전체 페이지를 스크린샷으로 확인하세요.

### 2. Safari 호환

- 컨테이너 단위(`cqw`)를 쓰지 마세요. Safari에서 글자가 작게 나옵니다. 대신 JS가 각 컨테이너에 넣어 주는 `var(--cw)`(px)를 사용합니다. 예: `calc(var(--cw)*25/602)`
- SVG 요소에 `transform-box:fill-box`와 `%` 이동을 같이 쓰면 Safari에서 위치가 틀어집니다. px 값으로 이동시키세요.
- 기울어진(3D 변환) 요소 안에서는 `filter:blur()` 애니메이션을 피하세요. 잔상이 남습니다.
- SVG 선에 `pathLength`와 `vector-effect:non-scaling-stroke`를 같이 쓰지 마세요. 선 그리기가 끊깁니다.

### 3. 디자인 규칙

- 브랜드 블루: `#2B9CFF`
- 폰트: Creato Display (영문), Asta Sans (국문)
- Wello 워드마크는 제공된 SVG 패스를 그대로 사용합니다. 폰트로 다시 쓰지 마세요.
- 사진 톤 보정 시 앱 아이콘은 제외합니다.

### 4. 이미지·영상

- 새 이미지는 webp로 넣고, 바꾼 뒤에는 참조 링크의 `?v=` 숫자를 올려 캐시를 무효화합니다.
- 인사이트 영상(`assets/insight-vid.mp4`)은 월패드 화면이 프레임마다 합성된 결과물입니다. 원본 영상을 바꾸면 화면 합성도 다시 해야 합니다.

---

## 로컬에서 보기

```bash
python3 -m http.server 8000
# http://localhost:8000 접속
```

iframe 화면들이 상대 경로로 로드되므로 `file://`로 열지 말고 로컬 서버로 여세요.
