---
name: pr-inline-review
description: >
  Review a GitHub PR against its source, repository rules and existing discussion,
  then post verified findings as inline comments. Use for PR reviews, re-reviews
  and dry runs. Shared code-review-sweep discovery lists candidate defects,
  deleted guards and changed routines; later rounds add independent gap analysis,
  callers two hops out and focused tests. When PR edits are authorized, apply
  obvious small corrections and report unresolved defects and consequential risks. Tested helpers handle anchors, suggestions, deduplication and
  unresolved finding state without automatically approving a PR.
---

# PR Inline Review Skill

이 스킬의 원칙: **모델은 "무엇을 지적할지"만 판단하고, "어디에 어떻게 붙일지"(line/side/줄수/suggestion 펜스/API)는 절대 손으로 계산하지 않는다.**
좌표·게시는 `scripts/review_post.py`가 diff를 파싱해 결정적으로 처리한다 (인라인 실수의 원천 제거).

The posting helper consumes structured findings JSON. When PR modification is
already authorized, also apply small corrections under the shared handling policy
in `../code-review-sweep/finding-gate.md`; summarize completed cleanup once.

**비용 규칙.** 리뷰 비용은 호출 수 × 그때의 맥락 크기다. 맥락에 들어간 것은 리뷰가 끝날 때까지 매 호출 다시 읽힌다.
- 서로 기대지 않는 조회(파일 여러 개, `gh` 조회, `git show`)는 한 메시지에서 병렬로 부른다.
- 시작 상태는 `scripts/review_state.py` 한 번으로 받는다(Step 1).
- 큰 문서는 필요한 절만 읽는다. `reference/*`는 해당 §만, `finding-gate.md`는 판정에 걸리는 절만 읽는다.
- 재리뷰는 증분이 건드린 범위만 다시 읽는다(Step 1-R).

---

## 인자 파싱

| 인자 | 예시 | 설명 |
|------|------|------|
| PR 번호/URL | `634`, `https://github.com/.../pull/634` | 없으면 로컬 브랜치 리뷰(항상 dry-run) |
| 저장소 | `owner/repo` | 없으면 git remote 자동 탐지 |
| dry-run | `--dry-run`, `dry-run`, `콘솔`, `출력만`, `게시하지`, `테스트` | 게시 skip |
| fresh | `--fresh`, `fresh`, `기존 무시`, `skip-existing` | Step 1(기존 리뷰 조회)·재리뷰 모드 skip, 전체를 처음부터 |
| depth | `--depth 2`, `깊게`, `심화` | Force analysis depth only; never pass this as `review_post.py --round`. |

- **깊이는 회차가 정한다.** 1회차는 아래 절차 전부(로컬 소스 열람, call-site 역추적, 테스트 갭, 스윕)로 PR 전체를 본다. 2회차부터는 "회차별 깊이"의 심화 패스를 더한다. `--depth N`은 회차를 무시하고 그 깊이를 강제한다.
- PR 번호가 없으면 → 로컬 리뷰, **무조건 dry-run**.
- 이 스킬의 이전 리뷰가 PR에 있으면(Step 1에서 상태 마커 발견) **재리뷰 모드**로 자동 전환된다(Step 1-R). `--fresh`면 전환하지 않는다.

---

## Step S. 셋업 체크 (문제 발생 시)

Step 1의 `review_state.py`가 `siblings MISSING`을 내거나 `gh` 호출이 실패할 때만 돌린다.

```bash
SKILL_DIR=<이 SKILL.md가 있는 디렉토리의 절대경로>
uv run --no-project python "$SKILL_DIR/scripts/setup_check.py" --repo <OWNER/REPO>
```

The setup check requires the sibling `code-review-sweep` engine and gate. It warns
if the optional `review-rediagnose` skill is missing. When recurrence requires that
skill, report its absence and pause only dependent fix recommendations; preserve
unresolved findings and continue unrelated review. Do not claim independence from
parent self-review or install dependencies during review. See `README.md` for the
shared installation source and layout.

`gh` 설치·인증·**active 계정의 org 접근 권한**·python 버전·uv 설치를 확인한다.
org 저장소인데 "Could not resolve repository"가 나오면 대개 active 계정 문제:
```bash
gh auth switch --user <org 권한 있는 handle>
```

---

## Step 0. 프로젝트 가이드 로드 (리뷰 기준)

리뷰 전에 저장소 규칙을 먼저 읽는다. 코드 평가 기준이 된다.

```bash
# PR이 규칙 문서 자체를 바꿨을 수 있으니 base 브랜치 판본을 기준으로 삼는다
# BASE = PR의 baseRefName (gh pr view <PR> --json baseRefName),
#        로컬 리뷰면 원격 기본 브랜치. symbolic-ref는 origin/<branch>를 돌려주므로 origin/을 뗀다:
#        BASE=$(git symbolic-ref --short refs/remotes/origin/HEAD); BASE=${BASE#origin/}
git fetch origin "$BASE" -q
git show "origin/$BASE:AGENTS.md"            # 1순위: Agent/리뷰 지침 (정본). 없으면 CLAUDE.md
git show "origin/$BASE:<컨벤션 문서 경로>"   # 2순위: AGENTS.md가 가리키는 컨벤션 문서
```

규칙 문서의 위치는 저장소마다 다르다(`docs/`, `.docs/`, 위키). AGENTS.md가 가리키는 곳을 따르고, 나머지 규칙 문서는 해당 주제가 diff에 있을 때만 읽는다(예: 테스트 갭이면 테스트 문서, 새 의존성이면 라이선스 문서).

메모할 기준: 최소 변경 원칙 / 기존 패턴 우선 / 보안·정확성·생명주기 우선 / 새 추상화는 real complexity를 제거할 때만 / 근거 없는 동의 금지.

**규칙 위반 finding은 규칙을 인용한다.** "컨벤션 위반"이라고만 쓰지 않고, 근거가 된 문장을 가장 짧게 인용하고 출처(규칙 문서와 그 항목)를 단다. 그 규칙이 이 파일 경로에 실제로 적용되는지(예: 상대 import 규칙은 `src/` 안에만) 확인한다. 인용할 문장을 못 찾으면 규칙 위반이 아니다 — 규칙 파일이 있다는 이유로 finding을 만들지 않는다. 반대로 PR이 규칙 문서·위키의 서술을 틀리게 만들면 그것도 finding이다(AGENTS.md: 문서가 틀려지면 고친다). 규칙이 강도를 나누면(강제 규칙과 판단 규칙), 판단 규칙에서 벗어난 이유가 규칙이 요구한 곳(PR 본문, 코드, 결정 문서)에 적혀 있으면 finding이 아니다. 올리기 전에 그곳을 확인한다. 규칙 문서가 "강제된다"고 해도 실제로 그 검사를 돌리는 lint·CI가 없으면 리뷰에서 확인한다.

**설계 패턴 레퍼런스(스킬 동봉):** `$SKILL_DIR/reference/patterns.md` — DB 컬럼 vs JSONB, hook/transaction 경계, ACL 적용 위치, RAG 파이프라인, lifecycle state machine 등 §1~§16 판단 기준. 전부 미리 읽지 말고 **Step 4에서 설계 판단이 걸리는 finding이 나올 때 해당 §만** 참조한다. (`$SKILL_DIR` = 이 SKILL.md가 있는 디렉토리의 절대경로)

### 프로젝트 스택
스택은 저장소의 `AGENTS.md`와 의존성 파일(`pyproject.toml`, `package.json` 등)에서 읽는다. 리뷰 축과 설계 패턴 레퍼런스는 그 스택에 해당하는 것만 적용한다.

---

## Step 0.5. 선행 분석 결과 수신 (있을 경우)

`/codebase-review` 등 다른 분석이 이미 완료됐다면 그 결과를 이슈 후보 목록으로 받아들인다 — Step 3-A 스윕의 HITS/UNITS와 **같은 성격의 후보 소스**다.

- 선행 분석의 리스크 항목을 Step 4의 출발점으로 삼는다(재발굴 중복 제거).
- Step 1에서 읽은 기존 GitHub 코멘트와 대조해 이미 제기된 것은 필터링한다.
- 선행 분석이 없으면 이 Step을 skip하고 Step 1로 이동한다.
- **후보일 뿐이다.** 선행 분석 항목도 Step 6 검증 게이트를 그대로 거친다(받아쓰지 않는다).

---

## Step 1. 기존 리뷰·반응 읽기 (중복 방지)  — `--fresh`면 skip

**클라우드 에이전트보다 유리한 첫 번째 이유: 이미 논의된 걸 다시 지적하지 않는다.**

```bash
uv run --no-project python "$SKILL_DIR/scripts/review_state.py" --repo <REPO> --pr <PR>
```

한 번에 다음을 낸다.
- PR 상태 · base · head, 다음 회차, 형제 스킬 설치 여부
- 마지막으로 리뷰한 head 이후의 증분(파일별 줄 수, 조상 여부)과 남은 지적(지문 · 심각도 · 위치 · 제목)
- 이번 회차의 독립 발견 여부(`discovery: run|skip`)
- 인라인 스레드 한 줄씩(상태 · 위치 · 첫 코멘트 ID · 지문 · 반응 · 마지막 답글 요약). GraphQL로 읽으니 resolved 여부와 반박 답글이 보인다.
- 이슈 코멘트 작성자와 최근 코멘트

봇 상용구와 숨김 마커는 잘라서 보인다. PR 본문과 판정에 본문 전체가 필요한 스레드만 따로 읽는다(`gh pr view <PR> --json body`, `gh api repos/<REPO>/pulls/comments/<ID>`).

판단:
- 👎(`THUMBS_DOWN`) 반응 / PR author 반박 / RESOLVED / 동일 파일·줄 동일 지적 → **해당 이슈 제외**.
- 반박은 받아쓰지 않는다. 반박이 코드로 반증되면 같은 지적을 다시 올리지 말고 그 스레드에 근거(`file:line`)를 들어 답한다.
- PR이 draft·closed면 리뷰 전에 사용자에게 계속할지 확인한다.
- 리뷰 본문에 `<!-- pr-inline-review:v1 {...} -->` 마커가 있으면 → **Step 1-R(재리뷰)**.

---

## Step 1-R. 재리뷰 (이전 라운드의 상태 마커가 있을 때)

이 스킬이 게시한 리뷰 본문에는 `review_post.py`가 숨김 마커를 남긴다: 리뷰한 head SHA와 각 finding의 fingerprint(path+category+title 해시). 인라인 코멘트마다 `<!-- pr-inline-review:fp=... -->`가 붙어 있어 스레드와 finding을 짝지을 수 있다. 가장 최근 마커를 기준으로:

1. **증분 diff:** `git fetch origin <PR_HEAD> -q && git diff <marker.sha> FETCH_HEAD`. `marker.sha`가 head의 조상이 아니면(force-push·rebase) 증분은 믿을 수 없다 — 전체 리뷰로 돌아가고 그 사실을 `_summary`에 적는다.
2. **이전 finding마다 판정** (빠짐없이): `fixed`(코드로 확인, 고친 커밋 명시) / `open`(그대로) / `rebutted-accepted`(작성자 반박이 맞음) / `rebutted-rejected`(반박이 틀림, 근거 제시) / `outdated`(코드가 사라져 판정 불가). 작성자의 "Addressed in <sha>" 답글은 주장일 뿐이다 — 그 커밋의 코드를 읽고 판정한다.
3. **스레드 답글:** `fixed`·`rebutted-*`는 해당 스레드에 한두 문장으로 답한다(`gh api repos/<REPO>/pulls/<PR>/comments/<첫 코멘트 databaseId>/replies -f body=...`). 같은 지적을 새 코멘트로 다시 달지 않는다.
4. **새 finding:** 기본 절차는 증분 diff에서만 돈다(Step 3-A 스윕도 `--base <marker.sha>`). 그 위에 아래 "회차별 깊이"의 심화 패스가 더해진다. 증분이 새로 만든 문제는 finding에 `"introduced_by_increment": true`를 단다.
   **읽기 범위:** 증분이 건드린 UNIT, 이전 지적이 가리키는 범위, 그 판정에 필요한 호출부만 `Read(offset, limit)`로 읽는다. 이전 회차가 읽은 파일을 통째로 다시 읽지 않는다. 증분 밖을 다시 보는 일은 독립 발견 패스(`discovery: run`일 때)가 맡는다.

Before finalizing these dispositions and new findings, apply the shared gate's
"Repeated topics and stopping" and "Fix recommendations and closure" sections.
Distinguish a missed independent defect, the same cause with a changed symptom, a
fix-induced regression and an expanding requirement. Keep the same cause in its
existing thread and retain its prior fingerprint for the disposition; do not create
a new issue merely because its title or location changed. Distinct regressions
remain independently reportable. Keep a short working record for recurring issues,
reconstructed from threads and code when necessary; reconcile it only after neutral
discovery. This record is not an additional findings JSON object or marker field.
When the shared gate's recurrence triggers apply, invoke the sibling
[review-rediagnose](../review-rediagnose/SKILL.md) before another dependent fix
recommendation, regardless of severity or depth. Follow its fresh-agent Stage A
investigation before revealing fix history for Stage B, then reconcile the result
into the existing dispositions. Keep reports local and use normal candidate
verification and posting for resulting findings; no new JSON fields are needed.

Mark `fixed` only with evidence that the original failure path is corrected at the
current head and the nearby supported behavior remains intact. Cite the fixing
commit and test/reproduction result when practical, otherwise the concrete source
trace and execution limits. A moved symptom remains `open`; insufficient evidence
is `unverified`. A resolved thread or changed line alone does not establish closure.

5. Add a `_prior_findings` JSON entry with exactly one disposition per outstanding
   fingerprint. Use the latest marker's `issues`; for older markers without that
   field, take the union of their `findings`. Each disposition has `fingerprint`
   and `status`: `fixed`, `open`, `rebutted-accepted`, `rebutted-rejected`,
   `outdated`, `unverified`, or `withdrawn`. Use `withdrawn` when the earlier claim
   lacks a supported contract or material consequence; a code change is not needed.
   Closing as `fixed`, `rebutted-accepted` or `withdrawn` requires `evidence`
   identifying the code, contract or requirement that supports the decision.
   Other states remain unresolved
   and contribute to the verdict even when their inline comment is deduplicated.
   Keep `_summary` to the verdict, blockers and verification limits.

---

## 회차별 깊이

회차 = 이 PR에 이미 있는 상태 마커 수 + 1. `review_post.py`가 리뷰 본문의 마커로 직접 계산하고, 새 마커에 `round`를 기록한다.

| Round | Scope | Added analysis | Severity floor |
|---|---|---|---|
| 1 | Entire PR | Default passes, including REMOVED, DOC and DUP | None |
| 2 | Prior findings and increment; one discovery pass covers the PR | Independent discovery, callers two hops out, narrow tests | None |
| 3+ | Prior findings and increment | Callers two hops out, narrow tests and the stale-base merge on the increment; independent discovery only when `review_state.py` says `run` | None |

**Convergence comes from evidence and deduplication.** Report verified defects at
every severity in every round, including defects missed earlier. Keep taste-only
suggestions out of findings and answer repeats in their existing threads. Depth
controls investigation effort; the recorded round tracks published reviews only.
`introduced_by_increment` may describe provenance but does not change eligibility.

**2회차 심화 패스** (1회차 구조로는 보이지 않는 결함만 겨냥한다):
1. **Independent discovery.** Give a fresh-context subagent the pinned repository,
   PR/diff, repository rules and publicly recorded requirement context. Do not seed
   suspect symbols, previous candidates or bespoke spelling experiments. It runs
   the sweep and selects investigation paths. Reconcile with earlier findings after
   discovery; no findings is a valid result.
2. **호출부 2홉.** `sweep.py ... --caller-depth 2`로 UNITS의 `callers2`를 받아, 반환 형태·예외·전제조건이 바뀐 함수만 호출부의 호출부까지 읽는다.
3. **좁은 테스트 실행.** 바뀐 코드를 덮는 테스트 경로만 worktree에서 저장소가 정한 좁은 테스트 명령(AGENTS.md)을 lock 파일이 가리키는 패키지 관리자나 설치된 실행 파일로 돌린다(예: `uv.lock`이 있으면 `uv run pytest <경로>`, `node_modules/.bin/vitest run <경로>`). 다른 패키지 관리자는 설치부터 돌려 자기 lock 파일을 만들 수 있다. 원본 `node_modules`를 링크한 worktree에서는 lock 파일의 패키지 관리자도 부르지 않고 설치된 실행 파일(`node_modules/.bin/<도구>`)만 쓴다(아래 "린터 정책"). 실패는 근거가 확실한 finding이다(출력 일부를 explanation에 인용). 테스트 환경(예: `.env.pytest`, DB, `node_modules`)이 없어 못 돌리면 건너뛰고 `_summary`에 그렇다고 적는다. AGENTS.md가 돌리지 말라는 테스트(예: 외부 API를 호출해 과금되는 평가 테스트)는 돌리지 않는다.
4. **낡은 base의 머지 결과.** `origin/$BASE`가 head의 조상이 아니면 임시 worktree에서 시험 머지(`git merge --no-commit --no-ff origin/$BASE`)한 상태로 바뀐 UNIT을 머지된 코드 기준으로 다시 보고 좁은 검사를 돌린 뒤, 마지막에 `git merge --abort`로 되돌린다. 머지한 뒤에만 깨지는 것은 finding이고, 텍스트 충돌은 메모다.

**Round 3+:** run the unseeded discovery pass again only when `review_state.py`
prints `discovery: run`. That happens when the last reviewed head is not an
ancestor, the increment adds code files, or it changes 200 or more lines. The
measure is the last increment alone. Code that arrived after round 2 in several
small increments gets no neutral pass; each of those increments was covered by the
targeted checks of its own round.

A small fix is covered by these checks:
- re-run each prior finding's original failure path;
- the increment sweep;
- callers two hops out of the changed units;
- the narrow tests;
- the stale-base merge result (round 2 pass 4) when `origin/$BASE` is not an
  ancestor of the head.

A neutral pass over a few changed lines costs about as much as the rest of the round
and has repeated what the targeted checks found. State in `_summary` that discovery
was skipped and why. Add explicitly targeted passes only where sweep results or
changed contracts justify them, and label them as targeted rather than neutral. Reconcile by root cause before candidate verification.
If the same requirement attracts successive defensive fixes, apply the shared
gate's stopping rule before recommending another rewrite.
In particular, two fixes sharing a premise that fail the same behavioral check
trigger a test of that premise before a third recommendation. This changes the
investigation, not the severity floor or the obligation to report verified defects.

---

## Step 2. diff 수집 (게시 스크립트가 다시 파싱하므로 여기선 "읽기"용)

```bash
gh pr diff <PR> --repo <REPO>
HEAD_SHA=$(gh api repos/<REPO>/pulls/<PR> --jq .head.sha)   # Step 7의 --commit 값
```

`HEAD_SHA`는 이번 리뷰가 읽은 코드의 기준점이다. 리뷰 도중 작성자가 push하면 findings의 줄 번호가 다른 코드를 가리키게 되므로, 게시 스크립트가 이 값과 현재 head를 대조해 어긋나면 게시를 거부한다.

`+` 줄에 집중한다. `-` 줄은 스윕의 `== REMOVED ==`로 판정한다: 지운 가드·검사·테스트가 새 코드 어디서 다시 보장되는지 묻고, 없으면 그 보장이 있어야 할 new-file 줄에 finding을 단다.
> 좌표(line/side/position)는 절대 손으로 세지 않는다 — findings에는 **new-file 줄 번호만** 적고, 나머지는 `review_post.py`가 계산한다.

---

## Step 3. 소스 분석 (항상 정밀)

**클라우드보다 유리한 두 번째 이유: diff 텍스트만 보지 않는다.** 아래는 매 회차의 기본 절차다. 2회차부터는 "회차별 깊이"의 심화 패스가 더해진다.

브랜치 전략 먼저 결정:
```bash
CUR=$(git rev-parse --abbrev-ref HEAD); echo "PR head=<headRefName> / current=$CUR"
[ "$(git rev-parse HEAD)" = "$HEAD_SHA" ] && [ -z "$(git status --porcelain)" ] && echo same-branch
```
- **same-branch:** 로컬 `HEAD`가 Step 2의 `HEAD_SHA`와 같고 작업 트리가 깨끗할 때만이다. 브랜치 이름이 같아도 로컬 사본은 예전 커밋이거나 커밋하지 않은 수정을 담고 있을 수 있다. 그렇지 않으면 different-branch로 간다. Read 툴로 로컬 파일 직접 열람.
- **different-branch:** `git fetch origin <PR_HEAD> -q && git show origin/<PR_HEAD>:<path>` (파일 전체). call-site grep은 항상 로컬에서 가능.
  > **주의:** different-branch에서 `git diff --name-only <MB> HEAD`는 **현재 체크아웃 브랜치 기준**이라 사용 금지 — 변경 파일 목록은 Step 2의 diff(`+++ b/<path>`) 또는 스윕 출력에서 얻는다.

3-1. 변경 함수/클래스의 **주변 전체 컨텍스트**(hunk 밖 포함, 클래스/모듈 구조, import) 읽기.
3-2. **call-site 역추적**:
```bash
git grep -n -l -e "함수명" -e "클래스명"   # 추적 파일 전체, 언어 무관
```
타입 흐름 체크리스트:
- `isinstance(x, str)` / `if x` 필터 → 실제 caller가 다른 타입(UUID 등)을 넣을 수 있나?
- `json.dumps`↔`json.loads` 왕복 전후 타입이 바뀌나 (uuid.UUID→str)?
- in-memory 캐시 vs DB/Redis 로드 경로의 타입이 일치하나?

3-3. **기존 패턴 대조:** `git grep -n "pattern"` — 새 코드가 기존 패턴을 따르나, 불일치 추상화를 들여오나.
3-4. **Test gaps:** map changed behavior to relevant tests. Missing coverage is an
investigation lead; report a finding only with a consequential unverified behavior,
not merely an uncovered branch.
3-5. **외부 스토리지 값의 단위·타입을 주장하는 이슈**라면, 그 write 경로를 grep으로 확인한 뒤 리포트 (단위 오해 false-positive 방지).

정확성 밖의 네 관점. 코드가 맞아도 이 변경이 있어야 하는지, 이 모양이어야 하는지를 본다.

3-6. **변경 의도.** PR 본문·커밋 메시지·티켓이 말하는 목적과 diff가 하는 일이 맞는가. 설명 없는 변경(목적과 무관한 파일, 끼어든 리팩토링)은 "왜 이 PR에 있나"를 묻는 finding이다(AGENTS.md "One Issue Per PR"). 목적 대비 변경이 과하면 더 작은 대안을 한 줄로 제시한다. 의도를 지어내지 않는다 — 설명이 없으면 없다고 쓴다.
   **요구사항 대조.** 연결된 티켓이 있으면(PR 본문, 없으면 브랜치 이름) 완료 조건을 하나씩 충족·부분 충족·미충족으로 표시하고 충족하는 `file:line`을 단다. 티켓마다 체크리스트 하나다. PR이 충족한다고 한 조건을 못 채웠으면 티켓 문장을 인용한 finding이다. 티켓이 제외 범위로 둔 작업이 diff에 있으면 "왜 이 PR에 있나" finding이고, 티켓이 결정 대기로 둔 항목은 그 결론이 PR이나 티켓에 적혀 있어야 한다. 티켓 시스템에 접근할 수 없으면 본문을 요청하고, diff에서 요구사항을 추측하지 않는다.

3-7. **중복 수정.** 스윕의 `DUP-*` HIT를 판정하고, 같은 파일을 건드리는 열린 PR을 확인한다:
```bash
gh pr list --repo <REPO> --state open --json number,title,files \
  --jq '.[] | select(.number != <PR>) | "\(.number) \(.title): \([.files[].path] | join(" "))"'
```
변경 파일이 겹치는 PR은 본문을 읽어, 같은 문제를 이미 고치고 있으면 finding(MEDIUM, 두 PR 번호와 겹치는 지점)이다. 겹치기만 하면 충돌 가능성을 `_summary`에 한 줄로 남긴다.

3-8. **YAGNI 대 최적화.** 변경이 일반화(값이 하나뿐인 설정, 구현이 하나뿐인 추상화, 아무도 넘기지 않는 인자, 쓰이지 않는 확장 지점)나 최적화(캐시, 배치, 동시성, 사전 계산)를 들여오면 둘을 비교하는 finding을 쓴다. explanation은 세 가지를 담는다: 지금 치르는 비용(복잡도·읽는 사람의 부담·새 실패 경로), 얻는다는 이득과 그 근거(측정, 호출 빈도, 요구사항), 그리고 권고. 근거 없는 일반화는 YAGNI가 이긴다(저장소에 같은 취지의 규칙이 있으면 그것을 인용한다). 측정 없는 최적화는 막지 말고 수치를 요청한다. 반대로 단순한 쪽이 분명한 병목(루프 안 쿼리, 반복 I/O)을 만들면 최적화를 권한다. category는 `design`, 보통 MEDIUM/LOW.

3-9. **docstring·주석.** 스윕의 `DOC-*` HIT를 `reference/sweep-categories.md`대로 판정한다. 기준은 저장소의 주석 규칙이다. 저장소 규칙이 더 엄격하면(예: "주석은 기본적으로 쓰지 않는다") 그것을 따르고, 규칙이 없으면 다음을 기본으로 한다: 코드가 말하지 못하는 것(왜 이 방식인지, 고치면 깨지는 함정, 의존하는 외부 동작)만 한두 줄로 남기고, 고친 경위·이전 동작·제약을 알아낸 과정(측정치, 재현, 시도했다 버린 방법의 서술)·티켓 번호·시그니처 반복은 지운다. 저장소 규칙이 정한 길이를 넘으면 그것만으로 지적이고, 정한 길이가 없으면 길이는 단서일 뿐이다 — 지울 문장을 인용한다. Dockerfile, compose, Makefile 같은 빌드·배포 파일의 주석도 같은 기준으로 본다. 줄인 판본이 6줄 이하면 suggestion으로 단다. 이 변경이 쓰지 않은 기존 docstring은 대상이 아니다.

---

## Step 3-A. 기계적 sink 스윕 (내장 `scripts/sweep.py`) — 커버리지 강제

Discovery uses `scripts/sweep.py`, an entry point to the sibling
`code-review-sweep/sweep.py` and its canonical `patterns.toml`. Install both skills
together. Keep scanner changes and pattern changes in `code-review-sweep` only.

```bash
SKILL_DIR=<이 SKILL.md가 있는 디렉토리의 절대경로>

# same-branch: 현재 워킹트리가 곧 PR head
# uv run --script가 스크립트 메타데이터(Python 3.11+, tree-sitter, jedi)로 실행한다
uv run --script "$SKILL_DIR/scripts/sweep.py" --base "origin/$BASE"

# different-branch: 브랜치 전환 없이 PR head를 detached worktree로 materialize
git fetch origin <PR_HEAD> -q
WT=<worktree 경로>   # 아래 "worktree 위치" 참조
git worktree add --detach "$WT" FETCH_HEAD -q
MB=$(git merge-base "origin/$BASE" FETCH_HEAD)
( cd "$WT" && uv run --script "$SKILL_DIR/scripts/sweep.py" --base "$MB" )
```

The scanners and linters read working files. A base review requires those files
to match HEAD, and a staged review requires them to match the index. A mismatch
stops discovery; preserve local edits and review a clean target checkout instead.

> **worktree 위치는 에이전트가 정한다.** 사용자 메모리나 프로젝트 지침에 worktree 위치 규칙이 있으면 그대로 따른다. 없으면 다음 조건을 만족하는 경로를 고른다:
> - 세션이 끝나도 남는 위치. 세션 스크래치패드나 `mktemp` 같은 임시 디렉터리는 쓰지 않는다.
> - 공간이 넉넉한 위치. `/tmp`는 크기가 작거나 tmpfs(RAM)라서 가득 차기 쉽다. worktree 체크아웃에 스윕이나 `uv`가 만드는 `.venv`·캐시까지 쌓이면 리뷰 도중에 쓰기가 실패한다. `/tmp` 아래는 피하고, 새로 만들기 전에 `df -h <상위 디렉터리>`로 여유 공간을 확인한다.
> - PR 번호가 드러나는 예측 가능한 이름. 다음 세션에서도 찾을 수 있어야 한다.
>
> 같은 PR의 worktree가 이미 있으면(`git worktree list`로 확인) 새로 만들지 말고 그것을 갱신해 쓴다.
>
> **worktree는 스윕 뒤에도 지우지 않는다.** Step 3의 소스 열람, 게시 후 작성자와의 문답, 추가 커밋 재검증에 계속 쓴다. 삭제 여부는 Step 8에서 사용자에게 묻는다.

출력 네 섹션을 이렇게 소비한다:
- **`== HITS ==` / `== MANUAL ==`** — Step 4 이슈 후보의 출발점(각 행은 후보일 뿐, 반드시 Step 6에서 검증). 카테고리별 전수라 "빠뜨림"을 막는다. **행마다 무엇을 물을지는 `$SKILL_DIR/reference/sweep-categories.md`** 의 해당 카테고리 행을 본다(나온 카테고리만). HIT는 첫 행만이 아니라 전부 판정한다.
- **`== SWEPT-NONE ==`** — 스캔했고 후보가 없던 카테고리. 할 일 없음, 커버리지 기록에만 옮긴다.
- **`== UNITS ==`** — diff가 건드린 **모든 루틴**(Python=`ast`, TS/TSX=tree-sitter). 이게 "무엇을 읽을지"의 **바닥선**이다: 패턴이 침묵한 의도(intent) 버그에 닿는 통로. 각 UNIT을 `Read(file, offset, limit)`로 읽고 Step 4에서 finding 또는 "read, clean"으로 처리한다. `func`=함수 통째(데코 포함), `block`=거대 함수의 hunk 블록만(+`oversized-fn` 플래그=자체 finding 후보), `module`=모듈 레벨. `callees`/`callers`는 HIT/타입경계가 필요를 만들 때만 한 홉 확장. 2회차의 `--caller-depth 2`면 `callers2=파일(via 호출자)`가 붙는다.
- **`== REMOVED ==`** — For every deleted guard, validation call or test, name the
  invariant and where the new code preserves it. Matching text elsewhere or a test
  name returning does not prove preservation. Confirm moved code by reading its new
  context; report a finding only when the guarantee is actually lost.

**Coverage records stay local.** Record a verdict for every category, unit and
removed guard in a local artifact or console output. Do not publish coverage logs,
reviewer rosters or investigation checklists in `_summary`, even in collapsed blocks.
Publish only the verdict, blockers and material verification limits (AGENTS.md).

**린터 정책 (ruff / eslint).** ruff(Python)는 순수 정적 린트라 항상 돈다. **eslint(TypeScript)**는 트리의 `node_modules`(플러그인·파서·tsconfig)가 필요해 **local-only**다 — 스캔 트리에 `node_modules/.bin/eslint`가 있을 때만 자동 실행되고, 없으면 조용히 skip(경고 한 줄)된다. 그래서 worktree(리모트 PR)엔 `node_modules`가 없어 eslint는 기본 빠지고 regex·AST·dead-code·ruff는 정상 동작한다. eslint까지 돌리려면 원본 `node_modules`를 worktree에 심볼릭 링크한다. 그러면 `node_modules/.bin/eslint`가 보여 레인이 자동으로 돈다. 링크한 `node_modules`는 원본 체크아웃의 설치본 그 자체라, 그 worktree에서는 설치나 패키지 관리자 명령(`npm install`, `pnpm exec` 등)을 돌리지 않고 `node_modules/.bin/<도구>`를 바로 부른다. 패키지 관리자가 설치를 돌리면 원본 체크아웃의 의존성이 바뀐다 — 이 비용(설치본 공유·타입 정보 로딩)이 부담되면 그대로 skip하고 **TS 정밀 린트는 해당 레포 자체 리뷰 스킬(예: 저장소의 `pr-code-review`)에 맡긴다**.

The sibling `code-review-sweep` skill supplies discovery. Optional runtime lanes
(Ruff, ESLint, tree-sitter and Jedi) use the project environment and report missing
or failed scans explicitly. Posting coordinates are handled separately in Step 7.

---

## Step 4. 분석 기준 & false-positive 필터

Read `$SKILL_DIR/../code-review-sweep/finding-gate.md` before judging candidates.
This shared gate applies to every severity and category, including bug/regression.
It requires contract evidence, credible inputs, a material consequence and a
proportionate correction. Reproduction alone does not qualify a finding.
Category heuristics generate candidates only; the shared gate controls eligibility.
Apply its "Handling small corrections and hard-to-reverse changes" policy before
creating findings: fix authorized obvious cleanup, omit low-value advice, and lead
Merge Danger with concrete effects that code rollback cannot undo. If edits update
the PR, refresh its pinned head, affected evidence and posting anchors first.
Check existing threads by invariant, root cause and affected workflow before exact
fingerprint deduplication; a retitled version of the same claim stays in its thread.

### 우선순위 (AGENTS.md §Reviews)
1. 정확성(논리 버그·조건 오류·async·edge case) → 2. 동작 회귀 → 3. 보안(인증 우회·권한 bypass·null) → 4. 생명주기(트랜잭션 원자성·리소스 누수·phantom 상태) → 5. 누락 테스트 → 6. 타입 안전성 → 7. 확장성 → 8. 패턴 일관성 → 9. 스타일(LOW만).

설계 판단이 걸리는 finding(DB 모델 선택, hook vs transaction, ACL 위치, RAG lifecycle, state machine 등)은 `$SKILL_DIR/reference/patterns.md`의 해당 §를 근거로 삼는다.

### 올리는 기준 (전부 만족해야 finding)
1. **이 PR이 만든 문제다.** 기존 결함은 아래 "기존 결함"으로 따로 다룬다.
2. **영향받는 코드를 짚을 수 있다.** "다른 곳이 깨질 수도"는 근거가 아니다 — 깨지는 호출부를 `file:line`으로 댄다.
3. **실패 시나리오를 먼저 말할 수 있다.** 어떤 입력·상태에서 무엇이 잘못되는지. `explanation`의 첫 문장이 그 시나리오다. 특정 입력에서만 생기면 그 조건과, 심각도가 거기에 달렸다는 점을 적는다.
4. **작성자가 알았다면 고쳤을 문제다.** 의도된 동작 변경(PR 설명·커밋 메시지에 적힌 것)은 결함이 아니다.

PR이 충족한다고 한 요구사항을 충족하지 못한 경우(3-6의 요구사항 대조)는 깨지는 코드가 없어도 올린다. 그 동작이 있어야 할 줄에 달고 요구사항 문장을 인용한다.

### 올리지 않는 것
- ruff·mypy·eslint가 잡는 것 (스윕의 린트 레인 HIT는 예외 — 판정 대상).
- 코드에서 명시적으로 침묵시킨 규칙(`# noqa: X — 이유`, `# type: ignore[...]`)과 그 이유가 타당한 경우.
- diff 밖에 정의된 import·심볼의 존재를 의심하는 것 — 확인하고 말하거나 말하지 않는다.
- docstring·타입 힌트·주석 누락, "더 구체적인 예외 타입을 쓰라", 취향 차이의 리네이밍.
- Trust and realistic input rules apply to every category through the shared gate.
  Trusted configuration is not automatically valid; verify its producer and grammar.
  Security precedents: UUIDs are unguessable; resource leaks are lifecycle issues
  unless a specific security consequence is shown. Secret or PII logging is a finding.

### 기존 결함 (이 PR이 만들지 않은 진짜 버그)
버리지 않는다. 인라인으로 달지 않고 event에도 반영하지 않으며, `_summary`의 "기존 결함" 소절에 `file:line`과 한 줄 설명으로 남긴다. 이 PR의 새 코드가 그 결함에 의존하거나 결함을 악화시키면 그때는 이 PR의 finding이다.

### 보고 전 자기검증 (반드시)
- 이미 코드에서 처리됐나? (exists 체크·fallback·str() 변환 등)
- 이 경로가 실제 실행 가능한가?
- Step 1에서 이미 논의된 이슈인가?
- **근거 없는 칭찬 금지. 기본적으로 제안에 동의하지 않는다 (AGENTS.md).**

---

## Step 5. findings 초안 작성

Draft candidates as a list; Step 6 qualifies them before publication. Include a
`_summary` entry with **Summary** and **Merge Danger**, following the shared gate's
"Review summary and Merge Danger" section. Add a minimal diagram, diff sketch or
tree only when it helps explain the change. Put a blocking verdict first when needed.
The helper accepts this as free Markdown and appends the severity counts; no new
posting fields are needed. Include the overview even when no findings survive.

```json
[
  {"_summary": "**Resolve the notification deduplication defect before merge.**\n\n## Summary\nThe PR changes how OCR failure notifications are grouped.\n\n## Merge Danger\nCode rollback cannot remove duplicate notifications already persisted. The affected notification rows need cleanup; recovery has not been verified."},
  {
    "path": "src/app/notifications/service.py",
    "line": 142,
    "start_line": 138,
    "severity": "HIGH",
    "category": "bug",
    "title": "OCR 실패 알림이 ref_key=None으로 무한 누적",
    "explanation": "failed 루프가 document_uuid=None으로 호출 → ref_key=None → Postgres에서 매번 새 행 INSERT.",
    "suggestion": ["    ref_key = f\"document_ocr:{document_name}\"", "    await _upsert_notification(db, user_uuid, ref_key, ...)"]
  }
]
```

**규칙 (엄수):**
- `line` = **new-file 줄 번호** (diff의 `+`/컨텍스트 줄). position 계산 금지.
- `introduced_by_increment: true` is optional provenance for problems introduced
  since the last reviewed commit. It never changes severity eligibility.
- 여러 줄 교체는 `start_line`(같은 hunk 내, `line`보다 작거나 같음)만 추가. side는 기본 RIGHT.
- `suggestion`은 **교체 후 남길 줄들의 배열**. ` ```suggestion ` 펜스를 직접 쓰지 않는다 — 스크립트가 감싼다.
- **범위는 통째로 교체된다.** GitHub Apply는 `start_line`~`line` **전 줄을 삭제하고 suggestion 전체를 삽입**한다. 범위 안에서 유지할 줄도 suggestion에 반드시 포함한다 — 부분 교체에서 줄을 빠뜨리면 Apply가 그 줄을 지운다(스크립트가 범위보다 짧은 suggestion을 경고). 줄 삽입으로 suggestion 줄 수 > 범위 줄 수가 되는 건 정상.
- Suggestions require an unchanged RIGHT-only replacement range. LEFT or mixed-side
  anchors and any range fallback/snapping remove the suggestion automatically.
  Re-anchor and repeat the dry run, or describe the fix in `explanation`.
- suggestion 각 줄의 **들여쓰기는 실제 파일과 정확히 일치**시킨다 (스크립트가 첫 줄 들여쓰기 불일치를 경고로 잡아준다).
- 설계 변경이 필요해 one-click suggestion이 불가능하면 `suggestion`을 빼고 `explanation`에 방향만 서술.
- **suggestion은 Apply 한 번으로 문제가 완전히 해결될 때만** 단다. 6줄을 넘거나 여러 곳을 같이 고쳐야 하면 suggestion 대신 설명으로 쓴다 — 절반만 고치는 Apply 버튼은 "고쳤다"는 착각을 만든다.
- **위키 인용은 `[[Page]]` / `[[라벨|Page]]` 로 쓴다.** GitHub 은 이 문법을 위키 안에서만 해석해서 PR 코멘트에는 그냥 글자로 남는데, `review_post.py` 가 게시 전에 `https://github.com/OWNER/REPO/wiki/Page` 로 펴 준다. `#앵커`도 따라간다. 코드 펜스와 인라인 코드 안은 건드리지 않으니 이 문법 자체를 설명할 때도 안전하다. 로컬에 `wiki/` 클론이 있으면 없는 페이지를 경고로 알려준다(링크는 그대로 붙는다).
- `category`: security | bug | regression | lifecycle | type-safety | extensibility | pattern | style

> diff **밖** 줄을 고쳐야 하면 suggestion 대신 `explanation`에 `Before/After` 코드블록으로 안내한다 (해당 줄은 인라인 앵커가 불가하므로).

---

## Step 6. 검증 게이트  ← 게시 전 false-positive 제거 (품질의 핵심)

For every candidate, record two axes from the shared gate: factual validity and
ACTIONABLE / NOT_ACTIONABLE / NEEDS_DECISION. Independently check recorded intent,
realistic input production, supported-workflow impact and correction cost. Only
CONFIRMED + ACTIONABLE becomes a finding; factual truth alone is insufficient.
If sources conflict or repeated fixes keep broadening the same requirement, pause
that fix chain and identify the decision needed. Do not invent more input grammar.
Use the shared fix criteria for suggestions too: recommend the smallest complete
correction at the demonstrated owner. Omit an unverified patch suggestion rather
than hiding an unknown cause behind another guard; the confirmed finding can remain.

**초안을 그대로 올리지 않는다.** Step 5의 후보 전체를 한 번에 놓고, 각 항목을 **적대적으로 다시 검증**한다. "내가 지적한 게 진짜 문제인가"를 스스로 반박해 보는 단계다. 리뷰봇 신뢰를 가장 크게 깎는 게 그럴듯하지만 틀린 지적이므로, 이 게이트가 체감 품질을 좌우한다.

각 후보에 대해 아래를 실제 코드(Step 3에서 읽은 소스·호출부)와 대조해 판정한다:

1. **진짜 버그인가?** — 주장한 실패 시나리오가 실제로 성립하는가. 구체적 입력/상태 → 잘못된 출력/크래시로 이어지는 경로를 댈 수 있나. 시나리오 자체를 못 대면 후보가 아니다 → **드롭**. (시나리오는 있는데 가드 유무를 증명·반증 못 한 경우는 드롭이 아니라 6-2의 "확인 불가"다.)
2. **이미 처리됐나?** — 상위/하위에 exists 체크·fallback·try/except·타입 변환·기본값이 이미 있나. 있으면 → **드롭**.
3. **실행 경로가 도달 가능한가?** — dead code·불가능한 분기·호출되지 않는 함수면 → **드롭 또는 LOW 강등**.
4. **이미 논의됐나?** — Step 1의 기존 코멘트/반응과 중복이면 → **드롭**.
5. **근거 있는 심각도인가?** — 정확성/보안/생명주기 근거 없이 취향·스타일이면 → **LOW 강등 또는 드롭**. (AGENTS.md: 근거 없는 동의·지적 금지)
6. **suggestion이 실제로 맞나?** — 제안 코드가 컴파일/동작하고 주변 들여쓰기·시그니처와 일치하나. 어긋나면 → suggestion 제거하고 `explanation`만 남김.

### 6-1. 독립 검증 (CRITICAL / HIGH / category=security는 필수)

위 1~6은 같은 맥락에서 자기 결론을 다시 보는 것이라 확증 편향을 피하기 어렵다. 그래서 심각도 높은 후보는 **맥락을 공유하지 않는 검증 서브에이전트**(Agent 도구, 후보마다 하나, 여러 건이면 한 메시지에서 병렬)에 넘긴다. 넘기는 것은:
- Provide the recorded PR intent and contract sources, claimed failure scenario,
  relevant ranges and pinned review tree. A verifier checks both factual validity
  and actionability; giving it a candidate is targeted verification, not a neutral
  discovery pass.
- 넘기지 않는 것: 내 추론 과정, 내가 확신하는 이유. 검증자가 결론에 끌려가지 않게 하려는 것이다.

Require CONFIRMED / REFUTED / UNVERIFIABLE with source citations, plus ACTIONABLE /
NOT_ACTIONABLE / NEEDS_DECISION with contract evidence, input realism, consequence
and correction cost. The verifier reads only and spawns no agents. It may confirm
the behavior while concluding that no fix is warranted.

### 6-2. 판정 반영

| 판정 | 처리 |
|------|------|
| CONFIRMED + ACTIONABLE (or both gates passed locally for MEDIUM/LOW) | Keep in `findings.json`. |
| NOT_ACTIONABLE | Keep the reason local; withdraw any earlier claim with evidence rather than forcing a code change. |
| NEEDS_DECISION | State the specific contract conflict or requirement question; pause that fix chain. |
| 반증됨 — 가드가 있거나 도달 불가함을 **코드로 보였다** | 드롭. 반증 없이 의심만으로는 드롭하지 않는다. |
| UNVERIFIABLE with credible material risk | Keep out of inline findings; state the missing evidence as a verification limit. Unsupported artificial cases stay local. |

**살아남은 항목만** 최종 `findings.json`으로 파일에 쓴다. 이게 모델의 유일한 산출물이다.
- If no new findings survive, keep an empty list plus `_summary` and any required
  `_prior_findings` dispositions. The default event is COMMENT unless an unresolved
  HIGH/CRITICAL still requires changes. A summary review records the reviewed head;
  this tool never automatically approves a PR.
- 억지로 개수를 채우지 않는다. 확신하는 것만 남긴다.

---

## Step 7. 게시 / dry-run  ← 스크립트가 전부 처리

findings를 파일로 저장한 뒤:

```bash
# dry-run (콘솔만, 게시 안 함)
uv run --no-project python "$SKILL_DIR/scripts/review_post.py" --repo <REPO> --pr <PR> --commit "$HEAD_SHA" --findings findings.json --dry-run

# 실제 게시
uv run --no-project python "$SKILL_DIR/scripts/review_post.py" --repo <REPO> --pr <PR> --commit "$HEAD_SHA" --findings findings.json
```

스크립트가 하는 일 (모델은 관여하지 않음):
- **게시 전 확인:** PR head가 `--commit`과 다르면(리뷰 중 push) 게시를 거부한다(exit 3, dry-run은 경고). 이때는 새 head로 Step 2부터 다시 한다 — 증분이면 Step 1-R 방식으로. PR이 OPEN이 아니어도 거부한다. 리뷰는 그 커밋(`commit_id`)에 고정해 게시한다.
- diff를 파싱해 각 finding의 `line/side/start_line`을 **검증** → diff 밖이면 **±10줄 이내만** 최근접 줄로 스냅, 그보다 멀면 skip (어디에 달지는 모델의 판단이므로 스크립트가 임의 이동하지 않는다 — skip 사유를 보고 모델이 재앵커).
- `_summary`·`title`·`explanation` 의 `[[Page]]` 를 위키 URL 로 변환(`--no-wiki-links` 로 끄고, 위키가 딴 데 있으면 `--wiki-base`).
- 심각도 SVG 배지(Gemini식 `![HIGH](...gstatic...)`) + `**[SEV] category** — title` 접두어와 ` ```suggestion ` 펜스를 자동 부착. 리뷰 본문 = 모델의 `_summary` markdown + 스크립트의 심각도 집계표.
- Default event: unresolved CRITICAL/HIGH in new or prior findings means
  REQUEST_CHANGES; otherwise COMMENT. Deduplication only removes repeated inline
  comments. `--event REQUEST_CHANGES|COMMENT` explicitly overrides the verdict.
- **자기 PR이면** REQUEST_CHANGES를 COMMENT로 바꾼다. GitHub이 자기 PR의 REQUEST_CHANGES를 422로 거부하기 때문이다(예전에는 이 때문에 배치가 실패해 코멘트가 낱개로 흩어졌다). 머지 차단 의도는 `_summary` 첫 줄에 적는다.
- 인라인으로 달지 못한(skip된) finding은 리뷰 본문 "인라인에 달지 못한 지적" 소절에 내용째 싣는다 — 집계표 숫자로만 남지 않는다.
- 리뷰 본문 끝에 상태 마커(리뷰한 head SHA + finding fingerprint 목록 + 회차)를, 인라인 코멘트마다 fingerprint 마커를 숨겨 붙인다. 다음 라운드의 Step 1-R이 이것을 읽는다.
- **Round policy:** read markers to determine the round and deduplicate repeated
  inline findings. Keep unresolved verified behavioral defects reportable at any
  severity or depth; completed minor cleanup belongs in one summary, not new threads.
  `--round` corrects recorded round metadata; `--fresh` deliberately starts a new
  review without prior-state tracking. Do not use it to bypass unresolved findings.
- **line 기반 단일 배치**로 `/pulls/{pr}/reviews`에 1회 게시 (position 안 씀).
- 배치 실패 시 **개별 코멘트 폴백** — 앵커 하나가 깨져도 나머지는 살린다.
- With no inline comments, post a summary review carrying the verdict and state
  marker, including when all findings were skipped or there are no new findings.
  Dry-run prints the same posting decision.
- dry-run·게시 모두 콘솔에 이슈 목록·skip·좌표 보정 경고(들여쓰기 불일치 포함)를 출력.

게시 후 스크립트가 출력한 리뷰 URL을 사용자에게 전달한다.

---

## Step 8. worktree 정리 여부 확인 (different-branch일 때만)

게시한다고 리뷰가 끝나지는 않는다. 작성자 답변, 반박 검증, 추가 커밋 재리뷰가 이어지고, 그때마다 worktree를 다시 만들면 fetch와 셋업을 반복해야 한다. 그래서 **worktree를 임의로 지우지 않는다.**

- 리뷰 URL을 전달할 때 worktree 경로(`$WT`)를 함께 알리고, **지울지 사용자에게 묻는다.** 기본값은 유지다.
- 사용자가 삭제를 승인했을 때만 `git worktree remove "$WT" --force`를 실행한다.
- 유지하는 동안 작성자가 새 커밋을 올리면 같은 worktree에서 갱신한다: `git fetch origin <PR_HEAD> -q && git -C "$WT" checkout --detach FETCH_HEAD -q`

---

## 요약 흐름

```
review_state(상태 · 증분 · 스레드 · discovery 판정 한 번에; 문제 있으면 setup_check) → 가이드 로드(base 판본) → (마커 있으면 재리뷰 1-R, 증분 범위만 읽기)
   → diff 수집 + HEAD_SHA 고정
   → sweep.py(HITS/MANUAL 후보 + REMOVED + UNITS 읽기 바닥선) → 소스 정밀 분석
     + 의도·중복·YAGNI 대 최적화·docstring → (2회차+) 심화 패스 → findings 초안
   → ★검증 게이트: 자기검증 + HIGH 이상은 독립 검증 서브에이전트★
   → 확인됨=findings.json / 미확인·기존 결함·커버리지=_summary
   → review_post.py --commit $HEAD_SHA --dry-run (anchors, prior dispositions, deduplication) → publish
   → (different-branch) worktree 유지, 삭제 여부는 사용자에게 확인
```

두 축의 분업: **발견(discovery)** = `sweep.py`가 결함 범주 전수 + 읽을 루틴 열거로 커버리지를 강제하고, **게시(posting)** = `review_post.py`가 좌표·suggestion·API·event를 결정적으로 처리한다. 모델은 그 사이에서 **판단**(findings.json)만 만든다.
