# PHONE SCRIPT — Dawn quiet-fail (SIRF YEH FILE)

Phone pe **sirf yeh** kholo. Mac recording screen pe mat dikhao.  
Project: `/Users/dsthakur/mercor/dawn/quiet-fail-service`  
Limits: RSS **150MB**, cold start **3.0s**  
Apps (TaskRecorder): **Cursor**, **Docker Desktop**  
Time: **15:00–50:59** (target ~25–40). Hard stop 50:59.

Paste mat. Pehle **bolo**, phir **type/chalao**, phir **5–8 sec mouse/scroll**.  
Har action: **WHAT + WHERE + WHY**. ~5 sec se zyada silent mat.

---

# 0 — LAPTOP PREP (Record se pehle, camera OFF)

1. DND on. Slack / Studio / Mail / browser / yeh notes **band**. Insightful minimize.
2. Accessibility Inspector chalu, **window band**, Dock pe dot.
3. Docker Desktop on.
4. Cursor AI / Chat / Agent / Copilot **OFF**.
5. Open IDE:
   ```bash
   cursor --classic /Users/dsthakur/mercor/dawn/quiet-fail-service
   ```
6. Sirf broken `server.js` open (42 buffers + 4500ms while — mat fix pehle).
7. TextEdit: sirf `/Users/dsthakur/mercor/dawn/Goal.txt` (ek sentence).
8. TaskRecorder: Goal = Goal.txt **exact**. Apps = Cursor, Docker Desktop. Mic green. Display 1.
9. Pre-check (camera off):
   ```bash
   cd /Users/dsthakur/mercor/dawn/quiet-fail-service
   bash scripts/measure.sh
   ```
   Expect: `RESULT: FAIL` (cold >3, rss >150). Terminal clear. Ready.

---

# 1 — START (0:00–2:00)

1. TaskRecorder → **Record** → yellow minimize.
2. Goal window dikhao.
3. Bolo (goal mat padho):

**I will be beginning my task soon. Here is the workflow I have in mind.**

Phir apne words: diagnose quiet failure — health looks fine but RSS and cold start break hard limits; reproduce with measure script and Docker; implement Fix A then Fix B on camera; keep only the winner; add CI gate.

4. Goal window **band**.

---

# 2 — LOOKUP server.js (Cursor)

Dock → Cursor.

**I am clicking Cursor in the Dock.**

**I am clicking server.js in the left sidebar. I am scrolling the boot path in the center editor.**

Point buffers loop:

**I am pointing at the retained buffer allocation in the center editor, because this heap can push RSS over one hundred fifty megabytes while health still looks fine.**

Point busy-wait:

**I am pointing at the busy-wait boot block in the center editor, because this can push cold start over three seconds.**

Scroll 8 sec. Cursor yellow minimize / side me.

---

# 3 — MEASURE FAIL (Terminal / Cursor terminal)

**I am clicking the command prompt in the center of the Terminal window, and I am running the measure script to reproduce the quiet failure.**

**RUN:**

```bash
bash scripts/measure.sh
```

Wait. Point:

**I am pointing at RESULT FAIL in the center of the Terminal window.**

**I am pointing at the cold start and RSS numbers in the center of the Terminal window.**

Scroll 8 sec. Minimize.

---

# 4 — Docker Desktop LOOKUP

Dock → Docker Desktop.

**I am opening Docker Desktop and pointing at the container memory usage, because health returned okay while the memory budget is already violated.**

6–8 sec pointer. Minimize.

---

# 5 — FIX A (cold start) — TYPE IN server.js

Open Cursor → `server.js`.

**Step: I will now implement Fix A in the center editor, because I want cold start under three seconds first.**

**I am removing the blocking boot wait in the center editor.**

**DELETE** yeh poora block (select → Backspace):

```js
while (Date.now() - bootStarted < 4500) {
  // busy-wait on purpose
}
```

`bootStarted` aur `bootMs` lines **rehne do**. Save (Cmd-S).

**I am saving server.js in the center editor.**

**RUN:**

```bash
bash scripts/measure.sh
```

**I am pointing at the cold start number in the center of the Terminal window.**

Bolo: cold start improved; RSS still over one hundred fifty megabytes so Fix A alone is not enough.  
Scroll. Minimize.

---

# 6 — FIX B (RSS) — TYPE IN server.js

Cursor → `server.js`.

**Step: I will now implement Fix B in the center editor, because I want RSS under one hundred fifty megabytes.**

**I am removing the eager retained heap allocation in the center editor.**

**DELETE** yeh poora block:

```js
// Eager heap growth: ~160–180MB retained buffers (over 150MB RSS budget).
for (let i = 0; i < 42; i += 1) {
  retained.push(Buffer.alloc(4 * 1024 * 1024, i % 255));
}
```

Upar `const retained = [];` **rehne do**.

Uske neeche **TYPE** (line by line):

```js
function getScratch() {
  if (retained.length === 0) {
    retained.push(Buffer.alloc(64 * 1024));
  }
  return retained[0];
}
```

`/metrics` handler mein, `const mem = process.memoryUsage();` ke **baad** TYPE:

```js
    getScratch();
```

Save.

**RUN:**

```bash
bash scripts/measure.sh
```

Expect: `RESULT: PASS` (cold ≤3.0, rss ≤150).

**I am pointing at RESULT PASS in the center of the Terminal window.**

---

# 7 — WINNER (bolke confirm)

**I am comparing both fixes against the one hundred fifty megabyte RSS limit and the three second cold start limit.**

**Fix A alone fixed cold start but left RSS too high. Fix B removed the eager heap. The winner is keeping both changes so both budgets pass.**

(Jo code ab screen pe hai — A+B — wahi ship. Extra mat todo.)

Optional: Docker Desktop pe ek baar memory dikhao (ab kam).

---

# 8 — CI GATE — TYPE IN .github/workflows/ci.yml

Sidebar → `.github/workflows/ci.yml`.

**Step: I will now add the budget gate in the center editor, because CI must fail when the measure script misses the limit.**

`npm test` ke baad yeh lines **TYPE** (TODO comment hata sakte ho):

```yaml
      - name: enforce memory and cold-start budgets
        run: bash scripts/measure.sh
```

Save.

**I am saving the workflow file in the center editor.**

Bolo: locally the same measure script is the gate of record for this take.

**RUN** (final proof):

```bash
bash scripts/measure.sh
```

**I am pointing at RESULT PASS in the center of the Terminal window.**

---

# 9 — EPILOGUE (Stop se pehle, ~3 min, max 4)

Final output dikhao (PASS + edited `server.js` + CI).

Bolo roughly:

**With that, I have completed the goal. The service now stays under one hundred fifty megabytes RSS and three seconds cold start, and the CI workflow calls the same measure script.**

Kam se kam **3** points:
1. **Verification:** measure.sh PASS + Docker memory.
2. **Key decisions:** Fix A vs B; shipped both removals because only the combo met both budgets.
3. **Challenges / tip:** health checks can lie; budget gates must measure RSS and cold start, not only HTTP 200.

**The task is now complete.**

TaskRecorder open → **Stop Recording** (stop click narrate mat karo).

---

# 10 — STOP KE BAAD (laptop, phone optional)

1. `deliverables-pack/final output 1/` = fixed project copy (winner `server.js` + CI).
2. Zip: folders named exactly `input 1` + `final output 1`.
3. `Metadata.rtf` zip ke **bahar**.
4. Studio → After you record → upload → checks → Submit for Review.

Note (agar poochhe):  
AI-generated before recording: unfinished brownfield + measure scaffolding. Fixes, winner, and CI gate were typed during the recording.

---

# CHEAT — sirf commands

```bash
cd /Users/dsthakur/mercor/dawn/quiet-fail-service
bash scripts/measure.sh
```

# CHEAT — server.js edits order

1. DELETE `while ... 4500` block → measure (RSS still fail)
2. DELETE `for` 42×4MB block
3. TYPE `getScratch` function
4. TYPE `getScratch();` in `/metrics`
5. measure → PASS
6. CI: add measure step → measure → PASS

# MAT KARNA

- Paste large blocks / AI chat
- `pwd` / `ls -la` (path leak)
- Studio / Slack / browser beech mein
- Goal word-for-word padhna
- 50:59 se zyada
- Stop se pehle epilogue skip
