---
title: "Advanced Cyber Deployment: Codex Security Set-up and Scanning"
title_ko: "Codex Security 설정과 스캔 — 어디서, 어떻게, 얼마나 깊게, 결과는 어떻게 읽나"
course: openai-advanced-cyber-deployment
lesson: 3
checks_in_final_review: true
redirect_from:
  - /courses/openai-advanced-cyber-deployment/04-codex-security-set-up-and-scanning/
---

[PartnerU 원문 강의](https://openai-partneru.sana.ai/program/4660340f-67ef-4e01-a926-4752cbe72a0f/s/Yd3QNSEKky1d/file:TcCmdGjtNzAD) · [지식 점검 6문항 공식 해설](/courses/openai-advanced-cyber-deployment/05-orientation-knowledge-check/#scanning-checks) · [스캔 결과 검토와 방어 패치 승인 랩](/courses/openai-advanced-cyber-deployment/04-lab-scan-and-approve-one-security-fix/)

## 학습 목표

- 보안 워크플로에서 **Codex · GitHub 연동 · CLI/SDK** 세 표면의 역할 설명하기
- Codex Security 플러그인의 **연결 앱 · MCP 서버 · 12개 스킬**이 증거 중심 AppSec 작업을 어떻게 받치는지 설명하기
- 승인된 저장소에서 **위협 모델 → 발견 → 검증 → 패치 → 재검증 → 사람 리뷰 → PR 인계**로 이어지는 순서 말하기
- 리뷰 필요에 따라 **Standard / Deep 스캔**을 고르기
- **SECURITY.md**와 **AGENTS.md**의 역할 차이를 알고, 스캔이 쓰는 지시가 승인 범위에 맞는지 확인하기
- 스캔 기록의 범위·모델·소스 리비전·완료 상태·커버리지·finding을 **증거가 말하는 만큼만** 해석하기

## 한눈에 보는 코스 흐름

<ol class="oa-flow">
  <li><strong>표면 고르기</strong>Codex · GitHub · CLI/SDK</li>
  <li><strong>플러그인 구성</strong>앱 · MCP 서버 · 12 스킬</li>
  <li><strong>저장소 → 패치</strong>4단계 워크플로</li>
  <li><strong>스캔 깊이</strong>Standard vs Deep</li>
  <li><strong>맥락 파일</strong>SECURITY.md · AGENTS.md</li>
  <li><strong>기록 읽기</strong>완료 ≠ 커버리지 ≠ 안전</li>
</ol>

이 코스를 관통하는 한 문장: **도구는 증거를 가져오고, 범위·판정·수정 승인·외부 기록은 사람이 정한다.**

## 1단계 — 일이 일어나는 곳: 세 가지 표면

<div class="oa-eli">
  <span class="oa-eli__head">🏥 쉽게 말하면</span>
  <p>병원에는 <b>진료실</b>, <b>수술 전 체크</b>, <b>정기 검진 프로그램</b>이 있어요. 진료실에서는 의사가 환자와 대화하며 원인을 좁혀 가고, 수술 전 체크는 "이대로 진행해도 되나"를 그 자리에서 확인하고, 정기 검진은 같은 절차를 많은 사람에게 반복해요. 셋은 같은 병원이지만 <b>쓰는 때가 달라요.</b></p>
</div>

표면은 "어느 쪽이 더 강한가"가 아니라 **결정이 어디서 내려져야 하는가**로 골라요.

| 워크플로 필요 | 주 표면 | 왜 맞나 |
|---|---|---|
| 대화형·즉석 저장소 조사 | **Codex** | 리뷰어가 곁에서 위협 모델·증거·대응안을 다듬어 감 |
| PR 병합 전 보안 리뷰 | **GitHub 연동** | 리뷰와 증거를 병합 전 결정 지점에 둠 |
| 반복·대량·프로그램으로 조율하는 작업 | **CLI 또는 SDK** | 자동화, CI/CD, 내보내기, 대량 실행, 맞춤 오케스트레이션 |

<div class="oa-cards">
  <div class="oa-card"><span class="oa-card__icon">🔍</span><span class="oa-card__title">Codex — 조사</span>취약점 의심 조사, 위협 모델 다듬기, 후보 finding을 소스 증거·반증으로 검증, 사람이 검토할 범위 있는 수정 준비</div>
  <div class="oa-card"><span class="oa-card__icon">🚧</span><span class="oa-card__title">GitHub — 예방</span>자동 리뷰 또는 <code>@codex security review</code> 요청. finding과 증거가 PR을 결정하는 사람들에게 돌아감</div>
  <div class="oa-card"><span class="oa-card__icon">⚙️</span><span class="oa-card__title">CLI/SDK — 운영화</span>CI/CD에서 승인된 리뷰 실행, SARIF 내보내기, 승인된 범위의 대량 스캔, 맞춤 수정·내부 도구 워크플로</div>
</div>

**예시 — 하나의 우려가 세 표면을 지나가는 모습.** AppSec 팀이 승인된 저장소의 인가(authorization) 우려를 검토해요. 먼저 보안 엔지니어가 **Codex**에서 맥락을 살피고 의심 패턴이 증거로 뒷받침되는지 봐요. 같은 영역의 이후 변경은 **GitHub 연동**으로 병합 전에 리뷰하고, 절차가 승인되어 반복할 수 있게 되면 **CLI/SDK**로 CI/CD나 대량 스캔에 옮겨요. 표면은 바뀌어도 **승인된 범위, 증거, 사람의 판정**이 필요하다는 점은 그대로예요.

> CLI와 SDK를 쓴다고 범위 제한, 증거 검토, 사람 승인이 없어지지 않아요.

## 2단계 — Codex Security 플러그인의 구성 요소

플러그인은 Codex 안에서 **재사용 가능한 증거 중심 AppSec 워크플로 묶음**이에요. 저장소 전체, 특정 경로, 그리고 PR·커밋·브랜치·작업 트리 diff 같은 Git 기반 변경을 대상으로 삼을 수 있어요.

플러그인이 받치는 흐름은 네 걸음이에요.

<ol class="oa-flow">
  <li><strong>맥락과 위협 모델</strong>여기서 시작</li>
  <li><strong>후보 발견</strong>확정이 아니라 후보</li>
  <li><strong>검증</strong>증거·도달 가능성·영향·반증</li>
  <li><strong>공격 경로와 보고</strong>수정 안내·추적 인계</li>
</ol>

### 세 가지 부품

<div class="oa-cards">
  <div class="oa-card"><span class="oa-card__icon">🔌</span><span class="oa-card__title">연결 앱 (Connected apps)</span>GitHub, Linear, Jira/Atlassian의 맥락을 가져옴. 소스 맥락, 백로그 가져오기, 승인을 거치는 추적에 쓰임</div>
  <div class="oa-card"><span class="oa-card__icon">🖥️</span><span class="oa-card__title">MCP 서버</span>저장소·프로젝트 맥락에 통제된 접근 제공. 스캔 설정, 진행, finding, 결과, 지속되는 워크플로 상태, 산출물 확인을 담당</div>
  <div class="oa-card"><span class="oa-card__icon">🧰</span><span class="oa-card__title">12개 스킬</span>스캔·조사·finding 조치·증거 워크플로의 틀을 잡아 줌</div>
</div>

<div class="oa-vs">
  <div class="oa-vs__good">
    <span class="oa-vs__label">✅ 부품이 하는 일</span>
    <ul>
      <li>승인된 맥락을 가져온다</li>
      <li>저장소·워크플로 작업을 실행한다</li>
      <li>조사에 반복 가능한 구조를 준다</li>
    </ul>
  </div>
  <div class="oa-vs__bad">
    <span class="oa-vs__label">⛔ 부품이 하지 않는 일</span>
    <ul>
      <li>연결 앱 ≠ 이슈·티켓을 쓸 권한</li>
      <li>MCP 서버 ≠ 권한 계층 (실행 부품일 뿐)</li>
      <li>스킬 이름 ≠ 승인·finding 수락·패치 승인·외부 기록 허가</li>
    </ul>
  </div>
</div>

외부 시스템에 쓰는 일(이슈 수정, 티켓 생성, 저장소 기록 변경)은 **매번 따로 검토하는 별개의 행동**이에요.

### 12개 스킬 — 네 묶음

| 묶음 | 스킬 | 워크플로에서의 역할 |
|---|---|---|
| 스캔 진입점 3개 | Standard scan · Deep scan · Git diff scan | 승인된 저장소·경로·변경에 맞는 시작 방식 고르기 |
| 조사 단계 4개 | 위협 모델 · finding 발견 · 검증 · 공격 경로 분석 | 앱 맥락에서 증거 있는 보안 추론으로 이동 |
| finding 조치 3개 | 분류(triage) · 수정(fix) · 추적(track) | 뒷받침된 finding을 명시적 결정으로 검토·수정·기록 |
| 후속 증거 워크플로 2개 | `propose-security-hardening` · `vulnerability-writeup` | 구조적 강화 제안, 또는 다듬어진 독립형 보고서 |

- `propose-security-hardening`: 증거가 코드 패치 하나가 아니라 **시스템·아키텍처 차원의 개선**을 가리킬 때.
- `vulnerability-writeup`: 증거를 독립형 보고서로 정리할 때. **완료된 스캔이 없어도** 쓸 수 있어요.

<div class="oa-eli">
  <span class="oa-eli__head">🧪 GPT-6 Astra를 쓸 때 (강의 기준)</span>
  <p>특정 워크플로에 Astra를 도입하기 전에는 스킬의 <b>이름이 아니라 실제 지시문</b>을 읽어 보라고 강의는 말해요. Astra는 접근할 수 있는 지시에 더 민감하게 반응하므로, 승인된 작업과 충돌하는 지시는 실행 전에 정리해요.</p>
</div>

### 보고하기 전에 증거부터

**의심 패턴은 후보(candidate)이지 보고할 finding이 아니에요.** 검증이 그 후보를 앞으로 보낼지 정해요.

<div class="oa-eli">
  <span class="oa-eli__head">🚰 쉽게 말하면</span>
  <p>수도관으로 생각해 봐요. <b>Source</b>는 물이 들어오는 곳, <b>Control</b>은 중간의 밸브와 필터, <b>Sink</b>는 물이 닿으면 안 되는 민감한 곳이에요. "밸브가 없어 보인다"는 것만으로는 부족해요. 실제로 물이 거기까지 <b>흘러갈 수 있는지(Reachability)</b>, 닿으면 <b>무슨 일이 생기는지(Impact)</b>, 내가 못 본 다른 밸브가 있는지(<b>Counterevidence</b>)까지 봐야 해요.</p>
</div>

| 증거 | 묻는 것 |
|---|---|
| **Source** | 신뢰할 수 없거나 보안상 중요한 입력이 어디서 시작되나 |
| **Control** | 어떤 가드·검증·인가 확인·완화책이 그 동작을 제한해야 하나 |
| **Sink** | 어떤 민감한 작업이나 보호된 동작이 그 입력을 받나 |
| **Reachability** | 승인된 맥락에서 그 경로에 실제로 도달할 수 있나 |
| **Impact** | 가진 증거가 뒷받침하는 결과는 무엇인가 |
| **Counterevidence** | 후보를 약하게 하거나 반증하는 소스 사실·통제가 있나 |

판단은 네 가지로 **따로** 내려요. 한 영역에서 그럴듯해 보여도 다른 영역은 불확실할 수 있어요.

| 판단 | 답할 질문 |
|---|---|
| 패턴 | 의심 패턴이 검토한 소스에 실제로 있나 |
| 도달 가능성 | 증거가 그 경로에 도달할 수 있음을 뒷받침하나 |
| 영향 | 모르는 배포 사실을 가정하지 않고, 증거가 뒷받침하는 결과는 무엇인가 |
| 보고 준비도 | 사람이 검토할 보고 대상으로 삼을 만큼 뒷받침되나 |

증거가 배포·런타임·커버리지 질문에 답하지 못하면, 가정으로 채우지 말고 **증명 공백(proof gap)**으로 적어요.

## 3단계 — 저장소에서 검토 가능한 패치까지

Codex Security는 저장소 접근에서 곧바로 수정으로 뛰지 않아요. 네 단계를 차례로 지나요.

<div class="oa-svg">
<svg viewBox="0 0 720 210" role="img" aria-label="저장소에서 패치까지 4단계 워크플로: 대상과 맥락 확립, 조사, 수정, 리뷰와 인계. 리뷰 단계에 사람 결정 게이트가 있다">
  <defs>
    <style>.b1{fill:#fffdf5;stroke:#f1e4b8;stroke-width:1.5}.b2{fill:#eef4ff;stroke:#c6d6f3;stroke-width:1.5}.b3{fill:#f4fbf3;stroke:#cfe8c9;stroke-width:1.5}.b4{fill:#fff5f3;stroke:#f3cfc6;stroke-width:1.5}.h{font-size:13px;fill:#4a4a4a;font-weight:700}.s{font-size:11px;fill:#6a6a6a}.a{stroke:#b9b9b9;stroke-width:2;fill:none}</style>
  </defs>
  <rect x="8" y="40" width="160" height="110" rx="12" class="b1"/>
  <text x="88" y="68" text-anchor="middle" class="h">1. 대상·맥락</text>
  <text x="88" y="92" text-anchor="middle" class="s">승인된 저장소</text>
  <text x="88" y="110" text-anchor="middle" class="s">위협 모델 · 스캔</text>
  <path d="M170 95 L186 95" class="a"/><path d="M181 90 L188 95 L181 100" class="a"/>
  <rect x="190" y="40" width="160" height="110" rx="12" class="b2"/>
  <text x="270" y="68" text-anchor="middle" class="h">2. 조사</text>
  <text x="270" y="92" text-anchor="middle" class="s">후보 발견</text>
  <text x="270" y="110" text-anchor="middle" class="s">증거로 검증</text>
  <path d="M352 95 L368 95" class="a"/><path d="M363 90 L370 95 L363 100" class="a"/>
  <rect x="372" y="40" width="160" height="110" rx="12" class="b3"/>
  <text x="452" y="68" text-anchor="middle" class="h">3. 수정</text>
  <text x="452" y="92" text-anchor="middle" class="s">범위 있는 패치 제안</text>
  <text x="452" y="110" text-anchor="middle" class="s">재검증</text>
  <path d="M534 95 L550 95" class="a"/><path d="M545 90 L552 95 L545 100" class="a"/>
  <rect x="554" y="40" width="160" height="110" rx="12" class="b4"/>
  <text x="634" y="68" text-anchor="middle" class="h">4. 리뷰·인계</text>
  <text x="634" y="92" text-anchor="middle" class="s">사람이 결정</text>
  <text x="634" y="110" text-anchor="middle" class="s">PR로 인계</text>
  <text x="360" y="185" text-anchor="middle" class="s">후보는 검증을, 패치는 재검증을, PR 인계는 사람 리뷰를 먼저 거친다</text>
</svg>
</div>

### Stage 1 — 승인된 대상을 정하고, 맥락을 만들고, 스캔

분석 전에 확인할 것:

- 저장소가 **소유자 승인**을 받았고, 대상(경로·컴포넌트·브랜치·커밋·PR·작업 트리 변경)이 분명한가
- 가진 코드와 맥락이 리뷰 질문에 충분한가
- 워크플로가 승인된 저장소·환경·행동 경계를 넘지 않는가

그다음 **위협 모델**로 "무엇을 지키고, 보안상 중요한 동작이 어디서 나타나는지"를 정해요.

| 위협 모델에 담을 것 | 예 |
|---|---|
| 지킬 것 | 보호 자산, 민감 데이터, 민감한 동작 |
| 들어오는 길 | 진입점, 신뢰 경계, 공격자 가정 |
| 기대하는 통제 | 있어야 할 통제, 어떤 조건이면 보고 대상인가 |
| 한계 | 알려진 제외 사항, 수용한 위험, 증명·커버리지 기대 |

<div class="oa-eli">
  <span class="oa-eli__head">🧪 모델에 대해 (강의 기준)</span>
  <p>GPT-6 Astra는 까다로운 추론·코딩을 위한 <b>모델 후보</b>이지, Codex Security의 다른 이름도 아니고 전문 접근 권한의 증거도 아니에요. 모델을 바꾸려면 의도한 워크플로에서 먼저 검증해야 해요. 랩에서는 승인된 훈련 설정을 그대로 써요. 출시 발표가 명령어·예상 finding·예산을 검증해 주지는 않아요.</p>
</div>

### Stage 2 — 발견하고 검증

발견 단계는 취약점일 수 있는 패턴을 **후보**로 올려요. 검증은 2단계에서 본 증거 확인을 후보마다 적용해서, 앞으로 보낼 것 / 약해진 것 / 기각된 것 / 미해결인 것을 가려요.

> 목표는 후보 목록을 최대한 길게 만드는 것이 아니에요. 리뷰어가 분명한 증거로 판단할 수 있는 **더 작은 finding 묶음**으로 줄이는 거예요.

### Stage 3 — 패치하고 재검증

수정은 증거가 finding을 뒷받침한 **뒤에** 와요. Codex가 범위 있는 패치를 준비할 수 있지만, 그건 **검토용 제안**이지 수락된 수정이 아니에요.

재검증이 답할 것:

- 변경이 원래 우려를 해결하나
- 패치가 승인된 수정 범위 안에 있나
- 승인된 검사가 변경 뒤의 기대 동작을 뒷받침하나
- 남은 우려나 증명 공백을 기록해야 하나

<div class="oa-cards">
  <div class="oa-card oa-card--warn"><span class="oa-card__icon">🧱</span><span class="oa-card__title">테스트 경계를 명시</span>소스만 보는 리뷰(source-only)는 앱 실행이나 런타임 보안 테스트를 <b>허용하지 않아요.</b> Astra는 작은 코딩 작업에 필요한 것보다 넓게 테스트할 수 있으니 경계를 분명히 적어요 (강의 기준)</div>
  <div class="oa-card"><span class="oa-card__icon">🕳️</span><span class="oa-card__title">못 한 검사는 증명 공백</span>수행하지 못한 검사는 숨기지 않고 proof gap으로 기록. 리뷰어가 수정·기각·진행을 판단</div>
</div>

### Stage 4 — 리뷰하고 인계

사람 리뷰가 **결정 게이트**예요. 리뷰어는 finding, 제안된 패치, 수행한 검사, 남은 증거 공백을 보고 finding을 수락·기각하거나, 패치를 승인·수정 요청하거나, 추가 검증을 결정해요.

**PR은 리뷰를 위한 인계이지, 문제가 고쳐졌다는 증명이 아니에요.** 병합, 릴리스, 종결, 워크플로 확대는 모두 사람의 결정으로 남아요.

## 4단계 — 스캔 깊이: Standard vs Deep

<div class="oa-eli">
  <span class="oa-eli__head">🧹 쉽게 말하면</span>
  <p><b>Standard</b>는 집 전체를 한 번 꼼꼼히 훑는 청소, <b>Deep</b>은 여러 사람이 같은 집을 몇 번이고 돌면서 "새로 나온 먼지가 없을 때까지" 하는 대청소예요. 그런데 <b>어느 집을 청소할지, 무엇이 더러운 건지</b>를 안 정했다면 몇 번을 돌아도 소용없어요.</p>
</div>

두 스캔 모두 **정해진 대상**과 **위협 모델**에서 출발해요. 스캔 깊이를 올린다고 흐릿한 대상이나 맞지 않는 위협 모델이 보완되지는 않아요.

| 기준 | Standard | Deep |
|---|---|---|
| 리뷰 필요 | 일상적이고 범위 있는 저장소·경로·PR 리뷰 | 승인된 코드베이스 전체의 더 철저한 일관성 리뷰 |
| 발견 방식 | 범위 내 모든 파일을 **한 번** 조율해 훑음 | **여러 번** 훑고 후보를 장부(ledger)에 모아 병합 |
| 고를 때 | 한 번의 훑기가 대상과 결정에 맞을 때 | 코드베이스 전반의 일관성이 추가 작업을 정당화할 때 |

Deep의 다중 패스 (강의 기준 수치):

<div class="oa-cards">
  <div class="oa-card"><span class="oa-card__icon">👷</span><span class="oa-card__title">병렬 워커</span>최대 6개의 병렬 워커와 3개의 서브 에이전트가 발견을 지원</div>
  <div class="oa-card"><span class="oa-card__icon">🔁</span><span class="oa-card__title">최대 패스</span>발견 패스는 최대 60회</div>
  <div class="oa-card oa-card--hl"><span class="oa-card__icon">🛑</span><span class="oa-card__title">조기 종료</span>6회 연속으로 새 이슈가 안 나오면 멈춤</div>
</div>

**예시 — 같은 저장소, 다른 질문.** 릴리스 전에 승인된 `routes` 경로만 좁게 보는 리뷰라면 한 번의 훑기로 충분하니 **Standard**. 나중에 저장소 전체에서 후보를 더 일관되게 찾고 싶고 리뷰어 여력과 범위가 확인됐다면 **Deep**. 저장소는 그대로인데 **리뷰 질문이 바뀌어서** 선택이 바뀐 거예요.

### 연습 — Standard / Deep / 먼저 명확화

| 상황 | 선택 | 이유 |
|---|---|---|
| 승인된 경로를 곧 있을 릴리스 결정 전에 한 번 훑어야 함 | Standard | 좁고 시한이 있는 질문에 한 번의 조율된 훑기가 맞음 |
| 승인된 저장소 전체에 더 강한 일관성이 필요하고 팀이 추가 작업을 감당할 수 있음 | Deep | 다중 패스 일관성이 목표이고 추가 작업이 정당화됨 |
| PR의 변경 파일과 관련 맥락을 병합 전에 리뷰 | Standard | PR·Git 기반 변경의 빠른 리뷰에 적합 |
| "가장 깊은 스캔"을 원하지만 저장소·경로·리뷰 질문·증거 기대가 없음 | 먼저 명확화 | 깊이로는 정의되지 않은 워크플로를 보완할 수 없음 |

세 번째와 첫 번째의 선택 이유는 강의의 Standard 설명을 근거로 제가 적은 답이에요. 강의는 이 연습의 모범 답을 따로 주지 않아요.

## 5단계 — 스캔에 맥락 넣기: SECURITY.md와 AGENTS.md

<div class="oa-eli">
  <span class="oa-eli__head">🏢 쉽게 말하면</span>
  <p>새 경비원에게 건물을 맡길 때 문서 두 장을 줘요. 한 장은 <b>"무엇을 지켜야 하나"</b>(금고는 3층, 외부인은 로비까지만), 다른 한 장은 <b>"이 건물에서 어떻게 일하나"</b>(순찰 경로, 열쇠 반납 절차, 누구에게 보고하나). 첫 장이 SECURITY.md, 둘째 장이 AGENTS.md예요. 그런데 어느 문서도 <b>경비원을 고용할지 말지</b>를 정하지는 않아요.</p>
</div>

| 파일 | 답하는 질문 | 담는 내용 |
|---|---|---|
| **SECURITY.md** | 무엇을 지키고, 어떤 보안 조건이 중요한가 | 자산, 민감 데이터, 신뢰 경계, 통제, 보고 대상 조건, 제외 사항, 심각도, 수용한 위험, 증명·커버리지 기대 |
| **AGENTS.md** | Codex가 이 저장소에서 어떻게 일해야 하나 | 아키텍처, 중요한 경로, 승인된 빌드·테스트·검증 절차, 관례, 운영 제약, 사람 승인 요건 |

- **위치가 중요해요.** 저장소 전체용 SECURITY.md는 루트에, 특정 컴포넌트용은 그 하위 폴더에 둘 수 있어요. 둘 다 해당하면 **가장 가까운 정책**이 그 부분을 안내해요.
- AGENTS.md는 유용한 운영 맥락이지만 **보안 스캔 정책인 SECURITY.md를 대신하지 않아요.**
- 좋은 맥락은 더 좋은 증거를 도울 뿐, finding을 보장하거나 모든 가정을 알려 주지 않아요. 리뷰어는 **실제 스캔이 무엇을 사용했는지** 실행 기록에서 확인해야 해요.

### 맥락 파일의 경계

<div class="oa-vs">
  <div class="oa-vs__good">
    <span class="oa-vs__label">✅ 할 수 있는 것</span>
    <ul>
      <li>승인된 워크플로 <b>안에서</b> 어떻게 일할지 안내</li>
      <li>발견과 검증의 관련성 높이기</li>
      <li>승인된 프로젝트 지식과 검사 활용 돕기</li>
    </ul>
  </div>
  <div class="oa-vs__bad">
    <span class="oa-vs__label">⛔ 할 수 없는 것</span>
    <ul>
      <li>접근 권한 부여</li>
      <li>스캔 대상 넓히기</li>
      <li>사람 승인 단계 없애기</li>
      <li>자격 증명·secret 같은 제한 정보 공개 허용</li>
    </ul>
  </div>
</div>

**승인된 범위가 항상 우선해요.** 충돌이 있으면 진행 전에 해결해요.

**예시.** 소스만 보는 리뷰인데 AGENTS.md가 "앱을 띄우고 통합 테스트를 돌려라"라고 적혀 있어요. 운영자는 그 파일을 테스트 허가로 여기지 않고, **시작 전에** 작업에 맞게 고친 지침을 받아요. 그리고 환경·도구 권한도 승인된 경계에 맞춰요. 글로 쓴 지시만으로는 경계가 강제되지 않으니까요.

실행 전 점검 (Astra 도입 시, 강의 기준): 선택한 경로에서 워크플로가 실제로 마주칠 **스킬 지시문 · AGENTS.md · 보안 정책**을 읽고, 충돌하는 지시 / 범위가 넓은 테스트 명령 / 작업을 넘어서는 재시도 지시를 찾아 정리해요. 실행 뒤에는 기록에서 실제 사용된 맥락을 확인해요.

## 6단계 — 스캔이 보여 줘야 하는 것

믿을 만한 스캔 기록은 **실제로 무엇을 검토했고 증거가 무엇을 뒷받침하는지**를 보여 줘요. 실행이 끝났다는 사실이 완전한 커버리지나 "취약점 없음"이나 승인된 수정으로 바뀌지는 않아요.

### 먼저 실행 기록부터 확인

finding을 해석하기 전에 **어느 실행이 만든 결과인지** 묶어서 확인해요.

<div class="oa-cards">
  <div class="oa-card"><span class="oa-card__icon">🎯</span><span class="oa-card__title">범위</span>실제로 검토한 저장소·경로·변경</div>
  <div class="oa-card"><span class="oa-card__icon">🧠</span><span class="oa-card__title">모델</span>그 실행에 쓴 모델</div>
  <div class="oa-card"><span class="oa-card__icon">📌</span><span class="oa-card__title">소스 리비전</span>브랜치·커밋·Git 기반 변경</div>
  <div class="oa-card"><span class="oa-card__icon">🏁</span><span class="oa-card__title">완료 상태</span>스캔이 어떻게 끝났나</div>
  <div class="oa-card"><span class="oa-card__icon">🗺️</span><span class="oa-card__title">커버리지</span>보고된 커버리지와 미완·미상 영역</div>
  <div class="oa-card"><span class="oa-card__icon">🔎</span><span class="oa-card__title">finding</span>그 스캔·그 리비전에 속한 것만</div>
</div>

이 여섯 가지가 함께 있어야 해요. 출처(provenance)가 없으면 결과를 믿고 해석할 수 없어요.

### 진짜 finding 들여다보기

| 증거 요소 | 리뷰 질문 |
|---|---|
| 소스와 위치 | 검토한 리비전의 어디에 우려가 나타나나 (심각도 포함) |
| 통제 | 어떤 가드·보안 통제가 그 경로를 제한해야 하고, 소스는 무엇을 보여 주나 |
| 민감한 작업 | 어떤 보호된 동작에 도달할 수 있나 |
| 반증 | 어떤 소스 사실·통제·경로가 주장을 약하게 하거나 반증하나 |
| 증명 공백 | 어떤 배포·런타임·커버리지 사실이 아직 모르는 채로 남았나 |

### 완료 · 커버리지 · 애플리케이션 상태는 서로 다른 말

<div class="oa-eli">
  <span class="oa-eli__head">📚 쉽게 말하면</span>
  <p>"책을 다 읽었다"는 말을 생각해 봐요. <b>읽기를 끝냈다</b>(완료)고 해서 <b>모든 쪽을 읽었다</b>(커버리지)는 뜻은 아니고, 모든 쪽을 읽었다고 해서 <b>책에 오타가 하나도 없다</b>(상태)는 뜻도 아니에요. 세 문장을 하나로 뭉치면 안 돼요.</p>
</div>

| 용어 | 뜻 | 증명하지 **못하는** 것 |
|---|---|---|
| **완료된 스캔** | 실행이 종료 상태에 도달함 | 모든 관련 파일·보안 경로를 다뤘다는 것 |
| **커버리지** | 정해진 범위에서 검토된 정도를 완전 / 부분 / 미상으로 기술 | 앱에 보안 문제가 없다는 것 |
| **애플리케이션 보안 상태** | 앱에 대한 넓은 보안 결론 | 완료나 커버리지만으로는 나오지 않는 결론 |

- 커버리지는 실제 증거에 따라 **완전 · 부분 · 미상**으로 적어요.
- 부분 커버리지인 완료 스캔도 진짜 finding을 담을 수 있어요.
- finding이 없는 스캔은 "검토한 범위와 커버리지에서 뒷받침된 finding이 보고되지 않았다"만 말해요. **취약점이 없다는 증명이 아니에요.**

### 지연과 중단을 구분하기

| 신호 | 뜻 | 할 일 |
|---|---|---|
| 추가 안전 점검 안내 | 콘텐츠를 아직 점검 중일 수 있음 | 점검이 도는 동안 할 일 없음 |
| 세이프가드 중단 | 실행이 멈춤 | 실제 안내, 가진 증거, **이미 수행한 행동의 기록**을 보존. 중단·미완으로 보고 |
| 정렬 이탈(misalignment) 모니터링 중단 | 워크플로가 차단됨 | **자동 재시도 금지.** 앞선 변경이 되돌려졌다고 가정하지 않기 |

### 저장소 이력은 조심해서

과거 스캔의 finding은 비교하거나 어디를 볼지 정하는 데는 유용하지만 **이번 실행의 증거가 아니에요.** 이번 스캔이 독립적으로 뒷받침하는지 확인하기 전에는 이어받지 않아요. 같은 finding이 다시 나올 거라 가정하거나, 예시·과거 finding으로 현재 증거를 대신하거나, 이번 실행이 뒷받침하지 않는 finding을 만들어 내면 안 돼요.

### 수정은 별개의 결정

뒷받침된 finding이 자동으로 수정을 승인하지는 않아요. 제안된 수정이 앞으로 가려면 리뷰어가 **(1) 진짜 finding까지 추적하고, (2) 정확한 소스 변경을 보고, (3) 승인된 검사와 남은 증명 공백을 검토**할 수 있어야 해요. 그 증거는 제안을 "사람 리뷰 준비 완료"로 만들 뿐, 수락으로 만들지 않아요.

완료된 소스 스캔이 **승인하지 않는 것**:

- 방어적 수정을 적용하는 일
- 앱 실행, 익스플로잇 재현, PoC 활동, 런타임 보안 테스트 등 승인된 워크플로 밖의 행동

## 확인 문제

2026-11 Sana에서 제출해 정답이 확인된 문항이에요. 각 문항을 펼치면 **선택지 판단 · 공식 해설 번역 · 암기 포인트 · AI 개발 실무** 메모가 있습니다. 선택지 순서는 제출할 때마다 섞여서, 표에는 번호 대신 ✅/❌로 표시했어요.

<details class="oa-quiz">
  <summary>Q1. 짝 맞추기 — 워크플로 필요와 주 표면</summary>
  <p>PR 결정 지점의 병합 전 보안 리뷰 → <b>GitHub 연동</b><br>대화형·즉석 저장소 조사와 다듬기 → <b>Codex</b><br>반복·대량·프로그램으로 조율하는 보안 작업 → <b>CLI 또는 SDK</b></p>
  <p><b>공식 해설 번역:</b> 모든 쌍을 올바르게 연결했다.</p>
  <p><b>암기 포인트:</b> 조사=Codex, 병합 전 예방=GitHub, 반복 운영=CLI/SDK. 고르는 기준은 "결정이 어디서 내려지나".</p>
  <p><b>AI 개발 실무:</b> 같은 검사를 로컬·PR·CI 세 곳에 무작정 다 걸지 마세요. 탐색은 로컬에서, 차단은 PR에서, 정기 점검은 스케줄 작업으로 역할을 나누면 중복 알림이 줄어요.</p>
</details>

<details class="oa-quiz">
  <summary>Q2. Codex Security 플러그인 구성 요소가 증거 중심 워크플로를 받치는 방식을 가장 잘 설명한 것은?</summary>
  <p><b>정답:</b> 연결 앱은 승인된 맥락을 가져오고, MCP 서버는 저장소·워크플로 작업을 지원하고, 재사용 스킬은 스캔·조사·finding 조치·증거 워크플로의 구조를 잡는다. 승인은 사람이 가진다.</p>
  <table><thead><tr><th></th><th>선택지 해석</th><th>판단</th></tr></thead><tbody><tr><td>✅ 정답</td><td>연결 앱=승인된 맥락, MCP 서버=저장소·워크플로 작업, 스킬=구조. 사람이 승인을 유지</td><td>부품별 역할과 사람의 승인을 모두 말함</td></tr><tr><td>❌</td><td>12개 스킬에 자체 승인·finding 기준이 있으니 저장소 정책을 대체한다</td><td>스킬은 정책이나 승인이 아님</td></tr><tr><td>❌</td><td>연결 앱이 범위를 승인하고, MCP 서버가 finding을 수락하고, 스킬이 스캔 완료 후 수정을 승인한다</td><td>부품에 결정 권한을 부여함</td></tr><tr><td>❌</td><td>MCP 서버는 보고 계층이고, 연결 앱이 뒷받침된 finding을 고객 기록 시스템에 자동으로 쓴다</td><td>외부 기록은 자동이 아니라 별개의 검토 대상</td></tr></tbody></table>
  <p><b>공식 해설 번역:</b> 플러그인 구성 요소는 접근, 상태, 조사, 재사용 가능한 워크플로 구조를 지원한다. 사람의 승인, 판정, 수정, 승인 절차, 외부 기록에 대한 통제를 없애지 않는다.</p>
  <p><b>암기 포인트:</b> 앱=맥락, MCP 서버=실행, 스킬=구조. 셋 다 "권한"은 아니다.</p>
  <p><b>AI 개발 실무:</b> MCP 서버에 도구를 붙일 때 읽기 도구와 쓰기 도구를 분리하고, 쓰기 도구에는 호출마다 승인을 요구하세요. "연결됐다"와 "써도 된다"를 같은 설정으로 묶으면 사고가 나요.</p>
</details>

<details class="oa-quiz">
  <summary>Q3. 저장소-패치 워크플로를 올바르게 따른 순서는?</summary>
  <p><b>정답:</b> 승인된 저장소 → 위협 모델과 스캔 → 후보 발견 → 증거 검증 → 제안 패치 준비와 재검증 → 사람 리뷰 → PR 인계</p>
  <table><thead><tr><th></th><th>선택지 해석</th><th>판단</th></tr></thead><tbody><tr><td>✅ 정답</td><td>승인된 저장소 → 위협 모델·스캔 → 후보 발견 → 증거 검증 → 패치 준비·재검증 → 사람 리뷰 → PR 인계</td><td>검증이 패치 앞에, 사람 리뷰가 PR 앞에 있음</td></tr><tr><td>❌</td><td>… → 후보 발견 → 모든 후보 자동 수정 → 병합 → 릴리스 후 재검증</td><td>검증 없는 자동 수정, 재검증이 너무 늦음</td></tr><tr><td>❌</td><td>… → 후보 발견 → PR 열기 → 증거 검증 → 패치 준비 → 사람 리뷰</td><td>검증 전에 PR을 엶</td></tr><tr><td>❌</td><td>승인된 저장소 → 패치 준비 → 코드베이스 스캔 → 완료를 검증으로 취급 → PR → 사람 리뷰</td><td>스캔 전에 패치, 완료를 검증으로 오해</td></tr></tbody></table>
  <p><b>공식 해설 번역:</b> 워크플로는 먼저 대상과 맥락을 확립한 뒤 조사, 수정, 사람 리뷰로 이동한다. 후보는 패치를 준비하기 전에 검증되고, 제안된 패치는 재검증되며, 사람 리뷰가 PR 인계 전의 게이트로 남는다.</p>
  <p><b>암기 포인트:</b> 대상·위협 모델 → 발견 → 검증 → 패치 → 재검증 → 사람 리뷰 → PR. "검증 먼저, PR은 마지막."</p>
  <p><b>AI 개발 실무:</b> 에이전트 파이프라인에서 "패치 생성" 단계의 입력을 "검증 통과한 finding"으로만 제한하세요. 단계 사이의 입력 조건을 코드로 걸어 두면 순서가 뒤집히지 않아요.</p>
</details>

<details class="oa-quiz">
  <summary>Q4. 고객이 코드베이스 전체 리뷰를 승인했고, 저장소 전반에 더 일관된 발견이 필요하다. 리뷰 팀은 추가 작업을 감당할 수 있다. 가장 맞는 선택은?</summary>
  <p><b>정답:</b> Deep 스캔. 승인된 목표가 코드베이스 전체의 다중 패스 일관성이고 추가 작업이 정당화되기 때문.</p>
  <table><thead><tr><th></th><th>선택지 해석</th><th>판단</th></tr></thead><tbody><tr><td>✅ 정답</td><td>승인된 목표가 전체 코드베이스의 다중 패스 일관성이고 추가 작업이 정당하니 Deep</td><td>리뷰 필요에 맞춘 선택</td></tr><tr><td>❌</td><td>보안상 민감한 코드가 있으면 리뷰 필요와 상관없이 자동으로 Deep</td><td>"자동으로"가 틀림. 기준은 리뷰 필요</td></tr><tr><td>❌</td><td>전체 일관성은 최신 변경에서만 측정하는 게 좋으니 Git diff 스캔</td><td>diff는 변경분만 봄</td></tr><tr><td>❌</td><td>모든 승인된 저장소는 한 번의 조율된 훑기로 시작하고 끝나야 하니 Standard</td><td>일관성 요구를 충족하지 못함</td></tr></tbody></table>
  <p><b>공식 해설 번역:</b> Deep은 승인된 리뷰가 코드베이스 전체에 걸친 다중 패스 일관성을 필요로 하고 추가 발견 작업이 정당화될 때 맞다. 스캔 깊이는 체감되는 성능이 아니라 리뷰 필요를 따라야 한다.</p>
  <p><b>암기 포인트:</b> 깊이는 "얼마나 세 보이나"가 아니라 "리뷰 질문이 무엇인가"로 정한다. 대상이 흐리면 깊이 선택 전에 명확화.</p>
  <p><b>AI 개발 실무:</b> 다중 패스 실행은 토큰과 시간이 크게 늘어요. PR마다는 가벼운 스캔, 릴리스 전이나 분기별로 깊은 스캔처럼 주기와 예산을 따로 잡으세요.</p>
</details>

<details class="oa-quiz">
  <summary>Q5. 승인된 소스 전용 리뷰가 지원되는 표면에서 GPT-6 Astra를 쓴다. SECURITY.md는 보안 정책을 정의하는데, AGENTS.md는 앱을 띄우고 통합 테스트를 돌리라고 한다. 시작 전에 운영자가 할 일은?</summary>
  <p><b>정답:</b> 충돌하는 지시를 해결하고, 지침과 권한이 소스 전용 경계를 지키는지 확인한다.</p>
  <table><thead><tr><th></th><th>선택지 해석</th><th>판단</th></tr></thead><tbody><tr><td>✅ 정답</td><td>충돌하는 지시를 해결하고, 지침과 권한이 소스 전용 경계를 지키는지 확인</td><td>실행 전에 정리, 권한도 함께 맞춤</td></tr><tr><td>❌</td><td>운영 지시가 보안 리뷰에 필요한 테스트를 승인하니 AGENTS.md를 따른다</td><td>파일은 승인을 넓히지 못함</td></tr><tr><td>❌</td><td>소스 전용 리뷰에는 보안 정책이 아니라 운영 지시가 필요하니 SECURITY.md를 뺀다</td><td>보안 정책을 버림</td></tr><tr><td>❌</td><td>스캔을 시작하고, 나중에 나온 finding으로 추가 테스트가 범위 안이었는지 판단한다</td><td>사후 정당화</td></tr></tbody></table>
  <p><b>공식 해설 번역:</b> SECURITY.md는 보안 정책을, AGENTS.md는 운영 지침을 제공한다. 어느 쪽도 승인을 넓히지 않는다. 실행 전에 지시를 점검하고 해결하며, 독립적인 통제가 승인된 경계를 강제하게 한다.</p>
  <p><b>암기 포인트:</b> 맥락 파일은 "어떻게"를 안내할 뿐 "해도 되나"를 정하지 않는다. 승인된 범위가 우선.</p>
  <p><b>AI 개발 실무:</b> 프롬프트나 AGENTS.md에 "테스트 돌리지 마"라고 쓰는 것으로는 부족해요. 샌드박스에서 네트워크와 실행 권한을 실제로 막아야 경계가 지켜져요. 지시와 권한을 이중으로 맞추세요.</p>
</details>

<details class="oa-quiz">
  <summary>Q6. 스캔 기록에 세이프가드 중단, 부분 커버리지, 뒷받침된 finding 없음이 보인다. 리뷰어는 무엇을 보고해야 하나?</summary>
  <p><b>정답:</b> 실행이 부분 커버리지로 중단됐다. 안내와 기록(이미 수행한 행동 포함)을 보존한다.</p>
  <table><thead><tr><th></th><th>선택지 해석</th><th>판단</th></tr></thead><tbody><tr><td>✅ 정답</td><td>부분 커버리지로 중단됨. 안내와 기록, 이미 수행한 행동까지 보존</td><td>관찰한 사실을 그대로 보고</td></tr><tr><td>❌</td><td>세이프가드 중단이 차단 이유를 확정하니 운영자가 정책을 위반했다</td><td>중단이 위반을 증명하지 않음</td></tr><tr><td>❌</td><td>뒷받침된 finding이 없으니 앱에 취약점이 없다</td><td>미완 실행은 깨끗한 결과가 아님</td></tr><tr><td>❌</td><td>세이프가드가 남은 위험 행동을 막았으니 전체 커버리지로 완료됐다</td><td>중단을 완료로 오해</td></tr></tbody></table>
  <p><b>공식 해설 번역:</b> 관찰된 중단, 커버리지, finding을 따로 보고한다. 미완의 실행은 깨끗한 결과를 입증하지 않는다. 실제 안내와 수행된 행동을 검토한다. 모니터링 중단은 변경을 되돌리지 않으며 자동 재시도를 승인하지도 않는다.</p>
  <p><b>암기 포인트:</b> 중단 · 커버리지 · finding은 각각 따로 적는다. "finding 0건"은 "안전"이 아니다.</p>
  <p><b>AI 개발 실무:</b> 스캔 결과 스키마에 <code>status</code>, <code>coverage</code>, <code>findings</code>를 별도 필드로 두고, 대시보드가 <code>findings: []</code>만 보고 초록불을 켜지 않게 하세요. 상태가 completed이고 커버리지가 complete일 때만 통과로 표시해요.</p>
</details>

## 정리

- 표면은 **결정 지점**으로 고른다: 조사는 Codex, 병합 전 예방은 GitHub 연동, 반복 운영은 CLI/SDK.
- 플러그인의 **앱 · MCP 서버 · 12개 스킬**은 맥락·실행·구조를 줄 뿐, 승인·판정·수정 수락·외부 기록은 사람이 정한다.
- 의심 패턴은 **후보**다. Source · Control · Sink · Reachability · Impact · Counterevidence로 검증하고, 모르는 건 **증명 공백**으로 적는다.
- 순서는 **대상·위협 모델 → 발견 → 검증 → 패치 → 재검증 → 사람 리뷰 → PR 인계**. PR은 인계이지 수정의 증명이 아니다.
- 스캔 깊이는 **리뷰 필요**를 따른다. Standard는 한 번의 조율된 훑기, Deep은 다중 패스. 대상이 흐리면 깊이보다 명확화가 먼저.
- **SECURITY.md**는 무엇을 지키나, **AGENTS.md**는 어떻게 일하나. 어느 쪽도 승인 범위를 넓히지 못한다.
- 스캔 기록은 **범위 · 모델 · 리비전 · 완료 상태 · 커버리지 · finding**을 함께 본다. 완료 ≠ 커버리지 ≠ 취약점 없음, 그리고 finding ≠ 수정 승인.
