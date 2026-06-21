# Krobi 인수인계 문서

> 이 문서는 프로젝트 구조와 동작 방식을 정리한 인수인계용 문서입니다.
> 영어로 작성된 설계/스킬 문서는 별도의 한국어 번역본을 만들어 두었고,
> 아래 "문서 목록" 표에서 원문 ↔ 번역본 경로를 함께 안내합니다.

## 1. 프로젝트 개요

**Krobi**는 Tauri 2 + React 19 + TypeScript로 만든 **macOS 데스크톱
다마고치(가상 펫)** 앱입니다. 투명·프레임리스 창에 픽셀아트 펫 한 마리(이상)가
떠 있고, 사용자가 평소 컴퓨터로 무엇을 하는지(IDE, 브라우저, 게임 등)에 따라
펫이 성장·진화합니다.

- 프론트엔드: React 19 + TypeScript + Vite, Tailwind v4
- 셸/백엔드: Tauri 2 (Rust)
- 저장소: `@tauri-apps/plugin-store` (`krobi_data.json`)
- 에셋 제작: Python 스크립트(`tools/`) + Claude Code 스킬(`.claude/skills/add-pet`)
- 테스트: Vitest(TS), unittest(Python)

실행 방법(`CLAUDE.md` 참고): `npm run tauri dev`를 **백그라운드**로 실행.
Vite가 `http://localhost:1420`에서 떠 있고 Rust 셸이 함께 빌드/구동됩니다.

## 2. 디렉터리 구조

```
zagoomi/
├─ src/                          # React 프론트엔드
│  ├─ App.tsx                    # 최상위 컴포넌트 — 로드/저장/틱/진화 흐름의 중심
│  ├─ pet/                       # 펫 도메인 로직 (순수 함수 + 훅 위주)
│  │  ├─ types.ts                # PetData, SpeciesDef, AppData 등 핵심 타입
│  │  ├─ appData.ts               # AppData(멀티펫) 영속 스키마 + 마이그레이션
│  │  ├─ appDataOps.ts             # AppData 위에서 동작하는 순수 연산(tick/evolve/reset/slot)
│  │  ├─ appCategories.ts         # 활성 앱 이름/bundleId → 성향(tendency) 매핑
│  │  ├─ petState.ts              # 단일 펫의 진화 판정(canEvolve/applyEvolution 등)
│  │  ├─ petForms.ts               # Vite glob으로 manifest.json/sheet.png 동적 임포트
│  │  ├─ speciesRegistry.ts        # 모든 species.json을 모아 만든 종 레지스트리
│  │  ├─ animation.ts              # baseAnimation/advanceFrame/cellPosition 등 애니 상태 머신
│  │  ├─ usePetAnimation.ts        # 프레임 재생 훅
│  │  ├─ frameUrls.ts / sheetImage.ts  # 스프라이트 시트 → 셀 좌표 변환
│  │  ├─ contentBounds.ts          # 캔버스 픽셀 분석으로 불투명 영역 측정(클리핑 방지)
│  │  ├─ dragMath.ts / useWindowDrag.ts  # 클릭 vs 드래그 판정 + 창 이동
│  │  ├─ useActiveAppTracker.ts    # Rust 커맨드를 주기적으로 호출해 활성 앱 추적
│  │  ├─ formAppearance.ts         # 진화 폼별 표시 스케일/틴트(실제 아트 없을 때 placeholder)
│  │  └─ Pet.tsx                   # 펫 렌더링 컴포넌트
│  ├─ ui/                        # 상태패널/리사이즈 오버레이/진화 이펙트 등 UI 컴포넌트
│  └─ assets/pets/                # 펫 에셋 데이터(아래 §5 참고)
├─ src-tauri/                    # Rust(Tauri) 셸
│  ├─ src/lib.rs                  # 커스텀 커맨드(get_frontmost_app/evolve_grow/evolve_restore)
│  ├─ src/main.rs                 # 엔트리포인트
│  ├─ tauri.conf.json             # 창 설정(투명/항상위/장식없음 등)
│  └─ capabilities/default.json   # Tauri v2 권한 설정
├─ tools/                        # 에셋 제작 파이프라인(Python)
│  ├─ gen_image.py                # 프롬프트 → 이미지 생성 호출(OAuth/API 백엔드)
│  ├─ extract_sprites.py          # 스프라이트 시트 → 개별 프레임 추출/정리
│  ├─ pack_sheet.py               # 개별 프레임 → 1장의 sheet.png + 인덱스 매니페스트
│  ├─ build_form.py               # extract+pack을 한 번에(폼 빌더, 표준 경로)
│  └─ make_anim_preview.py        # 재생 미리보기 HTML 생성(수동 QA용)
├─ tests/                        # Python 쪽 테스트(test_gen_image.py)
├─ docs/superpowers/              # 설계 문서(spec) / 구현 계획(plan) 아카이브
│  ├─ specs/                      # "왜·무엇을" 설계 문서
│  └─ plans/                      # "어떻게" 구현 계획(단계별 작업 로그, 분량 큼)
├─ .claude/skills/add-pet/        # 신규 펫 추가용 Claude Code 스킬
├─ public/, .vscode/              # Vite 정적 자산, 에디터 설정
└─ devdocs.md                     # 이 문서
```

## 3. 동작 방식

### 3.1 렌더링 파이프라인

- 앱 시작 시 `@tauri-apps/plugin-store`에서 `krobi_data.json`을 읽어 펫 데이터를
  복원합니다(`App.tsx`).
- 펫의 외형은 `petForms.ts`가 Vite의 glob import로
  `src/assets/pets/<species>/<form>/{manifest.json,sheet.png}`를 모아 둔
  테이블에서 가져옵니다.
  - 실제 아트가 있는 폼이면 manifest + sheet.png를 그대로 사용.
  - 아직 아트가 없는 진화 폼이면 `formAppearance.ts`가 stage1 스프라이트를
    재사용하면서 색조(tint)/스케일만 바꿔 placeholder로 보여줍니다.
- `Pet.tsx`는 `<canvas>`에 sheet.png를 그리고, 현재 애니메이션 프레임에 해당하는
  격자 셀만 잘라내어 표시합니다(`image-rendering: pixelated`로 픽셀 또렷함 유지).
- 창 크기는 사용자가 저장한 크기가 있으면 그것을 쓰고, 없으면
  `contentBounds.ts`가 스프라이트의 불투명 픽셀 합집합 경계를 계산해 머리/끝이
  잘리지 않는 크기로 자동 맞춤합니다.

### 3.2 애니메이션 상태 머신 (`animation.ts`, `usePetAnimation.ts`)

- 기본 애니메이션은 포만감(satiety)으로 결정: `satiety < 30 → "sad"`, 아니면
  `"idle"`.
- `eat`/`happy`는 1회성(one-shot) 애니메이션으로, 끝나면 `then: "idle"`로 정의된
  다음 애니메이션(보통 기본 상태 재계산)으로 돌아갑니다.
- 각 애니메이션은 `manifest.json`의 `frames`(셀 인덱스 배열) + `fps` + `loop`로
  정의되고, `usePetAnimation`이 `setInterval`로 프레임을 진행시킵니다.

### 3.3 입력 처리 — 클릭/드래그/우클릭 (`dragMath.ts`, `useWindowDrag.ts`)

- 좌클릭 다운 시 시작점을 기록하고, 이동 거리가 임계값(4px, 유클리드 거리)을
  넘으면 그 순간 `getCurrentWindow().startDragging()`을 1회 호출해 OS 네이티브
  드래그로 전환합니다.
- 임계값을 넘기지 않고 마우스를 떼면 "클릭"으로 간주해 `happy` 1회 재생을
  트리거합니다. 즉 하나의 좌클릭 핸들러가 임계값으로 클릭/드래그 두 동작을
  분기합니다.
- 우클릭은 OS 네이티브 컨텍스트 메뉴를 열어 밥주기 / 크기 조절 / 펫상태 /
  진화하기 등의 항목을 제공합니다(기능별로 `petState.ts`/`appDataOps.ts`의
  연산을 호출).

### 3.4 진화 시스템 (`petState.ts`, `species.json`)

- 펫은 **EXP 게이지 1개**(시간에 따라 자동 증가)와 **성향(tendency) 게이지
  3개**(`maker`/`sage`/`wild`, 활성 앱 감지로 증가)를 가집니다.
- 진화 가능 여부: 현재 폼의 `expToEvolve`가 존재하고 `exp >= expToEvolve`이면
  가능. `stage3`은 `expToEvolve`가 없어 진화가 막혀 있습니다(최종 단계).
- 다음 폼 결정:
  - `stage1`에서는 그 시점의 **지배적 성향**(세 게이지 중 최댓값, 동률이면
    `maker`)으로 `stage2-<branch>`를 선택.
  - `stage2-<branch>`에서는 같은 분기의 `stage3-<branch>`로 직행.
- 진화 적용 시 `form`을 바꾸고 `exp`를 0으로 리셋합니다. 성향 게이지는 리셋되지
  않아 stage3까지 같은 분기를 유지합니다.
- 한 종(species)은 `stage1 → stage2-{maker,sage,wild} → stage3-{maker,sage,wild}`
  = 7개 폼을 갖는 트리이며, 각 폼은 idle/eat/happy/sad 8프레임씩 32프레임의
  표준 애니메이션 세트를 가집니다.

### 3.5 멀티펫 데이터 모델 (`appData.ts`, `appDataOps.ts`)

최근 커밋들(`feat(pet): add multi-species AppData shape and migration` 등)에서
도입된 구조로, 기존의 "펫 1마리 하드코딩" 모델을 다중 종 보유/표시 모델로
확장합니다.

- `AppData = { pets: Record<speciesId, SpeciesProgress>, slots: SlotState[] }`
- `SpeciesProgress = { unlockedForms: FormKey[], instance: PetData }` —
  `unlockedForms`는 그 종이 한 번이라도 도달한 폼의 영구 기록(리셋해도 지워지지
  않음), `instance`는 현재 진행 중인 성장 상태.
- `SlotState = { speciesId, displayForm }` — 창에 실제로 표시되는 펫과 그
  표시 폼(표시용일 뿐, 진행 상태에는 영향 없음).
- 핵심 연산(모두 부수효과 없는 순수 함수, 호출자가 결과를 저장):
  `applyTickAll`(슬롯에 있는 종만 틱 진행), `evolveSpecies`, `resetSpecies`
  (unlockedForms는 보존), `acquireSpecies`(신규 종 획득), `addSlot`/`hideSlot`
  (슬롯 최소 1개 유지), `setDisplayForm`.
- 마이그레이션: 옛 저장 형식(`{ pet: PetData }`, 암묵적으로 krombi 1마리)을
  감지해 `pets`/`slots` 구조로 1회 변환합니다.

### 3.6 활성 앱 추적 (`useActiveAppTracker.ts`, `appCategories.ts`, `lib.rs`)

- 프론트엔드가 일정 주기(기본 30초)로 Rust 커맨드 `get_frontmost_app()`을
  호출합니다.
- Rust 쪽은 macOS의 `NSWorkspace.frontmostApplication()`으로 앱 이름과
  bundle id만 읽습니다(창 제목/내용은 읽지 않으므로 손쉬운 접근 권한 불필요).
  macOS 외 플랫폼에서는 `None`을 반환합니다(범위 밖, 문서화만 되어 있음).
- `appCategories.ts`의 `classifyApp()`이 bundleId 우선, 그다음 앱 이름
  부분일치로 성향(maker/sage/wild)에 매핑합니다. 매핑되지 않은 앱은
  `unknownApps` 카운터에 누적되어 추후 매핑 테이블 확장에 참고합니다.

### 3.7 Rust/Tauri 셸 (`src-tauri/src/lib.rs`)

커스텀 커맨드 3종을 `invoke_handler`에 등록:

- `get_frontmost_app()` — 위 §3.6.
- `evolve_grow(pad)` — 진화 연출 중 창을 일시적으로 확장하고 원래 위치/크기를
  반환(복원용).
- `evolve_restore(x, y, w, h)` — 진화 연출이 끝나면 원래 창 위치/크기로 복원.

창 설정(`tauri.conf.json`): 투명 배경, 장식 없음(frameless), 항상 위
(alwaysOnTop), macOS Private API 활성화(NSWorkspace 접근에 필요),
`set_shadow(false)`로 OS 기본 창 그림자 제거.

### 3.8 영속성 / 틱 루프

- `krobi_data.json`에 펫 데이터(+ 저장된 창 크기)를 저장합니다.
- 60초마다 틱이 돌아 포만감을 감소시키고 EXP를 증가시킵니다.
- 앱을 꺼두었다가 다시 켰을 때는 `last_updated`와 현재 시각의 차이를 분으로
  환산해 그만큼의 틱을 한꺼번에 적용합니다(오프라인 보정).

## 4. 에셋 제작 파이프라인 (`tools/`, Python)

신규 펫(종)을 추가하는 전체 흐름은 다음 순서로 진행됩니다. 보통은 사람이 직접
스크립트를 돌리지 않고, `.claude/skills/add-pet` 스킬이 이 단계들을 자동으로
오케스트레이션합니다.

1. **`gen_image.py`** — 텍스트 프롬프트 파일을 읽어 이미지 생성 API를 호출하고
   PNG를 `_incoming/`에 저장. OAuth 백엔드(기본, `chatgpt-imagegen`)와 API
   백엔드(OpenAI SDK, `--ref` 레퍼런스 이미지 지원) 두 가지를 추상화.
2. **`extract_sprites.py`** — 매직 핑크(`#ff00ff`) 배경을 제거하고, 빈 여백
   기준으로 행/열 격자를 자동 검출해 개별 프레임 PNG로 잘라낸 뒤, 공통 배율 +
   바닥 정렬로 정규화하고 팔레트를 32색으로 정리.
3. **`pack_sheet.py`** — 개별 프레임들을 8열 그리드의 `sheet.png` 한 장으로
   합치고, manifest의 `frames`를 파일명 배열에서 셀 인덱스 배열로 재작성.
4. **`build_form.py`** — 위 2~3단계를 한 명령으로 묶은 원스텝 빌더(표준 경로).
   `--no-pack`으로 프리뷰까지만 멈춰 검수한 뒤 재실행해 확정 가능.
5. **`make_anim_preview.py`** — 추출된 프레임으로 재생되는 미리보기 HTML을
   생성해 수동 육안 검수에 사용(빌드 산출물 아님).

## 5. 펫 에셋 데이터 구조 (`src/assets/pets/`)

```
src/assets/pets/
  catalog.json          # 전체 종 도감 — 컨셉/모티프/색 중복 방지 + 자동 append
  pet_design.md         # 스타일 규칙(LOCKED, 단일 진실원) — 모든 프롬프트에 그대로 주입
  style_ref_roster.png  # 시각 스타일 기준 이미지(프롬프트에는 첨부하지 않음)
  <speciesId>/
    species.json        # 진화 트리: branches(분기 라벨/성향) + forms(폼별 frameSize/from/branch/expToEvolve)
    <formKey>/           # stage1, stage2-maker, stage2-sage, stage2-wild, stage3-maker, ...
      manifest.json       # id, frameSize, displayScale, sheet, columns, animations{idle/eat/happy/sad}
      sheet.png            # 4행×8열 스프라이트 그리드(32프레임)
      prompt.md             # 이 폼을 생성한 전체 프롬프트(영문, gen_image.py 입력으로도 재사용)
```

현재 카탈로그에는 `krombi`, `mochi` 두 종이 있으며, 각각 stage1 + 3개 분기의
stage2/stage3 = 7폼 구조를 갖추고 있습니다.

## 6. 테스트

| 파일 | 검증 대상 |
|---|---|
| `src/pet/animation.test.ts` | baseAnimation 임계값, advanceFrame 루프/종료, cellPosition 격자 계산 |
| `src/pet/petState.test.ts` | 마이그레이션, applyTick, dominantTendency, canEvolve, resolveNextForm, applyEvolution |
| `src/pet/appData.test.ts` | unlockChain, migrateAppData(레거시/신규/이미 마이그레이션됨) |
| `src/pet/appDataOps.test.ts` | applyTickAll, evolveSpecies, resetSpecies, acquireSpecies, addSlot, hideSlot, setDisplayForm |
| `src/pet/appCategories.test.ts` | classifyApp(bundleId/이름/매핑 안 됨) |
| `src/pet/contentBounds.test.ts` | 불투명 경계 박스 계산, 창 크기 자동 맞춤 |
| `src/pet/dragMath.test.ts` | 클릭/드래그 판정 임계값 |
| `src/pet/formAppearance.test.ts` | 진화 폼별 표시 스케일/틴트 |
| `src/pet/petData.test.ts` | catalog.json/species.json 구조 검증 |
| `src/pet/speciesRegistry.test.ts` | 종 레지스트리 조회 |
| `src/pet/frameUrls.test.ts` | 에셋 임포트 + 매니페스트 스키마 검증 |
| `tests/test_gen_image.py` | gen_image.py의 인자 파싱, generate() 분기, 프롬프트 펜스 제거, 출력 디렉터리 생성 |

실행: `npm run test`(Vitest) / Python은 `tests/` 하위에서 `python -m unittest`.

## 7. 문서 목록 (원문 ↔ 한국어 번역)

### 7.1 설계 문서 (`docs/superpowers/specs/`)

| 원문 | 한국어 |
|---|---|
| [`2026-06-16-krobi-interaction-overhaul-design.md`](docs/superpowers/specs/2026-06-16-krobi-interaction-overhaul-design.md) | 원문 자체가 한국어로 작성됨(번역 불필요) |
| [`2026-06-16-krobi-pet-art-pipeline-design.md`](docs/superpowers/specs/2026-06-16-krobi-pet-art-pipeline-design.md) | 원문 자체가 한국어로 작성됨(번역 불필요) |
| [`2026-06-16-krobi-pet-evolution-pipeline-design.md`](docs/superpowers/specs/2026-06-16-krobi-pet-evolution-pipeline-design.md) | 원문 자체가 한국어로 작성됨(번역 불필요) |
| [`2026-06-16-pet-status-and-evolution-design.md`](docs/superpowers/specs/2026-06-16-pet-status-and-evolution-design.md) | [`kr-2026-06-16-pet-status-and-evolution-design.md`](docs/superpowers/specs/kr-2026-06-16-pet-status-and-evolution-design.md) |
| [`2026-06-17-cli-image-generation-design.md`](docs/superpowers/specs/2026-06-17-cli-image-generation-design.md) | [`kr-2026-06-17-cli-image-generation-design.md`](docs/superpowers/specs/kr-2026-06-17-cli-image-generation-design.md) |
| [`2026-06-17-multi-pet-data-model-design.md`](docs/superpowers/specs/2026-06-17-multi-pet-data-model-design.md) | [`kr-2026-06-17-multi-pet-data-model-design.md`](docs/superpowers/specs/kr-2026-06-17-multi-pet-data-model-design.md) |

### 7.2 구현 계획 (`docs/superpowers/plans/`)

단계별 작업 로그(평균 700줄 이상, 총 ~4,850줄)로 분량이 매우 커서 이번
번역 범위에서는 제외했습니다. 필요 시 원문을 직접 참고하세요.

- [`2026-06-16-krobi-interaction-overhaul.md`](docs/superpowers/plans/2026-06-16-krobi-interaction-overhaul.md)
- [`2026-06-16-krobi-pet-art-animation.md`](docs/superpowers/plans/2026-06-16-krobi-pet-art-animation.md)
- [`2026-06-16-krobi-pet-evolution-pipeline.md`](docs/superpowers/plans/2026-06-16-krobi-pet-evolution-pipeline.md)
- [`2026-06-16-pet-status-and-evolution.md`](docs/superpowers/plans/2026-06-16-pet-status-and-evolution.md)
- [`2026-06-17-cli-image-generation.md`](docs/superpowers/plans/2026-06-17-cli-image-generation.md)
- [`2026-06-17-multi-pet-data-model.md`](docs/superpowers/plans/2026-06-17-multi-pet-data-model.md)

### 7.3 `add-pet` 스킬 (`.claude/skills/add-pet/`)

| 원문 | 한국어 |
|---|---|
| [`SKILL.md`](.claude/skills/add-pet/SKILL.md) | [`kr-SKILL.md`](.claude/skills/add-pet/kr-SKILL.md) |
| [`references/animation-prompts.md`](.claude/skills/add-pet/references/animation-prompts.md) | [`references/kr-animation-prompts.md`](.claude/skills/add-pet/references/kr-animation-prompts.md) |
| [`references/templates.md`](.claude/skills/add-pet/references/templates.md) | [`references/kr-templates.md`](.claude/skills/add-pet/references/kr-templates.md) |
| [`references/motion-by-form/blob.md`](.claude/skills/add-pet/references/motion-by-form/blob.md) | [`references/motion-by-form/kr-blob.md`](.claude/skills/add-pet/references/motion-by-form/kr-blob.md) |
| [`references/motion-by-form/humanoid.md`](.claude/skills/add-pet/references/motion-by-form/humanoid.md) | [`references/motion-by-form/kr-humanoid.md`](.claude/skills/add-pet/references/motion-by-form/kr-humanoid.md) |
| [`references/motion-by-form/machine.md`](.claude/skills/add-pet/references/motion-by-form/machine.md) | [`references/motion-by-form/kr-machine.md`](.claude/skills/add-pet/references/motion-by-form/kr-machine.md) |
| [`references/motion-by-form/quadruped.md`](.claude/skills/add-pet/references/motion-by-form/quadruped.md) | [`references/motion-by-form/kr-quadruped.md`](.claude/skills/add-pet/references/motion-by-form/kr-quadruped.md) |
| [`references/motion-by-form/winged.md`](.claude/skills/add-pet/references/motion-by-form/winged.md) | [`references/motion-by-form/kr-winged.md`](.claude/skills/add-pet/references/motion-by-form/kr-winged.md) |

### 7.4 에셋 스타일 규칙

| 원문 | 한국어 |
|---|---|
| [`src/assets/pets/pet_design.md`](src/assets/pets/pet_design.md) | [`src/assets/pets/kr-pet_design.md`](src/assets/pets/kr-pet_design.md) |

> **번역 원칙:** 이미지 생성 모델에 그대로 주입되는 영어 프롬프트 블록(코드
> 펜스 안의 내용)은 번역하지 않고 원문 그대로 유지했습니다. 번역은 그
> 블록들을 둘러싼 설명 문장에만 적용했습니다 — 실제 프롬프트는 항상 영어
> 원문이 기준입니다(`CLAUDE.md`의 "persisted project documents는 영어로
> 작성" 원칙과도 일치).

## 8. 참고 — 코드 내 핵심 상수/위치

| 항목 | 위치 |
|---|---|
| 저장 파일 키 | `App.tsx` (`STORE_FILE = "krobi_data.json"`) |
| 틱 주기 | `App.tsx` (`TICK_MS = 60000`) |
| 포만감 sad 임계값 | `animation.ts` (`LOW_THRESHOLD = 30`) |
| 클릭/드래그 판정 임계값 | `useWindowDrag.ts` (4px) |
| 진화 연출 타이밍 | `App.tsx` (charge 1350ms, reveal 1650ms 등) |
| 진화 시 창 확장 여백 | `App.tsx` (`EVO_PAD = 90`) |
| 활성 앱 폴링 주기 | `App.tsx` (`APP_POLL_MS`) |
| 성향 증가량 | `App.tsx` (`TENDENCY_GAIN = 10`) |
| Rust 커스텀 커맨드 | `src-tauri/src/lib.rs` (`get_frontmost_app`, `evolve_grow`, `evolve_restore`) |
| 앱→성향 매핑 테이블 | `src/pet/appCategories.ts` |
| krombi 진화 임계값 | `src/assets/pets/krombi/species.json` (stage1: 100, stage2: 300) |
