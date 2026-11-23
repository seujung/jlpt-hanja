# 오늘 학습 오답 노트 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 오늘 학습 본 회차가 끝나면 오답 노트 단계로 넘어가고, 틀린 항목은 맞힐 때까지 다시 출제합니다.

**Architecture:** `renderToday()` 안의 `repeats` 배열을 커서로 소비하는 큐로 바꿉니다. 재출제에서 틀린 문항은 큐 뒤로 다시 넣고, 큐가 비면 `finish()`를 부릅니다. 저장 형식과 복습 큐 규칙은 바꾸지 않습니다.

**Tech Stack:** 빌드 없는 정적 앱(`app.js`), `node:test`, Playwright(WebKit) e2e.

**Spec:** `docs/superpowers/specs/2026-11-23-today-wrong-note-design.md`

## Global Constraints

- 재출제 답은 계속 `srsAnswer(key, ok, { repeat: true })`로 반영합니다. 맞히면 상자 2, 틀리면 상자 1입니다.
- `hz_srs`, `hz_new_today` 등 저장 키를 새로 만들지 않습니다.
- 재시도 횟수 상한을 두지 않습니다.
- 결과 통계(`res`)는 본 회차 기준을 유지합니다.
- 코드 주석과 커밋 메시지는 저장소 관례대로 한국어로 씁니다.
- 테스트 명령은 `npm test`, `npm run e2e`입니다.

## Review Focus

- 오답 노트에서 같은 문항을 계속 틀릴 때 큐가 무한히 늘어나지 않는가. 틀려도 남은 개수는 그대로여야 합니다. (Task 1 시나리오 O)
- `모르겠어요`로 틀린 항목도 오답 노트에 들어가는가. (Task 1 시나리오 O)
- 결과 화면의 `note`에 오답 노트 문구가 본 회차 오답이 있을 때만 붙는가. (Task 1 시나리오 O)
- 본 회차에서 모두 맞히면 오답 노트를 건너뛰는가. `repeats`가 비어 있으면 `finish()`로 바로 갑니다. (Task 1 Step 4의 기존 e2e 시나리오로 확인)

---

### Task 1: 오답 노트 단계

**Files:**
- Modify: `app.js:1452-1488` (`renderToday`의 `repeats`·`draw`·`finish`)
- Test: `tests/e2e/today.e2e.cjs:190-232` (시나리오 H), 파일 끝에 시나리오 O 추가

**Interfaces:**
- Consumes: `questionFor(key)`, `srsAnswer(key, ok, opts)`, `sessionResult(host, res, rest, o)`, `questionCard(host, q, o)` — 기존 함수 그대로입니다.
- Produces: 없음. 화면 내부 상태만 바뀝니다.

- [ ] **Step 1: 실패하는 e2e 테스트를 추가한다**

`tests/e2e/today.e2e.cjs`의 시나리오 H에서 머리말 기대값을 바꿉니다.

```js
assert(/오답 노트/.test(await page.textContent(".qpos")), "repeat header");
```

시나리오 N 뒤에 시나리오 O를 추가합니다.

```js
await scenario("O", async () => {
  // 오답 노트: 한 번 더 틀린 항목이 맞힐 때까지 다시 나오고, 결과에 시도 횟수가 표시된다
  const { ctx, page, errors, ls } = await open({
    hz_target: "N5", hz_exam: ymd(now + 30 * DAY), hz_srs_migrated: 1,
    hz_srs: { "h:0001": { b: 3, due: 0, n: 0 }, "h:0002": { b: 3, due: 0, n: 0 } },
    hz_new_today: { day: ymd(now), n: 999 }
  });
  await page.click('[data-view="today"]');
  await page.waitForSelector(".card.q");
  assert(/1 \/ 2/.test(await page.textContent(".qpos")), "two review questions");
  const ANS = { "一": ["한 일", "훈독 ひと · 음독 いち"], "二": ["두 이", "훈독 ふた · 음독 に"] };
  const KEY = { "一": "h:0001", "二": "h:0002" };
  const answer = async ch => {
    for (const a of ANS[ch]) await page.locator(`.opt[data-v="${a}"]`).click();
    await page.click(".qfoot .btn.pri");
  };
  // 복습 순서는 섞이므로 첫 문항은 포기하고, 둘째 문항은 정답을 고른다
  const bad = (await page.textContent(".card.q .big")).trim();
  await idkNext(page);
  const good = (await page.textContent(".card.q .big")).trim();
  await answer(good);
  await page.waitForSelector(".card.q");
  assert(/오답 노트 · 남은 1개/.test(await page.textContent(".qpos")), "wrong note header: " + await page.textContent(".qpos"));
  assert(/맞힐 때까지/.test(await page.textContent(".card.q")), "guide text");
  // 오답 노트에서 한 번 더 틀리면 같은 항목이 다시 나온다
  assert((await page.textContent(".card.q .big")).trim() === bad, "wrong-note item is the missed one");
  await idkNext(page);
  await page.waitForSelector(".card.q");
  assert((await page.textContent(".card.q .big")).trim() === bad, "same item asked again");
  assert(/남은 1개/.test(await page.textContent(".qpos")), "queue length stays 1");
  await answer(bad);
  assert(/오답 노트 1개를 모두 맞혔습니다\(2회\)/.test(await page.textContent("#app")), "result note");
  const srs = await ls("hz_srs");
  assert(srs[KEY[bad]].b === 2, "wrong then right → box 2: " + JSON.stringify(srs[KEY[bad]]));
  assert(srs[KEY[good]].b === 4, "right in main round → box 4");
  assert(!errors.length, errors.join("; "));
  await ctx.close();
});
```

- [ ] **Step 2: 테스트가 실패하는지 확인한다**

Run: `npm run e2e`
Expected: 시나리오 H가 `repeat header`에서, 시나리오 O가 `wrong note header`에서 FAIL합니다. 나머지는 ok입니다.

- [ ] **Step 3: `renderToday`의 오답 노트 로직을 구현한다**

`app.js:1452`부터 `app.js:1488`까지를 아래 동작으로 바꿉니다.

```js
const repeats = [], res = [];
let i = 0, phase = "main", retryN = 0, wrongN = 0, guideShown = false;
const list = () => phase === "main" ? main : repeats;
function draw() {
  const cur = list()[i];
  const showGuide = phase === "repeat" && !guideShown;
  if (showGuide) guideShown = true;
  questionCard(host, cur.q, {
    head: phase === "main"
      ? `오늘 학습 · ${i + 1} / ${main.length}${cur.isNew ? " · 새 항목" : ""}`
      : `오답 노트 · 남은 ${list().length - i}개`,
    guide: showGuide ? "틀린 항목입니다. 맞힐 때까지 계속 다시 나옵니다." : undefined,
    onBack: () => go("home"), backLabel: "← 개요", progress: i / list().length, dontKnow: true,
    tag: cur.isNew ? "NEW" : "",
    onAnswer: (ok, picks) => {
      trackPicks(picks);
      if (phase === "repeat") {
        retryN++;
        srsAnswer(cur.q.key, ok, { repeat: true });
        if (!ok) repeats.push({ q: questionFor(cur.q.key) || cur.q, isNew: false });
      } else {
        res.push({ q: cur.q, ok, picks });
        if (cur.isNew) { srsFirstLook(cur.q.key, ok); bumpNewToday(); } else srsAnswer(cur.q.key, ok);
        if (!ok) { wrongN++; repeats.push({ q: questionFor(cur.q.key) || cur.q, isNew: false }); }
      }
      refreshSidebar();
    },
    nextLabel: "다음 ▶",
    onNext: () => {
      i++;
      if (i < list().length) return draw();
      if (phase === "main" && repeats.length) { phase = "repeat"; i = 0; return draw(); }
      finish();
    }
  });
}
function finish() {
  const more = todayPlan(), left = more.due.length + more.fresh.length;
  const wnote = wrongN ? `오답 노트 ${wrongN}개를 모두 맞혔습니다(${retryN}회). ` : "";
  sessionResult(host, res, [], {
    note: wnote + (left ? `오늘 남은 학습 ${left}개.` : "오늘 학습 완료 🎉") +
      " 맞힌 항목은 다음 복습까지 간격이 늘어납니다(10분 → 1일 → 3일 → 7일 → 14일 → 30일 → 60일). 처음 보고 맞힌 항목은 7일 뒤에 한 번 더 확인합니다.",
    buttons: left ? [[`계속하기 (${left})`, "pri", () => go("today")], ["개요", "ghost", () => go("home")]] : [["개요", "pri", () => go("home")]]
  });
}
```

핵심은 `i`를 재출제 단계에서 0으로 되돌리지 않는 것입니다. 틀린 문항은 큐 뒤에 붙고 커서는 앞으로만 갑니다. `questionCard`의 `guide` 옵션은 기존 필드입니다(`app.js:497`).

- [ ] **Step 4: 테스트가 통과하는지 확인한다**

Run: `npm test && npm run e2e`
Expected: 단위 테스트 전부 통과, e2e `all ok`.

- [ ] **Step 5: 커밋한다**

```bash
git add app.js tests/e2e/today.e2e.cjs
git commit -m "오늘 학습 오답 노트에서 맞힐 때까지 다시 출제

회차 끝 재출제는 한 번만 돌고 끝났습니다. 재출제에서 또 틀린 항목은
10분 뒤 복습으로만 돌아왔습니다. 오답 노트 단계를 두고, 틀린 문항을
큐 뒤에 다시 넣어 모두 맞힐 때까지 이어서 냅니다. 결과 화면에는 오답
노트 항목 수와 시도 횟수를 표시합니다.

Co-Authored-By: Claude Code <noreply@anthropic.com>"
```

### Task 2: README 문구

**Files:**
- Modify: `README.md:10`

**Interfaces:**
- Consumes: 없음.
- Produces: 없음.

- [ ] **Step 1: 문구를 바꾼다**

`README.md` 10번 줄의 "회차 안에서 틀린 문제는 회차 끝에 한 번 더 나옵니다."를 아래로 바꿉니다.

```
회차 안에서 틀린 문제는 회차 끝 오답 노트에서 맞힐 때까지 다시 나옵니다.
```

- [ ] **Step 2: 문서에 남은 표현이 없는지 확인한다**

Run: `grep -n "한 번 더 나옵니다" README.md`
Expected: 출력 없음.

- [ ] **Step 3: 커밋한다**

```bash
git add README.md
git commit -m "README에 오답 노트 동작 반영

Co-Authored-By: Claude Code <noreply@anthropic.com>"
```
