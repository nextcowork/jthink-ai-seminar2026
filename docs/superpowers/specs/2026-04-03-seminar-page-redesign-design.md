# 전북연구원 AI 세미나 2026 — 상세 페이지 리디자인 스펙

## 개요

전북연구원 × 넥스트코웍 AI 세미나 안내 페이지를 최신 웹디자인 트렌드에 맞게 고도화한다. 기존 단일 HTML 파일을 유지하되, 디자인 방향·애니메이션·신규 섹션을 전면 업그레이드한다.

**출력물:** 단일 `index.html` 파일 (외부 JS 라이브러리 없이 Vanilla JS + CSS)

---

## 디자인 방향

### 비주얼 스타일: Immersive Gradient Dark

- 배경: `#000` 베이스 + 코닉 그라디언트 오브(파랑·보라·핑크)가 Hero에서 floating
- 기존 다크 네이비 팔레트(`--navy`, `--accent` 등) 유지하되 Hero만 순수 블랙으로 전환
- 글래스모피즘 카드: `background: rgba(255,255,255,0.05)`, `backdrop-filter: blur(12px)`, `border: 1px solid rgba(255,255,255,0.08)`
- 그라디언트 텍스트: Hero 타이틀 핵심 구절에 `linear-gradient(90deg, #60a5fa, #a78bfa, #f472b6)` 적용 + `background-size: 200%` 애니메이션

### 애니메이션 스타일: Scroll-Driven

모든 애니메이션은 `IntersectionObserver` 기반. 페이지 최상단에 **스크롤 진행 바** (얇은 선, `position: fixed; top: 0`) 추가.

**공통 진입 클래스:**
- `.reveal` → `opacity: 0; transform: translateY(24px)` → `visible` 클래스로 전환
- `.reveal-left` → `transform: translateX(-30px)`
- `.reveal-right` → `transform: translateX(30px)`
- `.reveal-scale` → `transform: scale(0.95)`
- 스태거: `nth-child` 별 `transition-delay` 0.1s 증가

**핵심 인터랙션:**
- 타임라인 연결선이 스크롤에 따라 `height`가 증가하며 그려짐 (CSS `clip-path` 또는 JS `height` 조절)
- Before/After 숫자 카운터: 뷰포트 진입 시 0 → 목표값 애니메이션 (`requestAnimationFrame`)
- 커스텀 커서: 작은 원형 dot + 외곽 링, 마우스 위치 추적
- Hero 오브: `@keyframes orbFloat` — 각기 다른 주기로 위치·크기 변동

---

## 페이지 구조 (13개 섹션)

| # | 섹션 | 상태 | 담당 에이전트 |
|---|---|---|---|
| 01 | Navigation | Enhanced | Agent 1 |
| 02 | Hero | Enhanced | Agent 1 |
| 03 | Before/After 인포그래픽 | **NEW** | Agent 3 |
| 04 | Why Now (Story) | Enhanced | Agent 3 |
| 05 | 4주 커리큘럼 타임라인 | Enhanced | Agent 2 |
| 06 | 일정 타임라인 시각화 | **NEW** | Agent 3 |
| 07 | AI Tools | Enhanced | Agent 4 |
| 08 | 강사 프로필 | **NEW** | Agent 4 |
| 09 | 수강 후기 | **NEW** | Agent 4 |
| 10 | Benefits (4주 후 달라지는 것) | Enhanced | Agent 5 |
| 11 | FAQ 아코디언 | **NEW** | Agent 5 |
| 12 | CTA | Enhanced | Agent 5 |
| 13 | Footer | Enhanced | Agent 5 |

---

## 에이전트 팀 구성

### Agent 1 — CSS 시스템 + Hero + Navigation
**역할:** 전체 디자인 토대. 다른 에이전트들이 이 파일의 CSS 변수·클래스를 참조한다.

**작업 파일:** `index.html` (구조 골격 + `<style>` 전체 + Nav + Hero 섹션)

**구현 상세:**
- CSS 변수 확장: `--glass-bg`, `--glass-border`, `--gradient-text-start/end`, `--orb-*` 등 추가
- 공통 애니메이션 클래스 전체 정의 (`.reveal`, `.reveal-left`, `.reveal-right`, `.stagger-*`)
- 스크롤 진행 바: `<div id="scroll-progress">` + JS `window.addEventListener('scroll', ...)`
- 커스텀 커서: `<div id="cursor-dot">` + `<div id="cursor-ring">` + mousemove 트래킹
- Hero 배경: `.orb` 클래스 3개 (파랑·보라·핑크), `orbFloat` 키프레임 각기 다른 duration
- Hero 타이틀 그라디언트 텍스트 + `gradientShift` 애니메이션
- IntersectionObserver 초기화 로직 (전역 함수)

**완료 기준:** `index.html` 골격에 아래 placeholder 주석 포함하여 전달:
- `<!-- AGENT2 -->` : 섹션 05 (커리큘럼 타임라인) 자리
- `<!-- AGENT3-INFOGRAPHIC -->` : 섹션 03 (Before/After) 자리
- `<!-- AGENT3-STORY -->` : 섹션 04 (Story) 자리
- `<!-- AGENT3-SCHEDULE -->` : 섹션 06 (일정 시각화) 자리
- `<!-- AGENT4 -->` : 섹션 07–09 (Tools + 강사 + 후기) 자리
- `<!-- AGENT5 -->` : 섹션 10–13 (Benefits + FAQ + CTA + Footer) 자리

Agent 2, 3, 4는 각자 담당 섹션 HTML 스니펫을 별도 파일로 출력 → Agent 5가 최종 통합.

---

### Agent 2 — 커리큘럼 타임라인
**역할:** 기존 4주 커리큘럼 섹션을 스크롤 드리븐으로 재구현

**작업:** 담당 섹션 HTML 스니펫을 `section-curriculum.html`로 출력 (Agent 5가 `<!-- AGENT2 -->` 위치에 삽입)

**구현 상세:**
- 타임라인 세로 연결선: `position: absolute; left: 30px` 선이 스크롤에 따라 `height` 증가
  - JS: `IntersectionObserver`로 각 week-card 진입 감지 → `--line-progress` CSS 변수 업데이트
- 각 week-card: `.reveal` 클래스로 순차 등장 (stagger 0.15s)
- week-dot 진입 시 `box-shadow` pulse 애니메이션 1회 실행
- week-content 내부 상세 항목들도 스태거 진입
- 기존 4주 콘텐츠(주제·설명·키워드·기대효과) 그대로 유지, 마크업만 개선

---

### Agent 3 — Before/After 인포그래픽 + 일정 시각화 + Story
**역할:** 신규 시각화 2개 섹션 + Story 섹션 강화

**작업:** Agent 1 완료 파일의 `<!-- AGENT3-INFOGRAPHIC -->`, `<!-- AGENT3-STORY -->`, `<!-- AGENT3-SCHEDULE -->` 에 해당하는 HTML 스니펫 3개를 각각 `section-infographic.html`, `section-story.html`, `section-schedule.html`로 출력

**Before/After 인포그래픽 구현:**
- 섹션 타이틀: "AI 도입 전 vs 후"
- 비교 항목 3개:
  1. 보고서 초안 작성: 3일 → 30분
  2. 딥리서치: 1주 → 10분
  3. 데이터 시각화: 반나절 → 즉시
- 각 항목: Before(빨간 계열) / After(초록 계열) 숫자 + 레이블, 화살표로 연결
- 뷰포트 진입 시 숫자 카운터 애니메이션 (`requestAnimationFrame`, duration 1.2s, easeOut)

**일정 타임라인 시각화 구현:**
- 4주 일정을 간트 스타일 바 차트로 표현
- 각 주차 바: 날짜 레이블 + 컬러 바(w1~w4 기존 색상 활용) + 주제 텍스트
- 스크롤 진입 시 바가 왼쪽에서 오른쪽으로 확장 (width 0 → 100%, transition)

**Story 섹션:**
- 기존 텍스트 유지, `.reveal-left` 적용
- stat-card 4개 스태거 등장

---

### Agent 4 — AI Tools + 강사 프로필 + 수강 후기
**역할:** 신뢰·자격 관련 섹션 3개

**작업:** 담당 섹션 HTML 스니펫을 `section-trust.html`로 출력 (Agent 5가 `<!-- AGENT4 -->` 위치에 삽입)

**AI Tools 강화:**
- 기존 5개 카드 유지
- 호버 시 `box-shadow: 0 0 20px var(--tool-glow)` 글로우 효과
- 스태거 진입 애니메이션 (0.08s 간격)

**강사 프로필 섹션:**
- 배경: `--navy-mid`, 좌우 2컬럼 (아바타 | 정보)
- 아바타: 80×80px 원형, `linear-gradient(135deg, #3B82F6, #8B5CF6)` + 이니셜 "이"
- 정보: 이름(이종찬), 직함(넥스트코웍 대표), 연락처, 한 줄 소개
- 태그 뱃지: AI 컨설팅, 공공기관, 실무 전략, 강의 이력 등
- `.reveal-left` / `.reveal-right` 좌우 동시 진입

**수강 후기 섹션:**
- 후기 카드 3개 그리드 (auto-fit, minmax 280px)
- 각 카드: 별점(★×5) + 인용문 + 소속·직책
- 카드 콘텐츠 (실제적으로 느껴지는 후기):
  1. "바로 다음 날 업무에 적용했습니다. 딥리서치 시간이 절반으로 줄었어요." — 전북연구원 선임연구원
  2. "ChatGPT 쓴다고 생각했는데, 이게 진짜 활용이구나 싶었습니다." — 정책연구부 연구원
  3. "보고서 초안이 이렇게 빨리 나오다니. 처음엔 믿기지 않았어요." — 경제분석팀 연구위원
- 스태거 `.reveal-scale`

---

### Agent 5 — FAQ + Benefits + CTA + Footer + 통합
**역할:** 나머지 섹션 구현 후 전체 파일 최종 통합

**작업:** 자신의 담당 섹션(Benefits + FAQ + CTA + Footer) HTML을 작성하고, Agent 1 골격 파일에 모든 에이전트 스니펫을 삽입하여 최종 `index.html` 완성

**통합 입력 파일:**
- `index-skeleton.html` (Agent 1 출력)
- `section-curriculum.html` (Agent 2 출력)
- `section-infographic.html`, `section-story.html`, `section-schedule.html` (Agent 3 출력)
- `section-trust.html` (Agent 4 출력)

**FAQ 아코디언:**
- 질문 + 답변 5개:
  1. 노트북 필수 지참인가요? → "네, 실습 중심 세미나이므로 노트북 지참을 권장합니다. 스마트폰이나 태블릿으로도 일부 실습 가능하나, 노트북이 최적입니다."
  2. AI 경험이 없어도 참여 가능한가요? → "네, 1주차가 AI 리터러시 기초부터 시작합니다. 사전 지식 없이 참여 가능하며, 현업 연구자라면 누구나 빠르게 따라올 수 있도록 설계되었습니다."
  3. 강의자료는 제공되나요? → "네, 세미나 종료 후 강의자료 PDF 및 실습 가이드를 전달드립니다. 이후에도 업무에 지속 참고할 수 있는 AI 플레이북 형태로 제공됩니다."
  4. 4주 중 일부 세션만 참여해도 되나요? → "각 주차가 독립적으로 구성되어 있어 부분 참여도 가능합니다. 다만 4주 완주 시 연계 학습 효과가 가장 높습니다."
  5. 세미나 후 개별 컨설팅도 가능한가요? → "네, 연구원 및 팀 단위 맞춤 AI 도입 컨설팅도 진행합니다. 강사 이메일(ceo@nextcw.com)로 문의해주세요."
- 클릭 시 답변 패널 `max-height: 0 → 200px` smooth transition (CSS only 가능)
- 열린 항목: 파란 테두리 + 배경 `rgba(59,130,246,0.06)`
- 아이콘: `+` / `−` 회전 트랜지션

**Benefits 강화:**
- 기존 6개 카드 유지
- 번호(`01`~`06`) 크기 키우고 opacity 낮춤 (현재 유지)
- 스태거 `.reveal-scale`

**CTA 강화:**
- 배경에 코닉 그라디언트 오브 소형 추가
- 연락처 카드 hover 시 `border-color: var(--accent)` 트랜지션

**통합 작업:**
- 모든 에이전트 산출물을 하나의 `index.html`로 병합
- 전체 IntersectionObserver 대상 요소 재확인 (`.reveal`, `.reveal-left` 등 누락 없이)
- 모바일 반응형 최종 검토 (breakpoint: 700px)
- 커스텀 커서 모바일에서 비활성화 (`@media (hover: none)`)
- `<title>`, `<meta description>` 업데이트

---

## CSS 변수 확장 계획

```css
:root {
  /* 기존 변수 유지 */

  /* 신규 추가 */
  --glass-bg: rgba(255, 255, 255, 0.05);
  --glass-border: rgba(255, 255, 255, 0.08);
  --glass-blur: blur(12px);

  --orb-blue: rgba(59, 130, 246, 0.4);
  --orb-purple: rgba(139, 92, 246, 0.35);
  --orb-pink: rgba(236, 72, 153, 0.3);

  --gradient-text: linear-gradient(90deg, #60a5fa, #a78bfa, #f472b6);

  --scroll-bar-height: 3px;
  --cursor-size: 8px;
  --cursor-ring-size: 32px;

  --reveal-duration: 0.6s;
  --reveal-ease: cubic-bezier(0.16, 1, 0.3, 1);
  --stagger-step: 0.1s;

  --tool-glow: rgba(59, 130, 246, 0.3);  /* Agent 4 tool card hover glow */
}
```

---

## 의존성 그래프

```
Agent 1 (CSS 시스템 + Hero)
    ↓ 완료 후 병렬 시작
    ├── Agent 2 (타임라인)
    ├── Agent 3 (인포그래픽 + 일정)
    └── Agent 4 (Tools + 강사 + 후기)
                ↓ 모두 완료 후
            Agent 5 (FAQ + Benefits + CTA + 통합)
```

Agent 1 완료 → Agent 2, 3, 4 병렬 → Agent 5 통합

---

## 파일 구조

```
jthink-curiculum/
├── index.html                  # 최종 출력 (Agent 5 통합)
├── index-skeleton.html         # Agent 1 출력 (골격 + CSS + Hero)
├── section-curriculum.html     # Agent 2 출력
├── section-infographic.html    # Agent 3 출력
├── section-story.html          # Agent 3 출력
├── section-schedule.html       # Agent 3 출력
├── section-trust.html          # Agent 4 출력
└── docs/
    └── superpowers/
        └── specs/
            └── 2026-04-03-seminar-page-redesign-design.md
```

---

## 완료 기준

- [ ] 단일 `index.html` 파일로 동작
- [ ] 외부 JS 라이브러리 없음 (Google Fonts CDN은 허용)
- [ ] 스크롤 진행 바 작동
- [ ] 커스텀 커서 작동 (데스크탑), 모바일 비활성화
- [ ] 모든 `.reveal` 요소 IntersectionObserver 작동
- [ ] 타임라인 선 스크롤 드로우 작동
- [ ] Before/After 카운터 애니메이션 작동
- [ ] FAQ 아코디언 열기/닫기 작동
- [ ] 700px 이하 모바일 레이아웃 정상
- [ ] 신규 5개 섹션 (Before/After, 일정, 강사, 후기, FAQ) 모두 포함
