# CLI 이미지 생성 연동 — 설계 문서 (한국어 번역)

> 원문: [`2026-06-17-cli-image-generation-design.md`](./2026-06-17-cli-image-generation-design.md)

**작성일:** 2026-06-17
**상태:** 초안 (Draft)
**브랜치:** spec/pet-evolution-pipeline

## 문제

현재 add-pet 워크플로우는 프롬프트 생성과 에셋 반입 사이에 수동 단계가 끼어
있다:
1. Claude에서 프롬프트 복사 → ChatGPT 웹 열기 → 붙여넣기 → 이미지 다운로드 →
   `_incoming/`에 투입

이 흐름이 끊기면 파이프라인을 반복하기 어려워진다. 목표는 이미지 생성을
터미널에서 직접 호출해 전체 파이프라인을 한 세션 안에서 끝내는 것이다.

## 선택한 접근

[`chatgpt-imagegen`](https://github.com/leeguooooo/chatgpt-imagegen)(ChatGPT
OAuth, API 키 불필요)을 프로젝트 전용 얇은 스크립트 `tools/gen_image.py`로
감싼다. 이 래퍼만이 백엔드를 알고 있고, 나머지(add-pet 스킬, build_form.py)는
변경되지 않는다.

추후 OpenAI API 백엔드로 전환하는 것도 플래그만 바꾸면 된다 — 호출부 변경 없음.

## 아키텍처

```
add-pet 스킬
  └─ 프롬프트 생성 → tools/prompts/<species>_<form>.txt 에 저장
       └─ 출력: python tools/gen_image.py tools/prompts/... --out src/assets/pets/_incoming/...
            └─ tools/gen_image.py
                 ├─ backend=oauth (기본): chatgpt-imagegen → gpt-image-2
                 └─ backend=api  (추후):   openai SDK      → gpt-image-2
                      └─ PNG를 _incoming/<species>_<form>_sheet.png 에 저장
```

## 구성 요소

### `tools/gen_image.py` (신규)

```
usage: gen_image.py <prompt_file> --out <path> [--size WxH] [--backend oauth|api] [--ref <image>]
```

| 인자 | 기본값 | 비고 |
|---|---|---|
| `prompt_file` | 필수 | 전체 프롬프트가 담긴 `.txt` 파일 경로 |
| `--out` | 필수 | 출력 경로, 예: `src/assets/pets/_incoming/krombi_stage2-maker_sheet.png` |
| `--size` | `1536x1024` | 4×8 시트 레이아웃을 위한 가로형 |
| `--backend` | `oauth` | `oauth` = chatgpt-imagegen; `api` = OPENAI_API_KEY |
| `--ref` | 없음 | 레퍼런스 이미지 경로(백엔드가 지원하면 그대로 전달) |

**백엔드 추상화:**

```python
def generate(prompt: str, size: str, ref: str | None, backend: str) -> bytes:
    if backend == "oauth":
        return _chatgpt_oauth(prompt, size)        # chatgpt-imagegen 서브프로세스 호출
    elif backend == "api":
        return _openai_api(prompt, size, ref)      # openai SDK, ref 이미지 지원
```

- OAuth 백엔드는 `chatgpt-imagegen`을 서브프로세스로 호출한다(인증/세션 처리는
  그쪽이 담당).
- API 백엔드는 `openai` SDK를 직접 사용하며 `--ref`는 image edit 엔드포인트로
  지원한다.
- 출력은 항상 `--out` 경로에 기록된다.

### `tools/prompts/` (신규 디렉터리)

add-pet 스킬이 생성한 텍스트 프롬프트 파일을 저장한다. 파일명은
`<species>_<form>.txt`. 일시적인(세션 단위) 산출물이므로 gitignore 대상이다.

### add-pet 스킬 변경

기존 Step 3은 "이 프롬프트를 복사해 Nano Banana에 붙여넣으세요"로 끝났다.
변경 후 Step 3은 다음으로 끝난다:

1. 프롬프트를 `tools/prompts/<species>_<form>.txt`에 저장.
2. 바로 실행 가능한 명령을 출력:
   ```
   tools/venv/bin/python tools/gen_image.py \
     tools/prompts/<species>_<form>.txt \
     --out src/assets/pets/_incoming/<species>_<form>_sheet.png
   ```
3. 사용자에게 실행을 요청하고, `_incoming/`에 이미지가 나타나면 돌아오라고
   안내.

Step 4 게이트(프리뷰 검수)와 Step 5 이후는 변경 없음.

### 의존성 설치

`chatgpt-imagegen`은 기존 `tools/venv`에 설치한다:

```bash
tools/venv/bin/pip install chatgpt-imagegen
```

새 venv는 필요 없다. `openai` SDK도 동시에 추가한다(지금은 비용 0, 나중에
API 백엔드에서 필요).

## 제약 & 알려진 한계

**OAuth 백엔드의 레퍼런스 이미지(--ref):**
`chatgpt-imagegen`은 text-to-image 전용이라 모델에 레퍼런스 이미지를 전달하지
않는다. stage2/3의 스타일 일관성은 전적으로 프롬프트 텍스트(팔레트 고정,
크리처 설명)에 의존해야 한다. `gen_image.py`는 `--ref` 플래그를 받지만
`--backend oauth`일 때는 조용히 무시한다. `--backend api`로 전환하면 ref
이미지가 edit 엔드포인트를 통해 실제로 전달된다.

**웹 ChatGPT 대비 이미지 품질:**
OAuth CLI는 ChatGPT 웹 캔버스 인터페이스보다 품질이 약간 다를 수 있다. 기존
`build_form.py`의 추출 + 팔레트 정리 파이프라인이 품질 게이트 역할을 계속한다.

**무료 플랜 한도:**
무료 ChatGPT 계정은 Plus보다 이미지 생성 한도가 낮다. 사용자가 일일 한도에
도달하면 스크립트는 명확한 에러로 종료하고, 워크플로우는 (오늘과 동일하게)
수동 방식으로 폴백한다.

## 추후: API 백엔드로 전환

API 백엔드로 전환하려면:

1. 환경변수에 `OPENAI_API_KEY` 설정.
2. `gen_image.py` 호출에 `--backend api` 추가(또는 키가 감지되면
   `gen_image.py`의 기본값으로 만들기).
3. 이제 `--ref`가 동작해 stage2/3에서 레퍼런스 이미지 일관성이 자동으로
   확보된다.

add-pet 스킬이나 build_form.py는 변경할 필요 없음.

## 변경 파일

| 파일 | 변경 내용 |
|---|---|
| `tools/gen_image.py` | 신규 — 이미지 생성 래퍼 |
| `tools/prompts/` | 신규 디렉터리(gitignore 대상) |
| `tools/venv` | `chatgpt-imagegen` + `openai` 추가 |
| `.claude/skills/add-pet/SKILL.md` | Step 3: ChatGPT에 붙여넣기 → gen_image.py 명령으로 교체 |
| `.gitignore` | `tools/prompts/` 추가 |
