# 멀티펫 데이터 모델 — 설계 문서 (한국어 번역)

> 원문: [`2026-06-17-multi-pet-data-model-design.md`](./2026-06-17-multi-pet-data-model-design.md)

작성일: 2026-06-17

## 배경

본 문서는 여러 펫 종(krombi, mochi, 향후 추가될 종들)을 동시에 보유·표시하는
기능의 4단계 중 1단계다. 전체 기능은 다음으로 나뉜다:

1. **데이터 모델**(본 문서) — 보유 종 레코드, 창 슬롯, 핵심 연산.
2. **멀티펫 렌더링/레이아웃** — 한 창에 2개 이상의 펫을 겹치지 않게 표시하고,
   각각 독립적으로 드래그.
3. **도감(Dex) UI** — 카탈로그의 모든 종을 실루엣 갤러리로 둘러보고, 종의
   분기/단계 트리로 들어가, 보유하거나 표시할 펫을 선택.
4. **컨텍스트 메뉴 연결** — "펫 추가" / "펫 선택" / "펫 숨기기" 메뉴 항목,
   1~3을 잇는 얇은 접합부.

현재 앱은 단일 종(`krombi`)과 단일 `PetData` 레코드(`src/pet/petState.ts`)를
하드코딩하고 있다. 둘 이상의 종을 보유한다는 개념이 없고, 획득(acquisition)
흐름도 없으며, 창은 항상 펫 1개만 렌더링한다(`src/App.tsx`).

본 문서는 데이터 모델과 그 위에서 동작하는 순수 함수만 다룬다. 렌더링, 도감
UI, 컨텍스트 메뉴 변경은 다루지 않는다.

## 데이터 형태

```ts
type FormKey = string; // "stage1" | "stage2-sage" | "stage3-sage" | ...

type SpeciesProgress = {
  /** 이 종이 도달한 적 있는 형태들. 영구적 — 리셋해도 제거되지 않음. */
  unlockedForms: FormKey[];
  /** 이 종의 활성 성장 진행 1개. */
  instance: {
    form: FormKey;       // 현재 단계; exp 게이팅과 진화를 결정
    exp: number;
    tendencies: Tendencies;
    status: { satiety: number };
    unknownApps: Record<string, number>;
    last_updated: string;
  };
};

type SlotState = {
  speciesId: string;
  /** 표시용일 뿐 — 어떤 형태를 렌더링할지. unlockedForms[speciesId]에 포함되어야 함. */
  displayForm: FormKey;
};

type AppData = {
  /** speciesId로 키잉. 엔트리가 없는 종은 아직 획득되지 않음. */
  pets: Record<string, SpeciesProgress>;
  /** 현재 창에 표시 중인 펫들. 순서 = 표시 순서(2단계에서 사용). */
  slots: SlotState[];
};
```

이 형태에 내재된 규칙:

- 종당 인스턴스 1개 — krombi를 동시에 2개 보유할 수 없음.
- 한 종은 한 번에 최대 1개 슬롯만 차지(중복 표시 없음).
- `slots`에 없는 종은 "숨김" 상태 — `pets`에는 있지만 표시되지 않음.
- `pets`에 키가 없는 종은 "아직 획득 안 함" — 도감(3단계)에서 잠긴 실루엣으로
  표시.

## 종 레지스트리

`petState.ts`의 `canEvolve`/`resolveNextForm`/`applyEvolution`은 이미
`SpeciesDef` 매개변수를 받으므로 — 형태를 바꿀 필요는 없고, 하드코딩된 단일
`SPECIES` 상수 대신 종마다 호출되도록만 하면 된다. (`petForms.ts`의 기존
폼별 glob과 비슷하게) `assets/pets/*/species.json` 전체를 모아
`Record<speciesId, SpeciesDef>`로 만드는 작은 레지스트리를 추가한다.
`catalog.json`이 종을 키잉하는 방식과 동일하게 키잉한다. 이는 순수한 데이터
배선이라 렌더링이 아니라 본 단계에 속한다.

## 핵심 연산

모든 연산은 `AppData`에 대한 순수 함수이며, 기존 `petState.ts` 함수들의
스타일을 따른다(부수효과 없음, 호출자가 결과를 영속화).

- **`applyTick(data, rates)`** — 현재 `slots`에 있는 모든 `speciesId`에 대해,
  해당 `instance`의 satiety를 감소시키고 exp를 더한다. 어떤 슬롯에도 없는 종은
  건드리지 않는다(숨겨진 동안에는 틱이 멈춤).
- **`evolveSpecies(data, speciesId)`** — 기존 `canEvolve`/`applyEvolution`
  로직을 `pets[speciesId].instance`에 대해 실행하고, 성공 시 새 형태가
  `unlockedForms`에 없으면 추가한다.
- **`resetSpecies(data, speciesId)`** — `instance`를
  `{ form: "stage1", exp: 0, tendencies: all-zero }`로 되돌린다(satiety와
  `last_updated`는 기존 `defaultPet()` 규칙을 따른다). `unlockedForms`는 절대
  건드리지 않는다 — 리셋이 획득 이력을 지울 수 없다.
- **`acquireSpecies(data, speciesId)`** — 이미 보유 중이면 아무 동작도 하지
  않음; 아니면 `pets[speciesId] = { unlockedForms: ["stage1"], instance: <기본값> }`를
  생성한다. `slots`는 건드리지 않음 — 창에 추가하는 것은 별도 단계.
- **`addSlot(data, speciesId)`** — `speciesId`가 이미 `slots`에 있거나 보유
  중이 아니면 아무 동작도 하지 않음; 아니면
  `{ speciesId, displayForm: pets[speciesId].instance.form }`를 추가한다.
- **`hideSlot(data, speciesId)`** — 일치하는 슬롯을 제거; 단, 제거하면
  `slots`가 비게 될 경우엔 아무 동작도 하지 않음(항상 펫 1개는 표시되어야 함 —
  "창에 펫이 1개뿐이면 숨길 수 없다"는 규칙과 일치).
- **`setDisplayForm(data, speciesId, form)`** — `form`이
  `pets[speciesId].unlockedForms`에 없으면 아무 동작도 하지 않음; 아니면 해당
  슬롯의 `displayForm`을 갱신한다. 순수하게 표시용 변경 — `instance`는 그대로.

슬롯 개수 제한 없음. 어떤 종 조합이 함께 있을 수 있는지에 대한 제약도 없음.

## 마이그레이션

기존 저장 데이터는 `{ pet: PetData }` 형태다(암묵적으로 krombi, `species`
필드 없음). 로드 시 새 `pets`/`slots` 키가 없으면 한 번 변환한다:

1. `krombiSpecies.forms[oldPet.form].from`을 `"stage1"`까지 거슬러 올라가
   `unlockedForms`를 재구성한다(예: `stage3-sage` → `["stage1", "stage2-sage", "stage3-sage"]`).
2. `pets = { krombi: { unlockedForms, instance: <oldPet 필드를 1:1로 매핑> } }`.
3. `slots = [{ speciesId: "krombi", displayForm: oldPet.form }]`.

다른 종은 `pets` 엔트리를 받지 않는다 — 도감 흐름(3단계)이 부여하기 전까지는
미획득 상태로 남는다.

## 범위 밖 (이후 단계에서 처리)

- 창에 여러 펫 렌더링, 겹치지 않는 레이아웃, 펫별 드래그(2단계).
- 도감 UI: 실루엣 갤러리, 잠금/해금 렌더링, 클릭으로 획득, 클릭으로 선택
  (3단계).
- "펫 추가" / "펫 선택" / "펫 숨기기" 컨텍스트 메뉴 항목과 위 연산으로의
  라우팅(4단계).
- 현재 컨텍스트 메뉴에 표시되는 `진화하기`/`초기화`/`밥주기`의 동작 방식 변경 —
  본 문서는 그 밑단의 데이터만 바꾼다.
