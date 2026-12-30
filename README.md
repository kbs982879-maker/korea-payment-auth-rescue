# Korea Payment & Auth Rescue — 프로토타입 README

방한 외국인이 결제·교통·본인인증(SMS)에서 막혔을 때, **3번 탭해서 10초 안에 원인 → 3단계 해결 → 점원 제시용 큰 한글 카드**를 보여 주는 단일 HTML 도구입니다.
외부 라이브러리·이미지·AI 생성 0회. 인터넷이 끊겨(비행기 모드) 있어도 파일 하나만 열면 동작합니다.

- 파일: `downloads/korea-payment-auth-rescue/index.html` (약 70KB, HTML + CSS + Vanilla JS 한 파일)
- 미리보기 캡처: `downloads/korea-payment-auth-rescue/preview/01~12-*.png` (390×844 모바일 라이트/다크, 320px, 1200px 데스크톱)
- 기준 시점: **Last checked: Dec 2026**

---

## 1. 화면 구성

| 탭 | 내용 |
|---|---|
| **🩺 Diagnose** | Step 1 상황 5종(배달·교통/택시·편의점/오프라인 카드·예매/온라인 결제·SMS/본인인증) → Step 2 SIM 유형 3종(데이터 전용 eSIM / 한국 010 / 로밍 SMS) + 결제 수단 4종(해외 Visa·Mastercard / Apple Pay / T-money·WOWPASS·Namane / 현금) → Step 3 즉시 진단(결과는 선택할 때마다 실시간 갱신) |
| **🆘 Quick Cards** | 진단 없이 검색·카테고리 필터로 스태프 제시 카드 13종을 바로 열람 |

### 진단 결과 카드 (Step 3)
1. **Why it failed** — 가장 흔한 원인 1~2줄 (2026년 12월 확인 사실 기준, 과장 없음)
2. **Do this right now** — 우선순위 체크박스 액션 플랜 3~5단계 (체크 상태는 조합별 유지)
3. **If stuck → switch to** — 대체 결제·우회 앱
4. **Show staff card** — 자동 매칭된 카드가 최상단(큰 한글 + 로마자 발음 + 작은 영문), 같은 상황의 다른 카드 버튼도 함께 표시
5. **문맥형 추천 박스** — K-Wave Guide 실제 심층 글 링크(2개) + 비어 있는 제휴 슬롯(`data-affiliate-slot="…"`) + **Preview / Coming soon** 상태의 Offline Rescue Pack($4.99–$7, 결제 미연결)
6. 하단 고정 문구: `Last checked: Dec 2026 · Policies change often — always verify in the app before paying.`

### 스태프 제시 카드 (전체화면 모달)
- 카드 13종. 버튼 하나로 전체화면(100dvh)으로 뜨고, 큰 한글(`clamp(29px, 8.4vw, 44px)`) → 로마자 → 영문 순. **📋 Copy Korean text** 버튼은 한글+로마자+영문을 클립보드에 복사(토스트 표시, `execCommand` 폴백 포함).
- `Esc`·Close·Done으로 닫힘, 열 때 Close 버튼으로 포커스 이동, 닫을 때 원래 버튼으로 포커스 복귀.
- 카드 목록: 지하철 1회용권 · T-money 현금 충전 · WOWPASS 충전 · WOWPASS 환불 · 해외카드 거절 · 키오스크→카운터 · 택시 결제 · 여권으로 010 번호 등록 · 데이터 전용 eSIM 교체 · 관광객 본인확인 · KTX 표 · 배달 문 앞 · "잠시만요(번역기)".

### 그 밖의 동작
- **테마**: 시스템 다크/라이트 자동(`prefers-color-scheme`) + 우상단 🌙/☀️ 토글(`localStorage` `kpar-theme`에 저장). 다크변수는 `:root[data-theme="dark"]`와 미디어쿼리에 동일하게 중복 정의.
- **접근성**: 탭 `role=tab`/`aria-selected`, 칩 `aria-pressed`, 결과 `aria-live="polite"`, 모달 `role=dialog aria-modal`, 키보드 ←/→ 탭 이동, `prefers-reduced-motion`에서 애니메이션 제거.
- **상태 초기화**: 결과 상단 "Start over".
- 데이터 저장·분석·외부 요청 없음(폰트·스크립트·이미지 모두 인라인).

---

## 2. 파일 구조 (수정 위치)

`index.html` 안은 모두 한 파일이지만 수정 지점은 주석 `1.`~`14.`로 구분해 두었습니다.

| 주석 섹션 | 내용 | 주로 고칠 때 |
|---|---|---|
| `1. LINKS` | K-Wave Guide 실제 글 URL 7개(홈·eSIM 41호·교통카드 36호·지하철 44호·KTX 11호·편의점 5호·공항 38호) | 새 심층 글이 나오면 URL 추가 |
| `2. OPTIONS` | `SITUATIONS`(5) · `SIMS`(3) · `PAYS`(4) | 선택지 문구·아이콘 변경 |
| `3. STAFF CARDS` | `CARDS` 13종 — `ko`(큰 한글) / `rom`(로마자) / `en` / `note` / `sit`(상황 태그) / `kw`(검색 키워드) | 카드 추가·문구 수정 |
| `3-b. QUICK_FILTERS` | Quick Cards 카테고리 칩 | 필터 추가 |
| `4. REC` | 상황별 추천 박스(`esim` / `transit` / `store` / `tickets`) — 제목·설명·글 링크·`slot` 키·`slotText` | 문구·슬롯 변경 |
| `5. DIAGNOSIS ENGINE` | `diagFood` · `diagTransit` · `diagStore` · `diagTickets` · `diagSms` → `{title, why[], steps[], switches[], cardId, altCards[], rec}` | 정책이 바뀌면 해당 함수의 문장만 수정 |
| `6. STATE & HELPERS` | `state`, `qstate`, `SCROLL_B` | — |
| `7~10` | 옵션 렌더 · 결과 렌더 · Quick Cards 렌더 · 모달 | UI 마크업 |
| `11. THEME TOGGLE` / `12. TABS` / `13. EVENT WIRING` / `14. INIT` | 토글·탭·이벤트 위임·초기화 | — |
| CSS | `<style>` 상단. 색은 `:root` 변수(라이트) + 다크 2곳 | 색·간격 |

### 자주 하는 수정 3가지
1. **카드 문구 바꾸기** — `CARDS`에서 해당 `id`의 `ko`/`rom`/`en`만 고치면 진단 매칭(`cardId`), Quick Cards 검색, 모달, 복사가 모두 자동 반영됩니다.
2. **진단 문장 바꾸기** — 예: 배민 정책이 바뀌면 `diagFood()`의 `why.push(...)`와 `steps[1]` 문장만 수정. 새 분기는 `if (sim === 'data')` 처럼 기존 패턴을 따르면 됩니다.
3. **카드 추가** — `CARDS`에 객체 하나 추가(고유 `id`, `sit` 배열, `kw` 키워드 포함) → 필요하면 해당 `diag*()`의 `cardId`/`altCards`에 id를 넣습니다.

---

## 3. 수익화·확장 슬롯 (가짜 제휴 코드 없음)

### 제휴 슬롯 — 지금은 비어 있음
진단 결과의 추천 박스 안에 **점선 박스**로 표시되는 `div[data-affiliate-slot]`가 교체 지점입니다. 프로토타입에는 링크·코드가 전혀 없고, HTML 주석(`AFFILIATE SLOT (empty in prototype)`)과 화면 라벨로 위치만 보여 줍니다.

| 슬롯 키 | 노출 상황 | 예정 파트너(제안 단계) |
|---|---|---|
| `airalo-esim` | `food` · `sms` (데이터 전용 eSIM·SMS 문제) | Airalo eSIM (Travelpayouts 경유 12%, 쿠키 30일, 최소 정산 $15) |
| `trip-com-transit` | `transit` | Trip.com 공항 픽업·교통 패스 (5%) |
| `trip-com-tickets` | `tickets` | Trip.com KTX·투어·티켓 (2~4%) |
| (없음) | `store` | 제휴 슬롯 없이 K-Wave Guide 심층 글 2개만 노출 |

**연결 방법**: `index.html`에서 `data-affiliate-slot`을 만드는 `renderResult()`의 `slotHtml` 부분(주석 `AFFILIATE SLOT`)을
```html
<a class="deep" href="실제_트래블페이아웃츠_링크" target="_blank" rel="sponsored noopener">Airalo eSIM 요금 보기 →</a>
```
처럼 실제 링크로 바꾸고, 제휴 고지 문구(Disclosure)를 같은 박스 또는 푸터에 추가합니다. `rec.slot` 값과 `REC.*.slotText`도 함께 정리하면 됩니다.

> 주의: `food`/`sms`의 `airalo-esim`은 데이터 eSIM(전화번호 없음) 상품입니다. "한국 010 번호가 필요하다"는 사용자에게는 Airalo가 아니라 음성/SMS 가능 상품(Trip.com·Klook의 유심, 공항 카운터)으로 연결하는 것이 맞습니다. 슬롯 연결 시 상황별로 상품을 나누거나 문구를 조정하세요.

### Offline Rescue Pack (Preview / Coming soon)
- 진단 결과 하단에 `Preview · Coming soon` 배지, `$4.99–$7`, 버튼 `🔒 Coming soon — no payment connected`(비활성). 결제 연동 전입니다.
- 정식 판매 시: Gumroad 상품 링크로 버튼을 교체(또는 `data-pack-slot="offline-rescue-pack"` 래퍼를 두고 링크 삽입), 가격·포함 내용(30장 카드 + 2026–2027 앱별 해외카드 체크표)을 실제 상품과 일치시킵니다.

### K-Wave Guide 연결
- 모든 심층 링크는 **실제 발행 글**입니다: 41호(eSIM·010) · 36호(교통카드) · 44호(지하철·막차) · 11호(KTX) · 5호(편의점) · 38호(공항).
- 이 도구를 K-Wave Guide 각 글 본문에 "Stuck? Use the free 10-second rescue tool" 링크로 넣거나, GitHub Pages 등 정적 호스팅에 `index.html`을 올려 URL 하나로 배포하면 유입→진단→제휴/팩 전환 흐름이 됩니다.
- 푸터에 "by K-Wave Guide" 및 비제휴 고지("Not affiliated with Baemin, Coupang, Korail, T-money, WOWPASS or any card issuer")가 들어 있습니다.

---

## 4. 월 1회 정책 확인 체크리스트 (Last checked 갱신용)

아래 항목을 매달 확인하고, 바뀐 것만 `DIAGNOSIS ENGINE` / `CARDS` / `REC` 문장과 푸터 `Last checked`를 고칩니다.

**교통 (36호·44호 기준)**
- [ ] 서울 지하철 카드 요금 ₩1,550(10km) / 1회권 ₩1,650 + 보증금 ₩500 / 버스 ₩1,500
- [ ] 기후동행카드 단기권(1·2·3·5·7일: ₩5,000·₩8,000·₩10,000·₩15,000·₩20,000 + 카드 ₩3,000), 서울 전용·인천공항 T1/T2 하차 가능 여부
- [ ] 30일 기후동행카드 종료(2026-10-01) 상태 유지 여부
- [ ] 환승 30분(21:00~07:00은 60분), 하차 미태그 시 다음 승차 +₩1,550(2026-03-07 시행)
- [ ] 막차 시간(평일 00:40~00:58, 토·일·공휴일 23:45~00:05), 심야 N버스 ₩2,500
- [ ] 택시 야간 할증(23:00~02:00 +40%, 기본 ₩6,700), 카카오 T 부스터
- [ ] AREX 막차(23:38 T1 / 23:32 T2, 직통 22:48)

**결제 카드 (36호 기준)**
- [ ] WOWPASS 첫 등록비 ₩6,000(환불 불가), T-money 칩과 ₩ 지갑 분리 여부
- [ ] T-money 환불 수수료 ₩500, 기후동행카드 환불 규정
- [ ] iPhone MobileTmoney "Foreigner" 모드: Apple Pay 충전 가능 카드(Mastercard·Amex·JCB·UnionPay, Visa 미지원)
- [ ] 해외 Visa/Mastercard 컨택리스가 지하철 개찰구에서 계속 불가인지

**통신·본인인증 (41호 기준)**
- [ ] 데이터 eSIM 요금(3일 ₩18,000·5일 ₩27,500·7일 ₩35,000·10일 ₩38,500·15일 ₩55,000·30일 ₩71,500)
- [ ] 공항 전용 Data + Voice 010 요금(KT 3일 ₩23,500·5일 ₩33,000·7일 ₩40,500), SKT 온라인 여권 인증 시간(08:00~22:00)
- [ ] 관광객 010로 PASS/은행/정부 본인인증 불가(한국 ID 미연결) 여부
- [ ] Naver Map 여권 인증(2026-06-04~), k.ride·CatchTable Global 가입 방법
- [ ] 포켓 WiFi 요금(카운터 ₩4,400/일, SKT 온라인 ₩3,300/일)

**앱·예매**
- [ ] 배민: 해외카드 Apple Pay(2026-06-02~), 해외번호 SMS 게스트 주문(2026-08-05~)
- [ ] 쿠팡이츠: 해외카드 허용 범위와 계정 본인인증 요구
- [ ] KTX: 서울~부산 보통 ₩54,400, 코레일 영문 사이트 예매 2개월 전 07:00 오픈
- [ ] 편의점 키오스크·온라인 예매의 해외카드 수용 여부(현장 확인)

확인 후 `index.html` 푸터와 헤더의 `Last checked: Dec 2026`을 새 달로 바꿉니다.

---

## 5. 검증 결과 (2026-12-30, headless Chromium 161 / Playwright)

- **JS 문법**: Python `esprima.parseScript` 통과(오류 0). 런타임 콘솔·페이지 오류 0.
- **진단 조합 전수**: 상황 5 × SIM(없음 포함 4) × 결제(없음 포함 5) = **100개 조합 모두** 결과 카드(제목·원인 1~2줄·액션 3개 이상·전환 3개 이상·매칭 스태프 카드·가로 오버플로 0) 정상 렌더.
- **모바일 390×844**: 라이트·다크 모두 `scrollWidth == clientWidth` (가로 넘침 없음), 모달 390×844 전체화면, ESC 닫힘, 복사 토스트 확인.
- **다크 자동**: `prefers-color-scheme: dark` 컨텍스트에서 배경 `rgb(10,17,32)` 자동 적용, 토글 시 `data-theme="dark"` 전환 확인.
- **320×640** 및 **1200×860**: 가로 넘침 없음, 560px 중앙 정렬 확인.
- **Quick Cards**: 카드 13종 표시, 검색("taxi" → 1건, 없는 단어 → 빈 상태), 카테고리 필터(Phone/SMS 4건), 카드 탭 → 모달 열림.
- **외부 요청**: 없음(인라인 CSS/JS/SVG 이모지만). 유일한 외부 링크는 K-Wave Guide 글(페이지 로드 시 요청하지 않는 `<a href>`).
- 참고: 검증 환경은 한국어 웹폰트가 없어 Noto Sans CJK KR로 표시됐습니다. 실제 iPhone/Android는 시스템 한글 폰트로 표시됩니다.

### 미리보기 캡처 목록 (`preview/`)
1. `01-mobile-light-top.png` — 모바일 첫 화면
2. `02-mobile-food-data-result.png` — 진단 결과(배달 + 데이터 eSIM + 해외카드)
3. `03-mobile-food-data-steps.png` — 액션 체크리스트
4. `04-mobile-food-data-staff-card.png` — 매칭 스태프 카드 + 대체 카드
5. `05-mobile-food-data-monetize.png` — 추천 박스·슬롯·Offline Pack
6. `06-mobile-modal-staff-card.png` — 전체화면 한글 카드
7. `07-mobile-quick-cards.png` — Quick Cards 탭
8. `08-mobile-modal-quick-card.png` — Quick Cards에서 연 카드
9. `09-mobile-dark-top.png` / `10-mobile-dark-result.png` — 다크 모드
10. `11-mobile-320-transit.png` — 320px 좁은 화면
11. `12-desktop-transit-result.png` — 1200px 데스크톱
