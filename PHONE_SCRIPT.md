# PHONE SCRIPT — Dawn re-record #6 (Dockerfile + issue fix ONLY)

Phone pe sirf yeh. Yeh script screen pe mat kholo.  
**Koi webcam / face camera nahi** — sirf **TaskRecorder screen recording + mic voice**.

**Dispute mat** — silence + click Majors real.

**Scope:** `scripts/measure.sh` **pehle se input mein hai** — type mat.  
Recording ke dauran kaam: **Dockerfile manage** + **issue fix** (server.js) + measure **run** + short CI wire.

Goal (TaskRecorder + Goal.txt EXACT — mat badlo; Goal text mein "on camera" likha ho to bhi tum webcam mat on karo):
> I will diagnose why an existing unfinished Node.js microservice looks healthy but silently breaks a hard production constraint (RSS must stay under 150MB and cold start under 3.0s under a synthetic burst). In Cursor I will reproduce the quiet failure from logs and metrics hooks, implement two competing fixes on camera, measure both against the limits, and ship only the winner with a CI gate that fails if the limit is missed—for a small platform team that cannot raise the memory budget.

Apps: **Cursor**, **Docker Desktop**, **Terminal.app**  
Project: `/Users/dsthakur/mercor/dawn/quiet-fail-service`

Legend: **BOLO** = mic pe English / **KARO** = mouse-keyboard / **WAIT 1s** = click → `"one"` + 1s mouse / **YELLOW** = yellow minimize

---

# HARD RULES

1. **5s max chup** — type/wait/scroll pe mic pe filler (screen + voice dono chalte rahein).
2. Har click → `"one"` + **≥1.2s**.
3. Save = **File → Save** (Cmd+S mat).
4. **Har file / Dock / button click se PEHLE poora bolo** — silent click mat:
   - **WHAT** — main kya click kar raha hoon  
   - **WHERE** — left sidebar / Dock / center editor / menu bar  
   - **WHY** — kyun khol / click kar raha hoon  
   Phir click → `"one"` → phir file ke andar 1–2 lines explain.
5. Epilogue poora → **phir** TaskRecorder. Stop silent.
6. Paste mat. AI off.

**FILLER:** `"I am still typing in the center editor."` / `"I am still waiting for the docker build in the center of the Terminal window."` / `"I am still waiting for the health endpoint in the Terminal window."` / `"I am still editing the Dockerfile in the center editor."`

---

# PART 0 — RECORDING SE PEHLE (prep — Record button se pehle)

1. DND. Studio/Slack/Mail band. Insightful minimize.
2. Accessibility Inspector Dock pe (dot), window band.
3. Docker Desktop running → YELLOW.
4. Cursor AI OFF.
5. Terminal title `Terminal` only.
6. `cursor --classic /Users/dsthakur/mercor/dawn/quiet-fail-service`
7. Sidebar dikhe: README, package.json, server.js, test/, docker-compose, **Dockerfile**, **scripts/measure.sh**, .github/workflows/ci.yml.
8. TextEdit: `Goal.txt` only.
9. TaskRecorder: Goal exact; Apps = Cursor, Docker Desktop, Terminal.app; **mic green** (screen + voice only — webcam off / not used).
10. Terminal:
    ```bash
    cd /Users/dsthakur/mercor/dawn/quiet-fail-service
    export PS1='%1~ %# '
    DISABLE_AUTO_TITLE=true
    set_blank_title() { print -Pn "\e]0;Terminal\a" }
    precmd_functions=(set_blank_title)
    print -Pn "\e]0;Terminal\a"
    clear
    ```
11. Cursor/Terminal/Docker YELLOW. Goal + TaskRecorder aage.

---

# PART 1 — START (screen + mic only)

1. BOLO: `"I am clicking Record in the TaskRecorder window in the center of the screen, because I am starting the screen recording with voice."`  
   KARO: **Record**. WAIT 1s + `"one"`.
2. BOLO: `"I am clicking the yellow minimize button at the top left of the TaskRecorder window, because I need TaskRecorder off the work screen while I record."`  
   KARO: **YELLOW**. WAIT 1s + `"one"`.
3. BOLO: `"I am clicking the Goal document in the center of the screen, because I will explain the plan from my Goal notes."`  
   KARO: Goal click. WAIT 1s. Mouse drag Goal ~5s.
4. BOLO: `"I will be beginning my task soon. Here is the workflow I have in mind."`
5. BOLO: `"I have unfinished brownfield input. The measure harness is already in scripts. While I record my screen, my DevOps work is managing the Dockerfile and fixing the quiet failure in the service so RSS stays under one hundred fifty megabytes and cold start under three seconds, then wiring CI to that same measure."`
6. BOLO: `"I am clicking the red close button at the top left of the Goal window, because I only needed it for the opening."`  
   KARO: Goal **RED close**. WAIT 1s + `"one"`.

---

# PART 2 — LOOKUP (har file: pehle CLICK bolo, phir open, phir explain)

Rule: **file pe click se pehle** hamesha:  
`"I am clicking [filename] in the left sidebar in Cursor, because [why]."`  
Phir click → `"one"` → center editor pe 1–2 lines.

Frame pehle:  
`"These files in the left sidebar are my approved starting input. The measure script is already here. I will open each file and explain it, then rewrite the Dockerfile and fix the issue while I record."`

1. BOLO: `"I am moving the mouse to the Dock on the left side of the screen, and I am clicking Cursor in the Dock, because Cursor is my main editor."`  
   KARO: Dock → **Cursor**. WAIT 1s + `"one"`.

**README.md**  
- BOLO: `"I am clicking README in the left sidebar in Cursor, because I need the stated limits and open work."`  
- KARO: click. WAIT 1s + `"one"`.  
- BOLO: `"I am reading the README in the center editor. It states the hard RSS and cold start limits and unfinished packaging."`  
- BOLO: `"I am pointing at the open work section in the center editor, because open work is Dockerfile packaging and fixing the quiet failure."`

**package.json**  
- BOLO: `"I am clicking package dot json in the left sidebar in Cursor, because I want to see the start and test scripts."`  
- KARO: click. WAIT 1s + `"one"`.  
- BOLO: `"I am pointing at the scripts block in the center editor. There is start and test only — no budget gate here."`  
- BOLO: `"The gate will be the measure harness plus Dockerfile changes and CI."`

**scripts/measure.sh**  
- BOLO: `"I am clicking the scripts folder in the left sidebar in Cursor, because the measure harness lives there."`  
- KARO: click folder. WAIT 1s + `"one"`.  
- BOLO: `"I am clicking measure dot s h in the left sidebar in Cursor, because I will review the existing harness before I run it."`  
- KARO: click file. WAIT 1s + `"one"`. Scroll ~6s (har 5s bolo).  
- BOLO: `"I am pointing at the existing measure harness in the center editor. It builds the image, times health, and checks RSS against one hundred fifty megabytes."`  
- BOLO: `"I will not retype this file. I will run it from Terminal after I change packaging and the service."`

**server.js**  
- BOLO: `"I am clicking server dot js in the left sidebar in Cursor, because I need the startup path that breaks the budgets."`  
- KARO: click. WAIT 1s + `"one"`. Scroll (har 5s bolo).  
- BOLO: `"I am pointing at the eager buffer loop in the center editor, because this can push RSS over the limit while health stays green."`  
- BOLO: `"I am pointing at the busy-wait warm-up in the center editor, because it blocks listen about four and a half seconds and breaks cold start."`

**test/health.test.js**  
- BOLO: `"I am clicking the test folder in the left sidebar in Cursor, because I want to see what unit tests cover."`  
- KARO: click. WAIT 1s + `"one"`.  
- BOLO: `"I am clicking health dot test dot js in the left sidebar in Cursor, because that is the placeholder test."`  
- KARO: click. WAIT 1s + `"one"`.  
- BOLO: `"I am pointing at the placeholder test in the center editor. It does not check RSS or cold start."`  
- BOLO: `"Green unit tests can still hide the quiet failure."`

**docker-compose.yml**  
- BOLO: `"I am clicking docker hyphen compose dot y m l in the left sidebar in Cursor, because I want to see how the service is composed."`  
- KARO: click. WAIT 1s + `"one"`.  
- BOLO: `"I am pointing at the api service in the center editor. Compose has no memory budget."`  
- BOLO: `"I will enforce limits via Dockerfile changes, measure, and CI."`

**Dockerfile**  
- BOLO: `"I am clicking Dockerfile in the left sidebar in Cursor, because packaging is the main DevOps file I will rewrite."`  
- KARO: click. WAIT 1s + `"one"`. Scroll ~5s.  
- BOLO: `"I am pointing at FROM node latest and root in the center editor. This unfinished packaging is what I will rewrite while I record."`  
- BOLO: `"Dockerfile management is my main DevOps change."`

**.github/workflows/ci.yml**  
- BOLO: `"I am clicking the dot github folder in the left sidebar in Cursor, because the workflow lives under it."`  
- KARO: click. WAIT 1s + `"one"`.  
- BOLO: `"I am clicking the workflows folder in the left sidebar in Cursor."`  
- KARO: click. WAIT 1s + `"one"`.  
- BOLO: `"I am clicking c i dot y m l in the left sidebar in Cursor, because I need to see the stub CI."`  
- KARO: click. WAIT 1s + `"one"`.  
- BOLO: `"I am pointing at the stub unit job and TODO in the center editor. After the winner passes I will wire the existing measure script into this workflow."`

Close lookup:  
- BOLO: `"Lookup is done. Next I reproduce FAIL with the existing measure, then manage the Dockerfile and fix the issue."`  
- BOLO: `"I am clicking the yellow minimize button at the top left of the Cursor window."`  
- KARO: Cursor **YELLOW**. WAIT 1s + `"one"`.

---

# PART 3 — TERMINAL: first measure → FAIL (script mat type)

1. BOLO: `"I am clicking Terminal in the Dock on the left side of the screen, because I will run the existing measure harness."`  
   KARO: Dock → **Terminal**. WAIT 1s + `"one"`.
2. BOLO: `"I am clicking the command prompt in the center of the Terminal window, because I need focus to type the run command."`  
   KARO: click prompt. WAIT 1s + `"one"`.
3. BOLO: `"I am typing bash scripts slash measure dot s h at the command prompt in the center of the Terminal window, because that runs the existing harness."`
4. TYPE: `bash scripts/measure.sh` → Enter → WAIT 1s + `"one"`.
5. **Har 5s** filler while build/health.
6. BOLO: `"I am pointing at RESULT FAIL in the center of the Terminal window. Health was okay but cold start and RSS broke the budgets. That is the quiet failure."`
7. BOLO: `"I am clicking the yellow minimize button at the top left of the Terminal window."`  
   KARO: Terminal **YELLOW**. WAIT 1s + `"one"`.

---

# PART 4 — DOCKER DESKTOP (max 2–3 clicks)

1. BOLO: `"I am clicking Docker Desktop in the Dock on the left side of the screen, because I want to observe container memory visually."`  
   KARO: Dock → Docker. WAIT 1s + `"one"`.
2. Optional: if no container — bolo Terminal Dock click → run `docker run -d --name qfs-look -p 3000:3000 quiet-fail-service:local` → yellow Terminal → bolo Docker Dock again.
3. BOLO: `"I am clicking Containers once in the left sidebar of Docker Desktop, because I want the running service row."`  
   KARO: **one click**. WAIT 1s + `"one"`. Hover 8–10s.  
   BOLO: `"I am pointing at the running service in the center of Docker Desktop, because a green health check can hide a broken memory budget."`
4. BOLO: `"I am clicking the yellow minimize button at the top left of Docker Desktop."`  
   KARO: Docker **YELLOW**. WAIT 1s + `"one"`. Cleanup `qfs-look` if used (bolo each click).

---

# PART 5 — FIX A: Dockerfile (MAIN DevOps) + cold-start issue

1. BOLO: `"I am clicking Cursor in the Dock on the left side of the screen, because I will rewrite the Dockerfile next."`  
   KARO: Dock → Cursor. WAIT 1s + `"one"`.
2. BOLO: `"Fix A: I am managing the Dockerfile. I will rewrite packaging to node twenty slim non-root while I record."`
3. BOLO: `"I am clicking Dockerfile in the left sidebar in Cursor, because packaging is the file I will rewrite now."`  
   KARO: open Dockerfile. WAIT 1s + `"one"`.
4. BOLO: `"I am selecting all naive lines in the center editor, and I am deleting them with Backspace, because I am rewriting the Dockerfile."`  
   KARO: select → Backspace. WAIT 1s.
5. TYPE line-by-line (**≤5s type → filler**):

```dockerfile
FROM node:20-slim
```
`"Slim base instead of latest."`

```dockerfile
WORKDIR /app
```

```dockerfile
RUN useradd --user-group --create-home --shell /bin/false app
```
`"Non-root app user."`

```dockerfile
COPY package.json ./
COPY server.js ./
```

```dockerfile
USER app
EXPOSE 3000
CMD ["node", "server.js"]
```
`"USER app and node start."`

6. BOLO: `"I am opening the File menu in the menu bar at the top of the screen, and I am choosing Save, because I need the new Dockerfile on disk."`  
   KARO: **File → Save**. WAIT 1s + `"one"`.

7. BOLO: `"Same Fix A: cold-start issue. I am clicking server dot js in the left sidebar in Cursor, because I will remove the busy-wait next."`  
   KARO: open `server.js`. WAIT 1s + `"one"`. Pointer on while ~5s.
8. BOLO: `"I am selecting the while busy-wait in the center editor and deleting it, because that blocks listen and breaks cold start."`
9. Select + delete:
```js
while (Date.now() - bootStarted < 4500) {
  // warm-up spin
}
```
(`bootStarted` / `bootMs` rehne do.) WAIT 1s.
10. BOLO: `"I am opening File, then Save, in the menu bar at the top of the screen."`  
    KARO: **File → Save**. WAIT 1s + `"one"`.
11. BOLO: `"I am clicking the yellow minimize button at the top left of the Cursor window."`  
    KARO: Cursor **YELLOW**. WAIT 1s + `"one"`.

---

# PART 6 — measure Fix A → cold OK, RSS FAIL

1. BOLO: `"I am clicking Terminal in the Dock on the left side of the screen, because I will re-run measure after Fix A."`  
   KARO: Terminal. WAIT 1s + `"one"`.
2. BOLO: `"I am clicking the command prompt in the center of the Terminal window."` WAIT 1s.  
   TYPE: `bash scripts/measure.sh` → Enter → WAIT 1s → **har 5s** filler.
3. BOLO: `"I am pointing at the numbers in the center of the Terminal window. Cold start improved, but RSS is still over one hundred fifty megabytes. I need the heap fix."`
4. BOLO yellow minimize Terminal → KARO **YELLOW**. WAIT 1s + `"one"`.

---

# PART 7 — FIX B: RSS issue (server.js) + winner measure

1. BOLO: `"I am clicking Cursor in the Dock on the left side of the screen, because I will fix the RSS issue in server dot js."`  
   KARO: Cursor. WAIT 1s + `"one"`.
2. BOLO: `"I am clicking server dot js in the left sidebar in Cursor, because the eager buffer loop is there."`  
   KARO: open. WAIT 1s + `"one"`.
3. Pointer on `for` loop ~5s. BOLO: `"I am pointing at the eager retained buffers in the center editor, because they break RSS."`
4. BOLO: `"I am selecting the for loop in the center editor and deleting it."` Delete for-loop only (`const retained = [];` rehne do). WAIT 1s.
5. BOLO: `"I am typing getScratch in the center editor under retained, because a tiny on-demand buffer stays under the budget."`  
   TYPE (**≤5s → filler**):
```js
function getScratch() {
  if (retained.length === 0) {
    retained.push(Buffer.alloc(64 * 1024));
  }
  return retained[0];
}
```
6. BOLO: `"I am scrolling to the metrics handler in the center editor. After memoryUsage I am typing getScratch, because metrics should exercise the lazy path."`  
   TYPE after `const mem = process.memoryUsage();`:
```js
    getScratch();
```
7. BOLO: `"I am opening File, then Save, in the menu bar at the top of the screen."`  
   KARO: **File → Save**. WAIT 1s + `"one"`.  
   BOLO: `"Fix A packaging plus Fix B heap is the winner."`
8. BOLO yellow minimize Cursor → **YELLOW**. WAIT 1s + `"one"`.

9. BOLO: `"I am clicking Terminal in the Dock on the left side of the screen, because I will measure the winner."`  
   KARO: Terminal. WAIT 1s + `"one"`.  
   TYPE measure → filler → **RESULT: PASS**.  
   BOLO: `"I am pointing at RESULT PASS in the center of the Terminal window. Cold start and RSS are both under the limits."`
10. Terminal **YELLOW** (bolo yellow click pehle).

---

# PART 8 — CI wire (short)

1. BOLO: `"I am clicking Cursor in the Dock on the left side of the screen, because I will wire measure into CI."`  
   KARO: Cursor. WAIT 1s + `"one"`.
2. BOLO: `"I am clicking dot github, then workflows, then c i dot y m l in the left sidebar in Cursor, because I will replace the stub workflow."`  
   KARO: open `ci.yml` (har folder/file click pe WAIT 1s + bolo). WAIT 1s.
3. BOLO: `"I am selecting the stub workflow in the center editor and deleting it, because I am typing the budget gate that runs the existing measure script."`
4. Delete / rewrite (**≤5s type → filler**):

```yaml
name: ci

on:
  push:
  pull_request:

jobs:
  budget:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: npm test
      - name: enforce memory and cold-start budgets
        run: bash scripts/measure.sh
```

5. BOLO File → Save → WAIT 1s. BOLO yellow Cursor → **YELLOW**.
6. Optional: bolo Terminal Dock → measure → PASS → YELLOW (har click pehle bolo).

---

# PART 9 — EPILOGUE (2.5–3.5 min) — TaskRecorder MAT

BOLO: `"I am clicking Cursor in the Dock, because I will show the final Dockerfile and server while I reflect."` Open those files (bolo each click). Phir bolo:

`"With that, I have completed the goal. Let me reflect before I stop."`

`"Approach: I started from unfinished brownfield with an existing measure harness, reproduced FAIL under Docker, rewrote the Dockerfile, fixed cold start and RSS in the service, and wired CI to the same measure."`

`"Decision one: I trusted measure numbers and Docker, not green health alone."`

`"Decision two: Dockerfile plus cold-start fix alone left RSS high, so I did not ship that alone."`

`"Decision three: Lazy buffer Fix B with slim non-root packaging passed both limits — that is the winner."`

`"Challenge: keeping narration during docker builds."`

`"Quality: managed Dockerfile, fixed quiet failure, CI gate on measure. Final PASS verified in Terminal."`

`"The task is now complete."`

BOLO: `"I am clicking TaskRecorder in the Dock on the left side of the screen."`  
KARO: Dock → TaskRecorder. WAIT 1s + `"one"`.  
KARO: **Stop Recording**. **Bolna mat** (sirf Stop silent).

---

# STOP KE BAAD

1. Winner = final output. `input 1` ab **measure.sh include** karta hai.
2. Pack Deliverables → upload 4 → AutoQC.

Disclosure:  
`AI-generated before recording: unfinished brownfield including scripts/measure.sh. Dockerfile rewrite, server fixes, and CI wiring done during recording.`

---

# QUICK FLOW

Goal → Cursor lookup (incl. existing measure) → YELLOW  
Terminal measure FAIL → YELLOW  
Docker glance → YELLOW  
Cursor **Dockerfile rewrite** + while delete → YELLOW  
Terminal measure → YELLOW  
Cursor **Fix B heap** → YELLOW  
Terminal PASS → YELLOW  
Cursor CI wire → YELLOW  
Epilogue → TaskRecorder Stop
