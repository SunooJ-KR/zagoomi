# add-pet — 애니메이션 프롬프트 블록 (한국어 번역)

> 원문: [`animation-prompts.md`](./animation-prompts.md)
> **주의:** 아래 영어 프롬프트 블록(코드 펜스 안)은 이미지 생성 모델에 그대로
> 주입되는 텍스트이므로 **번역하지 않고 원문 그대로 유지**했다. 번역은 각
> 블록 앞뒤의 설명 문장에만 적용했다.

## 애니메이션 프롬프트 블록 (invariants + motion)

한 형태의 프롬프트는 **4행 × 8열 시트**(idle / eat / happy / sad) 전체를 한
이미지로 생성하는 단 하나의 바로 붙여넣기 프롬프트다. 구성 순서: Style
Bible(§1) + Reference 라인 + Sheet discipline(§4) + 아래의 **Sheet layout**
블록 + 네 행 블록(idle, eat, 신체 형태별 happy, sad) + 마지막의
`**Never** include` 라인.

각 행 블록은 그 행의 8개 프레임 전체에서 동일하게 유지할 것(invariants)을
먼저 말하고, 그다음 프레임별 모션을 번호가 매겨진 스토리보드(인과 순서 —
pet_design.md §2 참고)로 제시한다. 시트 기하학/추출 안전 규칙과 엄격한
배경 규정은 §4(Sheet discipline)에서 오고, 행 블록은 오직 invariants +
motion만 담는다.

### Sheet layout (네 행 블록 맨 앞에 둘 것)
```
Produce ONE sprite sheet as a single image: a strict 4-row × 8-column grid, 32 frames in
total, read left→right within each row and top→bottom across rows. Every row must contain all
8 frames at the SAME even horizontal spacing and with its columns aligned to the other rows —
no row may be sparser, bunched to one side, or have empty cells or gaps mid-row. Every frame
shows the SAME creature at the SAME size and style; each row is one 8-frame animation. Rows,
in order: Row 1 = idle, Row 2 = eat, Row 3 = happy, Row 4 = sad.
```
*(번역: 한 이미지로 스프라이트 시트 1장을 만든다 — 엄격한 4행×8열 그리드, 총
32프레임, 각 행은 좌→우, 행은 위→아래 순서로 읽는다. 모든 행은 동일한 균등
가로 간격으로 8프레임을 전부 담고 다른 행들과 열이 맞춰져야 한다 — 어떤 행도
더 듬성듬성하거나, 한쪽으로 몰리거나, 빈 칸/중간 간격이 있으면 안 된다. 모든
프레임은 같은 크리처를 같은 크기·스타일로 보여준다; 각 행은 8프레임짜리
애니메이션 하나다. 행 순서: 1행=idle, 2행=eat, 3행=happy, 4행=sad.)*

**idle (1행 — 8프레임, 호흡 루프)**
```
Row 1 — idle (gentle breathing loop), 8 frames left→right.
Keep identical across Row 1 the same creature, colors, edges, overall size, ground
position, and camera; only the body silhouette changes between frames.
Frame 1 — neutral resting. Frame 2 —
exhale, slightly squashed (shorter/wider). Frame 3 — deeper squash. Frame 4 — deepest squash
(lowest, widest). Frame 5 — rising back toward neutral. Frame 6 — inhale, slightly stretched
(taller/narrower). Frame 7 — more stretch. Frame 8 — peak stretch (tallest, narrowest). Make
frame 8 loop back to frame 1 seamlessly.
```
*(번역: 1행 — idle(부드러운 호흡 루프), 좌→우 8프레임. 1행 전체에서 같은
크리처·색·외곽선·전체 크기·접지 위치·카메라를 유지하고, 프레임 간에는 몸체
실루엣만 바뀐다. F1 중립 휴식. F2 날숨, 약간 눌림(짧고 넓게). F3 더 깊은
눌림. F4 가장 깊은 눌림(가장 낮고 넓게). F5 다시 중립으로 올라옴. F6 들숨,
약간 늘어남(길고 좁게). F7 더 늘어남. F8 최대 늘어남(가장 길고 좁게).
F8이 F1으로 매끄럽게 루프되도록.)*

**eat (2행 — 8프레임, 1회 재생)**

음식은 구체적인 모양 하나(둥근 쿠키/베리/만두 — 단순히 "음식"이 아니라)로
지정해 모델이 프레임마다 모양을 바꾸지 못하게 한다. 아래 `<FOOD>`에 그 모양을
대입한다.

```
Row 2 — eat (one continuous eating sequence), 8 frames left→right.
Keep identical across Row 2 the same creature, colors, edges, overall size, ground
position, and camera. Only the mouth, cheeks, eyes, and head-lean change. If this creature is
a quadruped, it sits up on its haunches with its two hind legs/paws planted on the ground
supporting its weight, and holds the food in its two front paws, lifted to the mouth like
hands. Keep exactly the same total number of legs as the reference in every frame — never
invent an extra front limb or paw — and keep both hind paws grounded and visible throughout.
The food is never floating unsupported in empty space; it stays either touching the front
paws or touching the mouth in every frame. The food is a single
<FOOD>; it is one connected shape with the creature and must NEVER appear as a separate ball
floating beside the body, detached from both the paws and the mouth. Every
bite is taken from the SAME edge of the food (the edge nearest the mouth), so the missing
wedge is a single contiguous notch that only ever grows larger from frame to frame — never a
new bite on a different edge, never the food regaining a part already bitten off, and never
jumping back to a fuller shape after a bite has been taken. The food's remaining size and
shape must change monotonically and continuously frame by frame from that one notch, and must
NEVER vanish completely and reappear in a later frame — in every frame from 1 through 8 some
visible remainder must still be touching the mouth/paws (even a small crumb in Frames 7-8),
never disappearing even partially behind the cheeks or paws.
Frame 1 — whole food held at the closed mouth, eyeing it. Frame 2 — leans in, mouth starting
to open, food still whole. Frame 3 — mouth wide open, about to bite, food still whole.
Frame 4 — chomp down, a single small bite notch taken out of the edge nearest the mouth.
Frame 5 — cheeks puffed, chewing, the SAME notch now bitten deeper/larger (no new notch, no
regrowth), eyes squint happily. Frame 6 — chewing on the other side, the same notch
continuing to grow, food now roughly half its original size. Frame 7 — swallow, only a small
crumb of the food left (continuing the same notch), eyes soften. Frame 8 — mouth closed, last
tiny crumb finished, satisfied content smile.
```
*(번역 요약: 2행 — eat(한 번의 연속된 식사 동작), 좌→우 8프레임. 크리처·색·
외곽선·크기·접지·카메라는 동일 유지, 입/볼/눈/머리 기울임만 변화. 네발 동물이면
뒷다리로 앉아 무게를 지탱하고 앞발로 음식을 들어 입으로 가져간다. 모든
프레임에서 다리 수는 레퍼런스와 동일(추가 다리/발 발명 금지), 뒷발 두 개는
항상 접지·가시. 음식은 절대 공중에 떠 있지 않고 항상 앞발이나 입에 붙어 있다.
음식은 단일 `<FOOD>`이며 크리처와 한 덩어리로 연결된 형태여야 하고, 몸에서
분리된 별도의 공처럼 떠 있으면 절대 안 된다. 모든 한입은 같은 가장자리(입에서
가장 가까운 쪽)에서만 베어 물어, 빠진 부분이 하나의 연속된 홈으로 프레임마다
커지기만 해야 한다 — 다른 가장자리에서 새로 베어물거나, 이미 베어먹은 부분이
복구되거나, 더 온전한 모양으로 되돌아가면 안 된다. 음식의 남은 크기/모양은
그 홈에서 단조롭게·연속적으로만 변해야 하고, 완전히 사라졌다가 나중에 다시
나타나면 안 된다 — 1~8프레임 모두에서 입/발에 닿아 있는 잔여물이 보여야 한다
(7~8프레임에서는 작은 부스러기라도). F1 온전한 음식을 다문 입 앞에 들고 바라봄.
F2 다가가며 입이 열리기 시작, 음식은 아직 온전. F3 입이 크게 벌어짐, 베어물기
직전, 음식 온전. F4 한입 베어물어 입 쪽 가장자리에 작은 홈. F5 볼이 부풀어
씹는 중, 같은 홈이 더 깊고 커짐(새 홈 없음, 복구 없음), 행복하게 눈 가늘어짐.
F6 반대쪽으로 씹기, 같은 홈이 계속 커짐, 음식은 원래의 약 절반 크기. F7 삼킴,
같은 홈이 이어진 채 작은 부스러기만 남음, 눈이 부드러워짐. F8 입을 다물고
마지막 작은 부스러기까지 다 먹음, 만족스러운 미소.)*

**happy (3행 — 8프레임, 1회 재생) — 신체 형태별로 다름**

여기서 고정된 점프 동작 하나만 쓰지 말 것 — 기계가 슬라임처럼 점프하면 안
된다. 형태의 archetype/분기를 신체 형태 파일에 매핑(SKILL.md Step 3의 표),
`motion-by-form/`에서 그 파일 하나만 `Read`해서 Row 3로 그 invariants +
motion을 주입한다. 추출 시 해당 파일이 지정하는 `--anchor`를 사용한다(각
신체 형태 블록은 한 행으로 작성되어 있으며 `Row 3`로 표시한다).

모든 형태에 공통: 제자리에서 움직임(좌우 드리프트 없음), 정체성 고정, FX는
몸에 부착, F1 ≈ 휴식 포즈(깨끗하게 복귀), 포즈-투-포즈 궤적은 하나의 연속된
물리적 동작이다 — 도중에 이전 포즈로 갑자기 끊기거나, 웅크림/정점/착지
시퀀스를 건너뛰거나, 순서를 벗어나 다른 단계로 점프하면 안 된다.

**sad (4행 — 8프레임, 루프)**
```
Row 4 — sad (slow loop), 8 frames left→right.
Keep identical across Row 4 the same creature, colors, edges, size, and camera; only the
droop, eyes, and a tear change. The tear forms at a single fixed point under one eye and only
ever moves straight down from that point, traveling progressively further down each frame it
is visible — never resetting to the eye, never jumping sideways, and never two tears at once.
Frame 1 — drooped, downturned mouth, sad eyes.
Frame 2 — droops a little more. Frame 3 — deeper droop. Frame 4 — deepest droop, a tear
welling at the eye (not yet falling). Frame 5 — the same tear now a short distance below the
eye. Frame 6 — the same tear further down, dripping off the chin. Frame 7 — tear gone, small
sniff, slight settle. Frame 8 — breath in, slight rise. Loop slowly back to frame 1.
```
*(번역: 4행 — sad(느린 루프), 좌→우 8프레임. 4행 전체에서 같은 크리처·색·
외곽선·크기·카메라 유지; 처짐/눈/눈물만 변화. 눈물은 한쪽 눈 아래의 고정된
한 점에서 생겨 그 점에서 곧장 아래로만 움직이며, 보이는 프레임마다 점점 더
아래로 내려간다 — 절대 눈으로 되돌아가거나, 옆으로 튀거나, 눈물이 동시에 두
개가 되면 안 된다. F1 처진 입꼬리, 슬픈 눈. F2 조금 더 처짐. F3 더 깊은 처짐.
F4 가장 깊은 처짐, 눈에 눈물이 고임(아직 떨어지지 않음). F5 같은 눈물이 눈
아래로 약간 내려옴. F6 같은 눈물이 더 내려가 턱에서 떨어짐. F7 눈물이 사라지고
살짝 훌쩍임, 약간 진정. F8 숨을 들이쉬며 살짝 일어남. 천천히 F1으로 루프.)*
