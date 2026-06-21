# Krobi 펫 스타일 규칙 (한국어 번역)

> 원문: [`pet_design.md`](./pet_design.md) — **단일 진실원(LOCKED)**.
> 이미지 생성에 실제로 주입되는 영어 프롬프트 블록(코드 펜스 안)은 번역하지
> 않고 원문 그대로 유지했다. 이 파일은 이해/인수인계용 참고 문서이며, 스킬은
> 항상 원문 `pet_design.md`를 읽어 주입한다.

모든 펫/형태 프롬프트는 이 파일을 그대로(verbatim) 주입한다. 스킬은 이
규칙들을 참조만 하고 중복 정의하지 않는다.

시각적 기준(레퍼런스): `src/assets/pets/style_ref_roster.png`(Octopath /
HD-2D 캐릭터 로스터). 아래 Style Bible은 그 이미지의 **렌더링 기법**(픽셀
밀도, 팔레트, 외곽선, 셰이딩, 변형 비율)을 글로 옮긴 것이다. 다만 그 로스터는
인간형이므로 **프롬프트 레퍼런스로 첨부하지 말 것**(첨부하면 생성물이
인간형으로 끌려가 진화 규칙과 충돌한다). 첨부하는 레퍼런스는 항상 같은
크리처의 이전 프레임/단계다(§2, §3).

## 1. Style Bible

```
Render the creature in HD-2D pixel art, in the "simple HD" JRPG overworld-sprite style
(Octopath Traveler / HD-2D lineage). Follow every direction below exactly.

**Proportions** — Give it a super-deformed mini-heroic build, about 2.5 heads tall for
bipedal forms (sturdier and taller than 1:1 chibi; never realistic): a large head/main mass,
short sturdy limbs, and a compact grounded stance. For non-bipedal creatures (blob,
quadruped), use a compact rounded mass with the same restraint.
**Eyes & face** — Keep the eyes small and simple: 1-3px dark almond/dot eyes with at most a
single 1px highlight. Express emotion through eye shape and brow, not size, and add only a
minimal few-pixel nose/mouth. Do not draw big glossy anime/chibi eyes or large white sclera.
**Outline** — Do not use any black keyline. Outline only selectively, with a darker shade of
the adjacent local color (a dark-teal edge on a teal body, dark-brown on brown cloth). Let
the silhouette read by value contrast against the background, not a black border, and
separate interior forms with shading rather than black lines.
**Palette** — Use a muted, desaturated, earthy palette: warm browns, creams, olive/forest
greens, muted brick reds, slate blue-greys, soft golds. Keep saturation low-to-medium,
slightly grayed and harmonious, with a small coherent palette per creature (~12-24 colors).
Do not use neon, pure-saturated primaries, gradients, or airbrush.
**Shading** — Use soft banded cel shading: per material, a base tone plus one shadow and an
occasional single highlight (2-3 value steps), with light coming consistently from the
upper-left. Add tiny specular dots only on metal or wet surfaces. Do not use smooth gradients
or 3D/realistic rendering.
**Pixels** — Use clean, deliberate pixel clusters with crisp readable edges and minimal hand
antialiasing at key curves only. Do not dither or leave stray/noisy pixels. Render large, but
design it to read cleanly when downscaled to ~64px.
**Canvas** — Place the creature centered on a solid flat magenta #ff00ff background (for
keying), with no baked ground shadow.

**Creature** — <<<USER CONCEPT HERE>>>

**Never** include: text, UI, logos, watermarks, signatures, multiple creatures per frame,
black keyline outlines, big anime/chibi eyes, gradient/airbrush shading, realistic/3D shading,
neon colors, or a baked ground shadow.
```

*(번역 요약 — 실제 주입 텍스트는 위 영문 그대로):*
- **비례** — 슈퍼 디폼드 미니 히로익 체형, 두발 형태는 머리 2.5등신 정도
  (1:1 치비보다 더 다부지고 큼; 사실적이지 않음): 큰 머리/덩치, 짧고 튼튼한
  팔다리, 안정적인 접지 자세. 비두발 크리처(블롭, 네발)는 같은 절제 하에
  콤팩트하고 둥근 덩어리로.
- **눈/얼굴** — 작고 단순한 눈: 1~3px 짙은 아몬드/점 눈, 하이라이트는 최대
  1px 1개. 감정은 눈 모양과 눈썹으로 표현(크기로 표현하지 않음), 코/입은
  최소한의 몇 픽셀만. 크고 반짝이는 아니메/치비 눈이나 큰 백색 흰자위 금지.
- **외곽선** — 검은 키라인 금지. 인접한 고유색의 더 어두운 톤으로만 선택적
  외곽선(청록 몸체엔 짙은 청록 엣지, 갈색 옷엔 짙은 갈색). 실루엣은 검은
  테두리가 아니라 배경과의 명도 대비로 읽히게 하고, 내부 형태는 검은 선
  대신 셰이딩으로 구분.
- **팔레트** — 채도가 낮고 흙빛인 팔레트: 따뜻한 갈색, 크림색, 올리브/숲
  녹색, 채도 낮은 벽돌 적색, 슬레이트 블루그레이, 부드러운 금색. 채도는
  낮음~중간, 살짝 그레이하고 조화로우며 크리처당 작고 일관된 팔레트
  (~12~24색). 네온, 순수 채도의 원색, 그라데이션, 에어브러시 금지.
- **셰이딩** — 부드러운 밴드형 셀 셰이딩: 재질별로 베이스 톤 + 그림자 1개 +
  간헐적 하이라이트 1개(2~3단계 명도), 광원은 항상 좌상단에서 일관되게.
  금속/물기 있는 표면에만 작은 스펙큘러 점 추가. 부드러운 그라데이션이나
  3D/사실적 렌더링 금지.
- **픽셀** — 깔끔하고 의도적인 픽셀 군집, 또렷한 가독성 있는 엣지, 핵심
  곡선 부위에만 최소한의 손 안티앨리어싱. 디더링이나 잡티 픽셀 금지. 크게
  렌더링하되 ~64px로 축소해도 깔끔하게 읽히도록 설계.
- **캔버스** — 크리처를 단색 평면 마젠타 `#ff00ff` 배경(키잉용) 중앙에
  배치, 바닥 그림자 없음.
- **Creature** — <<<여기에 사용자 concept 삽입>>>
- **절대 포함하지 말 것:** 텍스트, UI, 로고, 워터마크, 서명, 프레임당 다중
  크리처, 검은 키라인 외곽선, 큰 아니메/치비 눈, 그라데이션/에어브러시
  셰이딩, 사실적/3D 셰이딩, 네온 컬러, 바닥 그림자.

Reference 라인(이전 프레임/단계를 첨부할 때마다 항상 포함):

```
**Reference** — Match the attached image's exact art style: pixel density, muted earthy
palette, selective colored (never black) outline, soft banded cel shading, and mini-heroic
deformation with small simple eyes. Keep this creature's identity consistent; only the
per-frame motion (and, for evolutions, gradual added detail) changes.
```

*(번역: **Reference** — 첨부된 이미지의 정확한 아트 스타일을 그대로 따른다:
픽셀 밀도, 채도 낮은 흙빛 팔레트, 선택적 유색(절대 검정 아님) 외곽선, 부드러운
밴드형 셀 셰이딩, 작은 단순한 눈을 가진 미니 히로익 변형. 이 크리처의
정체성은 일관되게 유지하고, 프레임별 모션(진화의 경우 점진적으로 추가되는
디테일)만 바뀐다.)*

## 2. 프레임 수 / 순서 규칙

- 동작당 프레임 수(표준): **모든 동작 8프레임**(idle/eat/happy/sad = 각 8개
  = 형태당 32프레임). 프레임이 많을수록 모션이 부드러워진다. **모든 종의
  모든 형태가 이 표준을 따른다.**
- 다중 프레임 연속 동작은 **번호가 매겨진 스토리보드**로 기술하고 인과
  순서를 강제한다. 예: "F1 칼집에서 칼을 뽑는다 → F2 머리 위로 치켜든다 →
  F3 내려벤다." (절대 인과가 뒤집힌 순서, 예를 들어 뽑기 전에 베는 동작을
  만들지 말 것.)
- 순차 동작 스트립을 생성할 때는 **이전 프레임을 레퍼런스로 첨부**해 포즈
  연속성을 유지한다.
- **프레임별 요소 연속성**: 한 행의 8프레임에 걸쳐 점진적으로 변하는 요소
  (먹히는 음식, 떨어지는 눈물, 상처, 게이지, 조립되는 아이템 등)는 단일
  고정된 원점/가장자리에서 한 방향으로만 단조롭게 변해야 한다 — 예를 들어
  베어물기 흔적은 같은 가장자리에서만 커지고 절대 다른 가장자리에 생기거나
  다시 자라나면 안 되며; 눈물은 눈 아래 같은 지점에서만 곧장 떨어지고 절대
  리셋되거나 옆으로 튀면 안 된다. 그런 요소가 완전히 사라졌다가 다시
  나타나거나, 이전 상태로 되돌아가거나, 프레임 간에 불연속적으로 튀게 하지
  말 것. 각 요소에 대해 행 블록에서 이를 명시적으로 기술한다
  (패턴은 `references/animation-prompts.md`의 eat/sad 행 블록 참고) —
  "줄어든다"/"떨어진다" 같은 일반적인 지시만으로는 모델의 드리프트를 막기
  부족하다.

## 3. 진화 연속성 규칙 (진화 공식)

- 각 진화 형태(stage2/stage3) 프롬프트는 **이전 단계의 프레임을
  레퍼런스로 첨부**하고 실루엣/정체성을 유지한다.
- 급격한 형태 변화 없음: 슬라임이 갑자기 사람/기계/천사/식물이 되는 것은
  부자연스럽다.
- 허용되는 것: **장식/크기/부속의 점진적 추가.**
  예: 슬라임이 모양은 유지하면서 망토를 얻음 → 그다음 왕관을 얻음.
  예: 작은 악마의 뿔이 자라고 뒤에서 불꽃이 떠다니기 시작함.
- 도달 가능한 스타일은 종의 `branchWhitelist`(species.json)로 제한된다.
  archetype에 맞지 않는 스타일(예: 슬라임 → 천사/식물)은 화이트리스트에
  넣지 않는다.

## 4. Sheet discipline (고정 — 모든 프롬프트에 그대로 주입)

이 블록은 시트의 *기하학적 구조 / 추출 안전성* 계약이다. 스타일과 무관하므로
모든 펫·모든 형태에 적용된다. Style Bible(§1)과 함께 그대로(verbatim)
주입한다. 이미지 모델은 한 줄짜리 "균등하게 배치하라" 같은 메모는
무시하므로, 이 명시적인 규칙들이 있어야 깨끗하게 잘라낼 수 있는 스트립이
나온다.

```
Sheet discipline — apply all of this to the whole sheet:
**Grid** — Lay the frames out on a strict, regular grid: the exact number of frames stated in
every row, all rows the same length, filling every cell. Give every cell the same width and
height and the same horizontal pitch (center-to-center spacing) across the whole row, and
align the columns vertically across all rows. Do NOT bunch frames together, do NOT leave empty
cells or large gaps mid-row, and do NOT vary the spacing within a row. Keep equal margins on
all four sides; no frame may touch a canvas edge. The result must look like a machine-cut
grid, ready for automatic frame extraction.
**Column gap (critical, even at peak poses)** — Leave a clearly visible solid-background gap
of at least 15% of the cell width between every adjacent pair of frames in a row, including
frames where the pose is widest (arms raised, parts expanded, peak stretch/squash). Shrink the
creature slightly within its cell if needed so its widest pose never touches or overlaps the
neighboring cell. No two frames may ever be visually connected by touching pixels — each frame
must extract as one fully separate, disconnected blob.
**Size lock** — Draw the creature at the same pixel footprint in every single frame: its width
and height stay within ~10% across all frames. The ONLY allowed shape change is the
squash/stretch described in the motion; never zoom, change camera distance, or make some
frames noticeably bigger or smaller than others.
**Baseline** — Within each row, give every frame the exact same ground baseline; the bottom
contact point must not drift sideways. Grow any squash/stretch from that baseline. Only frames
explicitly described as airborne in the motion may lift off it.
**Bounding box** — Keep the creature within the same imaginary box every frame; no frame is
noticeably larger or smaller, and no body part is cropped.
**Effects** — Do not add detached particles, distant sparkles, or floating decorations. Keep
all FX inside or immediately adjacent to the creature silhouette.
**Single object** — Keep any prop (food, item) touching the creature (at its mouth/hands) in
every frame it appears, so the creature and prop read as one connected silhouette. Never draw
the prop as a separate ball/object sitting in empty space beside the creature.
**Transition** — Make the first and last frame of each action closely match that action's
resting pose, so it loops or returns to idle seamlessly.
**Background (strict)** — Keep every non-creature pixel pure #ff00ff: no gradients, lighting,
glow, vignette, texture, color variation, or baked ground shadow.
```

*(번역 요약):*
- **그리드** — 엄격하고 규칙적인 그리드에 프레임을 배치: 모든 행에 명시된
  정확한 프레임 수, 모든 행 길이 동일, 모든 셀을 채움. 모든 셀은 같은 너비/
  높이와 같은 가로 피치(중심 간 간격)를 행 전체에서 유지하고, 모든 행에서
  열이 수직으로 정렬되게 한다. 프레임을 한쪽으로 뭉치거나, 빈 칸/중간에 큰
  간격을 두거나, 행 내에서 간격을 다르게 하지 말 것. 네 면 모두 동일한
  여백을 유지하고, 어떤 프레임도 캔버스 가장자리에 닿으면 안 된다. 결과물은
  자동 프레임 추출이 가능한, 기계로 자른 듯한 그리드처럼 보여야 한다.
- **열 간격(중요, 정점 포즈에서도)** — 한 행 안에서 인접한 모든 프레임 쌍
  사이에 셀 너비의 최소 15% 이상인, 명확히 보이는 단색 배경 간격을 둔다.
  포즈가 가장 넓은 프레임(팔을 들거나, 부품이 펼쳐지거나, 최대로
  늘어나거나 눌린 경우)도 포함. 필요하면 셀 안에서 크리처를 살짝 줄여
  가장 넓은 포즈도 옆 셀에 닿거나 겹치지 않게 한다. 어떤 두 프레임도
  픽셀이 닿아 시각적으로 연결되면 안 된다 — 각 프레임은 완전히 분리된 하나의
  덩어리로 추출되어야 한다.
- **크기 고정** — 모든 프레임에서 크리처를 동일한 픽셀 footprint로 그린다:
  너비와 높이가 모든 프레임에서 ~10% 이내로 유지. 유일하게 허용되는 형태
  변화는 모션에 기술된 눌림/늘어남뿐이다; 절대 줌하거나, 카메라 거리를
  바꾸거나, 일부 프레임을 눈에 띄게 더 크거나 작게 만들지 말 것.
- **베이스라인** — 각 행 안에서 모든 프레임에 정확히 같은 접지 베이스라인을
  부여한다; 바닥 접촉점이 옆으로 드리프트하면 안 된다. 모든 눌림/늘어남은
  그 베이스라인에서부터 자라나야 한다. 모션에서 명시적으로 공중에 뜬다고
  기술된 프레임만 베이스라인에서 떠 있을 수 있다.
- **바운딩 박스** — 모든 프레임에서 크리처가 같은 가상의 박스 안에 있어야
  하며, 어떤 프레임도 눈에 띄게 더 크거나 작지 않고, 신체 일부가 잘리지
  않아야 한다.
- **이펙트** — 분리된 파티클, 멀리 떨어진 스파클, 떠 있는 장식을 추가하지
  말 것. 모든 FX는 크리처 실루엣 안이나 바로 인접한 곳에만 유지한다.
- **단일 객체** — 음식이나 아이템 같은 프롭은 등장하는 모든 프레임에서
  크리처에 닿아 있어야 한다(입/손에서), 크리처와 프롭이 하나로 연결된
  실루엣으로 읽히도록. 프롭을 크리처 옆 빈 공간에 떠 있는 별도의 공/물체로
  그리지 말 것.
- **전환** — 각 동작의 첫 프레임과 마지막 프레임이 그 동작의 휴식 포즈와
  비슷하게 만들어, 루프되거나 idle로 매끄럽게 복귀하도록 한다.
- **배경(엄격)** — 크리처가 아닌 모든 픽셀은 순수한 `#ff00ff`로 유지한다:
  그라데이션, 조명, 글로우, 비네트, 텍스처, 색 변화, 바닥 그림자 금지.
