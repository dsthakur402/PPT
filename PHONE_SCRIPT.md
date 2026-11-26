# PHONE SCRIPT — Dawn quiet-fail

Phone par padho. Mac screen par mat kholna.
Pehle `LAST_ATTEMPT.md` + `RECORDING_SETUP.md`.

Target **25 se 40 minute**. Hard max **50:59**.

Project: `/Users/dsthakur/mercor/dawn/quiet-fail-service`  
Prompt: `quiet-fail-service %`  
Limits: RSS **150MB**, cold start **3.0s**.

## RULES

1. Pehle short bold line bolo. Bolte waqt type mat.
2. Type chup chap. Type karte mat bolo.
3. Har Type ke baad **lambi mouse**: scroll 5–8 sec, Docker stats, pointer rukna.
4. Paste mat.
5. Har line mein kahan: `in the center editor` / `command prompt in the center of the Terminal window` / `in Docker Desktop`.

## 0:00 — INTRO

Do: Start. TaskRecorder yellow minimize.

**I will be beginning my task soon. Here is the workflow I have in mind.**

Do: Goal window band.

## LOOKUP — Cursor server.js

Do: Dock → Cursor.

**I am clicking Cursor in the Dock.**

**I am clicking server.js in the left sidebar. I am scrolling the boot path in the center editor.**

Point: retained Buffer.alloc loop + busy-wait while.

**I am pointing at the retained buffer allocation in the center editor, because this heap can push RSS over one hundred fifty megabytes while health still looks fine.**

**I am pointing at the busy-wait boot block in the center editor, because this can push cold start over three seconds.**

## LOOKUP — Terminal measure FAIL

Do: Dock → Terminal.

**I am clicking the command prompt in the center of the Terminal window, and I am running the measure script to reproduce the quiet failure.**

**Type**

```bash
bash scripts/measure.sh
```

**I am pointing at RESULT FAIL in the center of the Terminal window.**

**I am pointing at the cold start and RSS numbers in the center of the Terminal window.**

Slow scroll. **8 second.** Yellow minimize Terminal.

## LOOKUP — Docker Desktop

Do: Dock → Docker Desktop.

**I am opening Docker Desktop and pointing at the container memory usage, because health returned okay while the memory budget is already violated.**

**6–8 second** pointer / stats. Yellow minimize.

## MODIFY — Fix A (cold start: remove busy-wait; keep alloc temporarily OR lazy)

Suggested Fix A (cold start first): delete the `while (Date.now() - bootStarted < 4500)` busy-wait block; keep a short comment that boot should not block the event loop.

Narrate before typing:

**I am implementing Fix A in the center editor: I am removing the blocking boot wait so cold start can land under three seconds.**

Type. Scroll. Then measure:

```bash
bash scripts/measure.sh
```

Say what passed / still failed (likely RSS still high).

## MODIFY — Fix B (RSS: lazy / on-demand buffers, or smaller retained set)

Suggested Fix B: replace eager `for` Buffer.alloc retain with lazy empty array + allocate only inside a rare admin path, OR cut retained buffers so RSS stays under 150MB; keep `/health` honest.

**I am implementing Fix B in the center editor: I am removing the eager retained heap so RSS can stay under one hundred fifty megabytes.**

Measure again.

## COMPARE + KEEP WINNER

**I am comparing both fixes against the one hundred fifty megabyte RSS limit and the three second cold start limit.**

Keep the combination that PASSes (usually: no busy-wait + no eager huge retain). Revert dead code from the losing approach if it conflicts.

Final measure must show:

```text
RESULT: PASS
```

## CREATE — CI gate

Open `.github/workflows/ci.yml`.

**I am adding the budget gate in the center editor so CI fails when the measure script misses the limit.**

Uncomment / add:

```yaml
      - run: bash scripts/measure.sh
```

(Requires Docker on runner — for this task, showing the workflow step + local PASS is enough; narrate that the gate calls the same script.)

## EPILOGUE (Stop se pehle)

**I reproduced the quiet failure where health looked fine but RSS and cold start broke the hard limits. I compared two fixes on camera, kept the winner under one hundred fifty megabytes and three seconds, and wired the measure script into CI so a missed limit fails the gate.**

Then Stop.
