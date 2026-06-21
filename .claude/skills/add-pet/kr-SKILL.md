---
name: add-pet (한국어 번역)
description: 원문 SKILL.md의 한국어 번역본. 실제 스킬 동작은 원문(`SKILL.md`)을 기준으로 한다. 이 파일은 인수인계/이해를 위한 참고용이며 Claude Code가 실행하는 스킬 정의가 아니다.
---

> 원문: [`SKILL.md`](./SKILL.md)
> **주의:** 이 한국어 번역본은 읽기 전용 참고 문서다. 스킬은 실제로 영어 원문
> `SKILL.md`를 로드해 실행하므로, 동작을 바꾸려면 원문을 수정해야 한다.

# add-pet — Krobi에 3단계 진화 몬스터 추가하기

이 스킬은 "새 몬스터 추가"를 반복 가능한 파이프라인으로 만든다:
**인터뷰 → 카탈로그 중복 검사 → 스타일 고정 프롬프트 생성 → 사용자가 Nano
Banana로 아트 제작 → 추출 → 한 장의 시트로 패킹 → 형태별 폴더 + species.json +
카탈로그 엔트리 작성.**

이미지 모델(Nano Banana)은 *대략적인 레이아웃과 내용*만 담당한다. 파이썬
추출기가 *정확한 크기, 베이스라인 정렬, 팔레트 정리*를 강제한다. 스타일
일관성은 (a) `src/assets/pets/pet_design.md`의 고정 규칙을 항상 주입하는
것과, (b) 레퍼런스 이미지(스타일 형제 또는 이전 진화 단계)를 첨부하는 것에서
나온다.

## 참고 문서

- 애니메이션 프롬프트 블록(INVARIANTS + MOTION): `references/animation-prompts.md`
  (한국어 번역: `references/kr-animation-prompts.md`)
- 파일 템플릿(manifest / species.json / catalog.json): `references/templates.md`
  (한국어 번역: `references/kr-templates.md`)

## 진화 모델 (종마다 7개 형태)

```
stage1 (유년기, 분기 없음)
  ├─ stage2-<A> ─→ stage3-<A>
  ├─ stage2-<B> ─→ stage3-<B>
  └─ stage2-<C> ─→ stage3-<C>
```

- 한 형태 = 표준 4종 애니메이션 세트(idle 8 / eat 8 / happy 8 / sad 8 = 32프레임).
  모든 종의 모든 형태가 이 표준을 따른다.
- 세 분기는 **사용자 성향에 고정**되어 있다: `maker`(생산·창작), `sage`(탐구·학습),
  `wild`(유희·감상). 자유 스타일 풀에서 고르는 것이 아니다.
- **정체성 변형 규칙:** 각 분기의 stage2/3은 stage1 정체성의 변형이어야 한다
  (같은 재질/속성/실루엣 계보), 분기 방향으로 특화: `maker`는
  벼리고/만들고/형상화하고, `sage`는 밝히고/정제하고/알며, `wild`는
  거칠고/맹렬하게 달린다. 장르 전환 없음(용암 슬라임이 절대 기계가 되지 않음).
  예시(krombi): maker → 마그마 대장장이→용암 골렘, sage → 도깨비불→지혜의
  등불 정령, wild → 불꽃 야수→화염 정령.
- **단계별 변화 강도:** 두 번의 진화는 동일한 강도의 단계가 아니다.
  - **stage2 = 보통(moderate)** — 여전히 명확히 stage1의 몸체이되, 장식/부속이
    추가되고 분기의 시그니처 아이템이 더해짐(예: 블롭이 짤막한 팔 + 망치를
    얻음). 점진적.
  - **stage3 = 극적(dramatic)** — 절정의 최종 형태: 실질적으로 변형되고, 더
    크고, 더 위압적인 실루엣에 새로운 시그니처 구조가 더해짐(단순히 stage2를
    확대한 것이 아님), 동시에 종의 핵심 정체성은 엄격히 유지한다 — 같은
    속성/재질, **같은 팔레트**, 분기의 시그니처 아이템. 여기서는 실루엣 변화를
    강하게 밀어붙인다; 장르 전환 금지와 정체성/팔레트 고정만이 제약이다.
- 7개 형태를 전부 만드는 것이 본 작업의 전체 범위다; 한 번의 플레이에서는
  stage1 → stage2 하나 → stage3 하나만 보인다.

## 범위

- **범위 내:** `src/assets/pets/<species>/` 아래 종별 폴더 구조 생성 — 형태
  폴더(각각 `sheet.png` + manifest.json 1개), `species.json`(진화 트리),
  `catalog.json` 엔트리.
- **범위 밖:** 어떤 분기에 도달할지를 결정하는 업무 추적 런타임, 진화 전환
  FX, 앱의 멀티폼 런타임 로더. species.json의 진화는 형태당
  `expToEvolve`(EXP 임계값)로 표현되며, 첫 진화 시점의 지배적 성향에서 분기가
  결정된다; 실 런타임이 이를 구동한다.

## 사전 준비물

- **원스텝 빌더: `tools/build_form.py`**(추출 → 초안 매니페스트 → 패킹을 한
  명령으로; Step 4/6/7의 표준 경로). Step 5 게이트를 위해 프리뷰까지만
  멈추려면 `--no-pack`을 넘기고, 확정할 때 그 옵션 없이 다시 실행한다.
- 추출기: `tools/extract_sprites.py`(프레임 분할만 담당 — 빌더가 내부에서
  호출).
- 시트 패커: `tools/pack_sheet.py`(개별 프레임 PNG를 하나의 `sheet.png`로
  합치고, 매니페스트를 셀 인덱스 + `sheet`/`columns`로 재작성 — 빌더가 내부에서
  호출).
- 파이썬 환경: `tools/venv`(Pillow + numpy). 없으면:
  `python3 -m venv tools/venv && tools/venv/bin/pip install Pillow numpy`.
- 고정된 스타일 규칙: `src/assets/pets/pet_design.md`(항상 주입됨).
- 시각적 스타일 기준: `src/assets/pets/style_ref_roster.png`(HD-2D 로스터).
  목표 스타일을 눈으로 가늠하는 용도로만 쓰고, 프롬프트에 **첨부하지 말 것**
  (인간형이라 생성물이 사람 쪽으로 편향됨 — 진화 연속성 규칙과 충돌).
- 카탈로그: `src/assets/pets/catalog.json`(인터뷰 전에 읽고, 끝나면 append).

## 워크플로우

### Step 1 — 카탈로그를 읽고 인터뷰 진행

먼저 `src/assets/pets/catalog.json`을 `Read`한다. 그런 다음 사용자에게
(메시지 1~2개로 묶어서) 묻는다:

1. **species id** — kebab-case 슬러그 → `src/assets/pets/<species>/`.
2. **표시 이름** — 인게임에 표시되는 이름.
3. **archetype** — 기본 신체 계열(slime / beast / dragon / …).
4. **concept** — stage1(유년기)의 형태/색/모티프를 한두 문장으로.
5. **분기 테마(maker / sage / wild)** — stage1 컨셉이 정해진 뒤, **당신이**
   고정된 세 성향에 맞춰 진화 테마 3개를 제안한다(`maker` 생산·창작 / `sage`
   탐구·학습 / `wild` 유희·감상), 각각 stage1 정체성의 변형이며(정체성 변형
   규칙 참고), 사용자가 추가로 준 컨셉을 반영한다. 카탈로그 + 프롬프트
   생성 전에 사용자가 확인/조정한다.
6. **스타일 레퍼런스** — 일관성을 위한 기존 프레임. 기본값: 기준 종의
   `stage1`에서 가져온 프레임(예: `src/assets/pets/krombi/stage1/`).

**중복 검사:** 새 concept/모티프/색/archetype을 catalog.json의 모든 엔트리와
비교한다. 겹치면 사용자에게 알리고 차별화를 요청한 뒤 계속한다.

### Step 2 — 형태 생성 순서 결정

다음 순서로 형태를 제작한다(stage2/3 형태는 레퍼런스로 첨부하기 위해 부모
형태가 먼저 완성돼 있어야 함):

```
stage1 → stage2-<A> → stage2-<B> → stage2-<C> → stage3-<A> → stage3-<B> → stage3-<C>
```

여러 세션에 걸쳐 점진적으로 진행해도 무방하다; stage1만 완성한 상태도 유효한
체크포인트다.

### Step 3 — 현재 형태의 프롬프트 생성

`src/assets/pets/pet_design.md`를 `Read`하고 그대로(verbatim) 주입한다.
**4행 × 8열 시트**(idle / eat / happy / sad) 전체를 한 이미지로 생성하는
바로 붙여넣기 가능한 프롬프트 1개를 출력한다 =
**Sheet layout 블록 + pet_design.md §1 Style Bible + Reference 라인 + §4
Sheet discipline(모두 그대로) + 네 행 블록(idle, eat, 신체 형태에 맞는 happy,
sad) + 마지막의 `**Never** include` 라인**(블록은
`references/animation-prompts.md`에 있음), Style Bible의 `**Creature**`
라인에 해당 형태의 concept를 대입한다.

**단계별 `**Creature**` 라인 작성법**(여기서 단계별 변화 강도를 강제한다):
- **stage2** — stage1의 몸체를 명시적으로 설명한 뒤, 분기의 장식/부속 +
  시그니처 아이템을 추가한다. stage1이 조금 자란 모습으로 알아볼 수 있게
  유지한다.
- **stage3** — 극적인 최종 형태를 설명한다: 더 크고, 변형되고, 더 위압적인
  실루엣에 새로운 시그니처 구조(실루엣 변화를 강하게 밀어붙인다). "stage2보다
  조금 큰 버전"이라고 쓰지 말 것.
- **팔레트 고정(모든 진화 단계마다):** 이미지 모델은 첨부된 레퍼런스의 색을
  글보다 더 잘 따르지만 여전히 드리프트가 생기므로 — `**Creature**` 라인에
  종의 정확한 팔레트를 하드 제약으로 다시 명시하고, 피해야 할 잘못된 방향의
  색도 이름으로 지정한다(예: 용암 크리처라면 "뜨거운 적벽돌색/잉걸불색 용암
  몸체와 목탄-현무암 외피 — 녹색, 이끼색, 황갈색, 회색 돌은 절대 아님"). 극적인
  stage3 변화는 항상 실루엣/구조에서 일어나고, 속성이나 팔레트에서는 절대
  일어나지 않는다.
- **시그니처 아이템:** 분기에 대표 아이템이 있다면(maker의 망치 등), 모든
  프레임에서 MANDATORY로 표시해 재생성 시 빠지지 않게 한다. 아이템이 처음
  등장하는 부분 근처에서 한 번만 언급하지 말고, 빠질 위험이 가장 큰 행에 대해
  "모든 프레임에 등장하며 절대 누락/떨어짐/가려짐 없음" 요구를 명시적으로
  반복한다. eat 행은 얼굴에 착용하는 아이템(안경, 마스크, 헤드웨어)에 가장
  위험하다: 입/볼 움직임과 씹는 동안의 머리 기울임 때문에 모델이 잊어버리기
  쉽다 — `**Creature**` 라인에 그 아이템이 "8개 eat 프레임 내내, 입이
  열리고/씹고/머리가 안팎으로 기울어도 그대로 유지된다"고 이름을 명시해
  지정한다 — 아래의 limb lock과 같은 패턴을, 팔다리 대신 얼굴에 적용한 것.
- **시그니처 아이템 + 팔다리 고정(가짜 추가 팔다리 방지):** 아이템을 들고
  있어야 하는데 해당 행의 모션이 "팔을 들어 올림" / "자유로운 제스처" / 음식을
  다루는 손을 요구하면, 모델은 아이템을 든 손을 가만히 두기보다 팔을 하나 더
  만들어내는 경우가 많다. 이를 막기 위해 `**Creature**` 라인에 해부학을
  명시적으로 고정한다: 정확한 팔다리 수(예: "정확히 팔 두 개, 그 이상은 절대
  없음")를 명시하고, 어떤 팔다리가 아이템을 영구히 들고 있는지(예: "오른팔은
  항상 낮고 가만히 망치를 쥐고, 절대 들어 올리거나 놓지 않는다"), 어떤 팔다리가
  움직임/제스처/다른 아이템을 들 수 있는 유일한 자유 팔다리인지(예: "왼팔만
  자유로운 팔다리")를 명시한다. 그런 다음 자유 제스처나 양손 포즈를 유도할 수
  있는 모든 행 블록(idle/eat/happy/sad)에서 아이템을 든 팔다리의 고정된 역할을
  반복하고, 양손이 필요한 행(예: 먹기)에서는 (자유로운) 다른 팔다리가 혼자
  처리하며 절대 세 번째 팔다리가 아니라는 것을 명시적으로 언급한다.
- 일부 모델(예: Gemini)은 모서리에 로고/워터마크를 찍는다; 마지막의
  `**Never** include` 라인이 이미 `logos, watermarks, signatures`를 금지한다.
  크리처 실루엣 바깥의 모서리 마크는 보통 프레임별 콘텐츠 크롭으로 어차피
  제거된다.

**happy는 신체 형태별로 다르다** — 고정된 점프 하나만 쓰지 말 것(기계가
슬라임처럼 점프하면 안 됨). 형태의 archetype/분기를 신체 형태 파일에
매핑하고, 그 파일만 `Read`해서 Row 3로 INVARIANTS + MOTION을 주입한다(아래
표의 `--anchor`는 단일 스트립 폴백에만 적용되며, Step 4의 전체 시트 빌더는
`preserve`를 사용):

| archetype / 분기 | `motion-by-form/` 파일 | `--anchor` |
|---|---|---|
| slime, ooze, morph, spirit, blob | `blob.md` | preserve |
| beast, ground dragon, quadruped | `quadruped.md` | preserve |
| humanoid, human, demon | `humanoid.md` | bottom |
| flying dragon, angel, winged | `winged.md` | preserve |
| machine, golem | `machine.md` | bottom |

형태별 레퍼런스 이미지:
- **stage1:** 선택된 스타일 레퍼런스(기본값: 기준 종 stage1의 프레임).
- **stage2-X:** 해당 종의 `stage1/idle_0.png`.
- **stage3-X:** 해당 종의 `stage2-X/idle_0.png`.

**프롬프트를 저장한다.** `src/assets/pets/<species>/<form>/prompt.md`에
단일 전체 시트 프롬프트(Sheet layout 블록 + `**Creature**` 라인이 채워진
전체 Style Bible + Reference 라인 + §4 Sheet discipline 블록 + 네 행 블록 +
마지막 `**Never** include` 라인)를 코드 펜스 하나에 담아 작성한다. 이
파일에는 워크플로우 설명을 넣지 않는다. **영어로 작성한다.** 이 파일은 생성기
입력으로도 그대로 쓰인다 — `tools/gen_image.py`가 펜스를 자동으로 벗겨내므로
별도의 평문 사본을 유지할 필요가 없다.

**Step 5 게이트 실패 후 프롬프트를 수정하는 경우**(예: 간격이나 시그니처
아이템 문제 수정), `prompt.md`를 직접 수정한다 — 사람과 `gen_image.py` 모두가
읽는 단일 진실원이다. 별도의 스크래치 사본을 만들지 말 것.

**승인 게이트:** 사용자에게 전체 프롬프트(`prompt.md`와 동일 내용)와 아래의
계획된 명령을 보여준다. 사용자가 승인하거나 수정을 요청할 때까지 기다린다.
승인 전에는 명령을 실행하지 않는다. 승인되면 Step 3(생성)부터 Step 7
(species.json/catalog.json)까지를 추가 수동 핸드오프 없이 직접 수행한다 —
Step 5 게이트가 반복적으로 실패하거나 사용자 입력이 필요할 만큼 모호한 경우만
중간에 멈춘다.

```
tools/venv/bin/python tools/gen_image.py \
  src/assets/pets/<species>/<form>/prompt.md \
  --out src/assets/pets/_incoming/<species>_<form>_sheet.png \
  --ref <위 표의 형태별 레퍼런스 이미지 경로>
```

`tools/.env`(gitignore 대상)나 환경변수에 `OPENAI_API_KEY`가 설정되어 있어야
한다. stage1에는 (아직 선택된 레퍼런스 이미지가 없으므로) `--ref`를 생략한다.
직접 실행하고, PNG가 `_incoming/`에 나타나면 곧바로 Step 4로 진행한다.

### Step 4 — 형태 폴더 빌드(추출 → 매니페스트 → 패킹)

`tools/build_form.py`가 세 가지를 한 명령으로 처리한다: 32프레임을 추출하고,
초안 매니페스트(표준 idle/eat/happy/sad 세트)를 작성하고, `sheet.png` +
인덱스 매니페스트를 패킹한다. `--size`는 species.json의 해당 형태의
frameSize다(krombi 예시에서 stage1/2 = 64, stage3 = 96). 기본값은 전체 시트
그리드(`--rows 4 --cols 8`)와 `--anchor preserve`이며, `--out`에서
`id`를 `<species>/<form>`로 추론한다.

**권장(Step 5 게이트 유지):** 먼저 `--no-pack`으로 빌드해 프리뷰를 확인한
뒤, `--no-pack` 없이 다시 실행해 확정한다(재추출 + 재패킹):

```bash
# 1) 추출 + 초안 매니페스트 + 프리뷰(패킹 전 정지)
tools/venv/bin/python tools/build_form.py \
  src/assets/pets/_incoming/<species>_<form>_sheet.png \
  --out src/assets/pets/<species>/<form> --size <frameSize> --no-pack
# 2) 프리뷰가 Step 5를 통과하면:
tools/venv/bin/python tools/build_form.py \
  src/assets/pets/_incoming/<species>_<form>_sheet.png \
  --out src/assets/pets/<species>/<form> --size <frameSize>
```

패킹된 결과는 `sheet.png` + 인덱스 `manifest.json`이다(개별 프레임 PNG는
삭제됨) — 형태의 드롭인 에셋(`references/templates.md`의 패킹된 예시 참고).

**그리드 + preserve를 쓰는 이유(빌더의 기본값):** 그리드 모드
(`--rows`/`--cols`)는 각 행을 `cols-1`개의 가장 큰 간격에서만 분할하므로,
분리된 보조 FX(스파클, 불꽃, 번개, 얼음, 안개, 빛 발산)가 잘려 나가지 않고
해당 프레임에 그대로 합쳐진다. auto 모드는 그런 FX를 쪼개버릴 수 있다.
`--anchor preserve`는 happy 행의 공중 부양을 유지하면서 제자리 행에도
안전하다(0인 부양은 `bottom`처럼 동작). 게이트가 실패하면 `--tol`을
조정한다(남은 그림자를 없애려면 올리고, 가장자리가 깎이면 내림). 빌더는 내부에서
`extract_sprites.py`를 호출한 뒤 `pack_sheet.py`를 호출할 뿐이다; 이들을
직접 실행하는 것은 단일 스트립 폴백(한 행만 재생성 →
`extract_sprites.py … --rows 1 --cols 8`, 그다음 `pack_sheet.py`)에서만
한다.

### Step 5 — 검수(게이트)

(들어온 시트 옆에 작성된) `_preview.png`를 `Read`한다. 확인할 것: 올바른
프레임 수, **올바른 인과 순서**(역순 없음, pet_design.md §2 참고), 몸체가
끊기지 않음, 깨끗한 투명 배경, §4 Sheet discipline 계약: **크기 변동
≤10%, 고정된 베이스라인(좌우로 드리프트 없음), FX가 분리되지 않음, 음식/
아이템이 붙어 있음(분리된 덩어리가 아님), 프레임 1 ≈ 프레임 8의 휴식
포즈**, 그리고 레퍼런스와의 정체성 일관성. 어긋나면 먼저 직접 `--tol`을
조정해 재실행한다. 몇 번의 `--tol` 재시도로도 안 고쳐질 때만 사용자에게
재생성을 요청한다(더 명확한 간격 / 순서 수정 / 잘못된 신체 형태 모션). 통과하면
Step 4의 두 번째 단계(`--no-pack` 없이)로 확정한다.

### Step 6 — species.json과 catalog.json 작성/갱신

- `src/assets/pets/<species>/species.json` — `references/templates.md`의
  species.json 템플릿 기반. 의도한 모든 형태로 `forms`를 채운다(일부 아트가
  아직 없어도 트리를 선언한다). 형태마다 `expToEvolve`를 사용(stage3은
  생략); 분기 키는 항상 `maker`/`sage`/`wild`.
- `src/assets/pets/catalog.json`에 종을 추가한다(`branches`에는 분기 키
  `maker`/`sage`/`wild`가 들어감). `references/templates.md`의
  catalog.json 엔트리 템플릿을 사용. 파일 형태는
  `{ "species": [ … ] }`이고, 새 엔트리를 `species` 배열에 push한다. 이미
  존재하면 스킵.

### Step 7 — 완료

이제 종 폴더가 앱의 계약과 일치한다. 각 형태의 `sheet.png` + manifest.json +
species.json + catalog.json을 커밋한다.

---

## 참고

- `expToEvolve` 수치는 잠정값이며 런타임 spec에서 튜닝된다; stage3 형태는
  생략(최종 단계).
- 기존 프레임은 훌륭한 레퍼런스 이미지가 된다. 진화 형태는 반드시 이전
  단계를 첨부해야 한다 — 레퍼런스의 일관성이 텍스트만보다 낫다.
- 더 단순하고 둥근 크리처가 재현이 잘 된다; 복잡하거나 인간형인 형태는 더
  많은 수동 정리가 필요하다.
- 관련 문서: `src/assets/pets/pet_design.md`,
  `docs/superpowers/specs/2026-06-16-krobi-pet-evolution-pipeline-design.md`.
