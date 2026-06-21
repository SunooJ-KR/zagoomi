# 펫 상태 & 진화 — 설계 문서 (한국어 번역)

> 원문: [`2026-06-16-pet-status-and-evolution-design.md`](./2026-06-16-pet-status-and-evolution-design.md)

- 작성일: 2026-06-16
- 브랜치: spec/pet-evolution-pipeline

## 목표

컨텍스트 메뉴에 두 항목과 그 동작을 구현한다:

- **펫상태 (Pet status)** — 펫 위에 패널을 토글로 띄워 포만감, EXP, 세 가지 성향
  게이지를 보여준다.
- **진화하기 (Evolve)** — EXP가 가득 찼을 때만 활성화되며, 펫을 다음 단계로
  진화시킨다. stage3(최종 단계)에서는 비활성화된다.

이를 통해 이미 `species.json`이 정의하고 있는 진화 트리를 실제 런타임에 연결한다
(현재는 stage1 스프라이트만 존재하고 앱이 이를 하드코딩해 사용 중이다).

## 핵심 모델

펫은 **EXP 게이지 1개**와 **성향 게이지 3개**를 가진다. 이들은 서로 다른 소스에서
증가한다:

- **EXP**는 시간이 지나면 자동으로 증가한다(포만감처럼 틱 단위지만 증가 방향).
  EXP가 현재 형태의 임계값에 도달하면 진화가 가능해진다.
- **성향(tendencies)**은 *사용자가 컴퓨터에서 실제로 하는 행동*에서 증가한다.
  최전면(활성) 앱을 주기적으로 관찰해 샘플링한다. 성향은 3종류:

  | key | 성향 | 활성 앱이 다음일 때 상승 |
  |---|---|---|
  | `maker` | 생산·창작 | IDE/터미널, 오피스, Notion, Figma |
  | `sage`  | 탐구·학습 | 브라우저, PDF/논문 리더, 강의 영상 |
  | `wild`  | 유희·감상 | 게임, YouTube/Netflix, 음악, 메신저 |

**진화 방향**은 **첫 진화 시점(stage1 → stage2)에만** 그 시점의 지배적(dominant)
성향으로 결정된다. stage2 → stage3은 같은 분기를 유지한다.

## 진화 분기 (krombi, 재정의)

기존 `beast/machine/morph` 화이트리스트는 코딩/연구/글쓰기 분류 시절의 잔재였다.
이를 성향에 맞춰 고정된 3개 분기로 교체한다. 각 분기는 모두 **stage1 정체성의
변형**이다(용암 슬라임은 어떤 분기에서도 불/용암 속성을 유지한다 — 슬라임→기계
같은 장르 전환은 없다):

| 분기 | 성향 | 테마 (stage2 → stage3) |
|---|---|---|
| `maker` | 생산·창작 | 마그마 대장장이 → 용암 골렘 (벼리고/만들고/형상화함) |
| `sage`  | 탐구·학습 | 도깨비불 → 지혜의 등불 정령 (밝히고/정제하고/앎) |
| `wild`  | 유희·감상 | 불꽃 야수 → 화염 정령 (거칠고/맹렬하고/장난스러움) |

### 새 `species.json` 스키마

```json
{
  "id": "krombi",
  "archetype": "slime",
  "branches": {
    "maker": { "label": "마그마 대장장이", "tendency": "생산·창작" },
    "sage":  { "label": "지혜의 등불 정령", "tendency": "탐구·학습" },
    "wild":  { "label": "불꽃 야수", "tendency": "유희·감상" }
  },
  "forms": {
    "stage1":       { "frameSize": 64, "expToEvolve": 100 },
    "stage2-maker": { "frameSize": 64, "from": "stage1", "branch": "maker", "expToEvolve": 300 },
    "stage2-sage":  { "frameSize": 64, "from": "stage1", "branch": "sage",  "expToEvolve": 300 },
    "stage2-wild":  { "frameSize": 64, "from": "stage1", "branch": "wild",  "expToEvolve": 300 },
    "stage3-maker": { "frameSize": 96, "from": "stage2-maker", "branch": "maker" },
    "stage3-sage":  { "frameSize": 96, "from": "stage2-sage",  "branch": "sage" },
    "stage3-wild":  { "frameSize": 96, "from": "stage2-wild",  "branch": "wild" }
  }
}
```

- `expToEvolve`가 없으면 최종 형태(stage3)를 의미 — 진화 버튼 비활성화.
- 각 형태의 `branch` 필드로 런타임이 지배적 성향에서 다음 형태를 결정한다.
- EXP 임계값(100/300)은 잠정값이며 조정 가능하다.

## 상태 모델 (`PetData`)

```ts
type Tendencies = { maker: number; sage: number; wild: number };

type PetData = {
  name: string;
  form: string;            // 현재 형태 키, 예: "stage1" | "stage2-maker" — 기존 `level` 대체
  status: { satiety: number };
  exp: number;             // 시간 기반; 진화 시 0으로 리셋
  tendencies: Tendencies;  // 활성 앱 기반
  unknownApps: Record<string, number>; // 매핑되지 않은 앱 관측 횟수(향후 매핑 확장용)
  last_updated: string;
};
```

### 마이그레이션

기존 저장 데이터(`level`, `status.satiety`만 존재)는 다음으로 변환된다:
`form = "stage1"`, `exp = 0`, `tendencies = {maker:0, sage:0, wild:0}`, `unknownApps = {}`.
기존 satiety/hunger 마이그레이션 로직은 유지한다.

## 활성 앱 감지 (이 빌드에서는 macOS 전용)

- 신규 Rust/Tauri 커맨드 `get_frontmost_app()`이 **NSWorkspace**의
  `frontmostApplication`을 통해 활성 앱의 이름 + bundle id를 반환한다. 윈도우
  제목이나 내용은 절대 읽지 않고 앱 식별 정보만 읽으므로 **손쉬운 접근 권한
  (Accessibility) 불필요**.
- 프론트엔드는 약 **30초**마다 폴링하고, 룩업 테이블로 앱을 성향에 매핑해
  해당 게이지에 소량의 가중치를 더한다.
- 약 30~40개의 잘 알려진 앱을 매핑한 내장 테이블(VSCode, Terminal/iTerm, Xcode,
  Chrome, Safari, Preview, Notion, Figma, MS Office, 한글, Slack, KakaoTalk, Steam,
  브라우저에서의 YouTube/Netflix는 모호하므로 → 브라우저=`sage`로 처리, Spotify 등).
- **매핑되지 않은 앱:** 게이지에는 영향 없음; `unknownApps[name]`을 증가시켜
  추후 테이블 확장에 참고한다.
- Windows 지원은 이 빌드에서는 **범위 밖**(문서화만, 구현 없음).

## 진화 로직

1. **진화 가능 여부?** `form.expToEvolve`가 존재하고 AND `exp >= form.expToEvolve`.
2. **다음 형태 결정:**
   - stage1에서: 지배적 성향(`tendencies`의 최댓값) 선택 → `stage2-<dominant>`.
     동률/전부 0(매핑 안 된 앱만 사용된 경우) → 기본 분기(`maker`)로 폴백
     — "미해결 사항" 참고.
   - stage2에서: 다음은 `stage3-<sameBranch>`.
3. **적용:** `form` 설정, `exp = 0`으로 리셋. 성향은 (리셋하지 않고) 유지되어
   stage3까지 분기가 일관되게 이어진다. 포만감은 변경 없음.
4. stage3: `expToEvolve` 없음 ⇒ 진화 액션 비활성화.

## 에셋 현황 — 메커닉 우선, 아트는 나중에

`krombi/stage1` 아트만 존재한다. 세 분기의 stage2/stage3 스프라이트는 아직 없다.
이번 빌드는 **메커닉 전체**(게이지, 감지, 진화 흐름, UI)를 전달한다. 진화한
형태는 **placeholder**로 표시한다: stage1 스프라이트를 분기별 색조(tint)/스케일
보정과 형태의 `label` 텍스트로 재사용한다. 실제 스프라이트는 추후 add-pet
파이프라인으로 제작해 로직 변경 없이 형태 폴더에 끼워 넣는다.

## UI

### 컨텍스트 메뉴 (네이티브 OS 팝업, 기존 `Menu` API)

기존 밥주기 / 크기 조절 항목에 추가:

- **펫상태** — 상태 패널 토글.
- **진화하기** — "진화 가능?"이 true일 때만 `enabled`이고, 그 외(및 stage3)에는
  비활성/회색 처리. 선택 시 진화를 실행하고 (선택적으로) 전환 연출을 재생한다.

### 상태 패널 (펫 위에 표시)

펫상태가 토글 ON 상태일 때 표시. 내용:

- 포만감(satiety) 바
- 경험치(EXP) 바 + 가득 찼을 때 "진화 가능!" 표시
- 성향 3종(maker/sage/wild) 바, 현재 지배 성향 강조 표시

### 창 클리핑 수정

투명 창은 펫 + 여백에 맞춰 크기가 정해지므로, 머리 위 패널을 띄우면 잘릴 수 있다
(이게 바로 컨텍스트 메뉴를 네이티브로 만든 이유). 펫상태가 **켜질 때** 창을
위쪽으로 확장해 패널 공간을 만들고, **꺼질 때** 원래 크기로 복원한다. 커밋된
`window_size`(리사이즈 기능)는 별도로 유지된다.

## add-pet 스킬 변경

현재 스킬은 분기를 자유 스타일 풀(`beast/machine/morph…`)에서 아키타입에 맞게
고르고, 추상적인 `stat >= threshold` 조건을 사용한다. 새 모델에 맞게 갱신한다:

1. **인터뷰(Step 1):** stage1 컨셉을 정한 뒤, 어시스턴트가 **고정된 성향에 맞춘
   세 가지 진화 테마를 제안**한다(`maker` 생산·창작 / `sage` 탐구·학습 / `wild`
   유희·감상), 각각 stage1 정체성의 변형이며(Identity-variation 규칙 참고),
   사용자가 추가로 준 컨셉을 반영한다. 사용자가 확인/조정한 뒤 카탈로그 +
   프롬프트를 생성한다. (예: 토끼 → maker: 무장한/장인 토끼; sage: 달/천문관측
   토끼; wild: 뿔 달린 야생 토끼 — 모두 명백히 토끼.)
2. **정체성 변형 원칙**(자유 풀 가이드를 대체하는 새 규칙): stage2/3은 stage1의
   핵심 정체성(재질/속성/실루엣 계보)을 유지하면서 분기의 성향 쪽으로
   특화되어야 한다. 장르 전환 금지.
3. **스키마/템플릿 업데이트:** `species.json` 템플릿이 `branchWhitelist` +
   `condition.stat/gte`에서 위의 `branches` 맵 + `branch` + `expToEvolve`로
   바뀐다. `references/templates.md`, Evolution-model 섹션, Scope, Notes를
   이에 맞게 갱신한다. `catalog.json`의 `branches`는 분기 키(`maker/sage/wild`)를
   그대로 미러링한다.

## 범위 밖

- 실제 stage2/stage3 아트(placeholder만, add-pet으로 추후 제작).
- Windows/Linux 활성 앱 감지.
- 최소한의 placeholder를 넘어서는 진화 전환 FX.
- 잠정값을 넘어선 EXP 비율/성향 가중치 튜닝.

## 미해결 사항 (기본값 가정; 리뷰 시 조정)

- **상태 패널 범위:** 5개 게이지(포만감 + EXP + 성향 3개) 모두 표시. *(예/가정)*
- **`scholar` → `sage`** 이름 변경, "도깨비불 → 지혜의 등불 정령" 테마. *(예/가정)*
- **창 클리핑 수정:** 패널 표시 중에는 창 확장. *(예/가정)*
- **성향 동률/전부 0 처리:** 기본값은 `maker` 분기. *(가정; 대신 진화 시점에
  사용자가 직접 고르게 할 수도 있음.)*
