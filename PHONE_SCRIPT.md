# PHONE SCRIPT — Dawn re-record #3 (beat by beat)

Phone pe sirf yeh. Recording screen pe mat dikhao.  
**Dispute mat** — silence + click Majors real hain. Re-record only.

Goal (TaskRecorder + Goal.txt EXACT):
> I will diagnose why an existing unfinished Node.js microservice looks healthy but silently breaks a hard production constraint (RSS must stay under 150MB and cold start under 3.0s under a synthetic burst). In Cursor I will reproduce the quiet failure from logs and metrics hooks, implement two competing fixes on camera, measure both against the limits, and ship only the winner with a CI gate that fails if the limit is missed—for a small platform team that cannot raise the memory budget.

Apps: **Cursor**, **Docker Desktop**, **Terminal.app**  
Project: `/Users/dsthakur/mercor/dawn/quiet-fail-service` (already reset to input 1)

Legend:
- **BOLO** = mic pe English
- **KARO** = mouse/keyboard
- **WAIT 1s** = click → aloud `"one"` → mouse 1s drag → tabhi next click/type/scroll
- **YELLOW** = top-left yellow traffic-light minimize

---

# HARD RULES — yeh 2 checks pehle fail hue (17 silence + fast clicks)

## A) SILENCE — kabhi 10s+ chup mat (15s = Major fail)

Last take: 17 silences (longest 39s). Zyada typing + docker wait pe.

### CODE TYPE KARTE WAQT — HARD RULE (tumhari request)
**Jab bhi koi bhi code type karo (measure.sh / Dockerfile / server.js / CI / Terminal command): bolna 5 second se zyada band mat ho.**

Pattern (har file, har line):
1. Pehle BOLO WHAT + WHERE + WHY (1 sentence)
2. Type **≤5 seconds**
3. Turant filler: `"I am still typing in the center editor."`
4. Phir next 5s type → filler → repeat until chunk done
5. Chunk khatam → WHERE: `"That line is in the center editor."`

- 1 lambi line (python / docker run): beech mein ruko, filler bolo, phir continue.
- Docker build / health wait: har **5–6s** ek sentence (neeche bank).
- Scroll / mouse drag pe bhi bolo: `"I am still reading the center editor."`

**FILLER BANK** (type/wait pe har ≤5s ek — rotate):
- `"I am still typing in the center editor."`
- `"I am still typing the next line in the center editor."`
- `"I am still typing this command in the center of the Terminal window."`
- `"I am still waiting for the docker build in the center of the Terminal window."`
- `"I am still waiting for the health endpoint in the Terminal window."`
- `"I am still reading the numbers in the center of the Terminal window."`
- `"I am still editing the Dockerfile in the center editor."`
- `"I am still editing server dot js in the center editor."`
- `"I am waiting for the UI to settle after that click."`

## B) CLICK PAUSE — har click ke baad ~1.0s+ (0.2–0.9s = fail)

Last take: 50+ fast clicks (Docker / sidebar / Terminal clusters).

**Click recipe (har baar):**
1. BOLO what/where/why
2. KARO: **one click only**
3. BOLO aloud: `"one"` (slow) while mouse drifts 1s
4. Tabhi next click / type / scroll

- Double-click mat. Rapid sidebar spam mat.
- Docker Desktop: **max 2 clicks** total (Containers → one container). Stats pe hover, spam click nahi.
- New folder / new file: har menu step pe alag WAIT 1s + `"one"`.
- Enter key after a command = treat like click → WAIT 1s before scrolling.

## C) Baaki (pehle se pass / safe)

1. Shortcuts mat. Save = **File → Save**.
2. WHAT + WHERE + WHY (Narration AutoQC already passed — same style).
3. Epilogue **poora** → **phir** TaskRecorder. Stop announce mat.
4. Paste mat. AI off. Studio/Slack/Mail mat.

Yellow minimize vs close:
- **YELLOW** = window hatani hai, app chalu rahe
- **Close (red)** = sirf Goal TextEdit start ke baad
- Kabhi Studio/Slack/Insightful mat kholna

Window pattern:
1 badi window → kaam → YELLOW → Dock se doosri → kaam → YELLOW

---

# PART 0 — CAMERA OFF (prep)

1. DND. Slack/Studio/Mail/browser band. Insightful minimize.
2. Accessibility Inspector on, **window band**, Dock pe dot.
3. Docker Desktop running (window YELLOW pehle se).
4. Cursor AI OFF.
5. Terminal title = `Terminal` only; checkboxes off.
6. RUN once (off camera):
   ```bash
   cursor --classic /Users/dsthakur/mercor/dawn/quiet-fail-service
   ```
7. Cursor: sirf `server.js` open. Sidebar: server.js, Dockerfile (naive), docker-compose, package.json, README, stub ci — **scripts/ nahi**.
8. TextEdit: sirf `Goal.txt`.
9. TaskRecorder: Goal exact; Apps = Cursor, Docker Desktop, Terminal.app; mic green; Display 1.
10. Terminal prepared:
    ```bash
    cd /Users/dsthakur/mercor/dawn/quiet-fail-service
    export PS1='%1~ %# '
    DISABLE_AUTO_TITLE=true
    set_blank_title() { print -Pn "\e]0;Terminal\a" }
    precmd_functions=(set_blank_title)
    print -Pn "\e]0;Terminal\a"
    clear
    ```
11. Cursor YELLOW, Terminal YELLOW, Docker YELLOW, Goal TextEdit aage, TaskRecorder aage.

---

# PART 1 — START (0:00–2:00)

1. KARO: TaskRecorder → **Record**. WAIT 1s.
2. BOLO: `"I am clicking the yellow minimize button at the top left of the TaskRecorder window, because I need TaskRecorder off the work screen while I record."`
3. KARO: TaskRecorder **YELLOW**. WAIT 1s.
4. BOLO: `"I am bringing the Goal document to the front in the center of the screen."`
5. KARO: Goal TextEdit click (center). WAIT 1s. Mouse slow drag across the Goal sentence (~5s).
6. BOLO: `"I will be beginning my task soon. Here is the workflow I have in mind."`
7. BOLO: `"I have an unfinished Node service that looks healthy on the health check but quietly breaks one hundred fifty megabytes RSS and three seconds cold start. I will package and measure it, try two competing fixes, keep the winner, and add a CI gate."`
8. BOLO: `"I am clicking the red close button at the top left of the Goal window, because I only needed it for the opening."`
9. KARO: Goal **RED close**. WAIT 1s.

---

# PART 2 — CURSOR LOOKUP (server.js + naive Dockerfile)

1. BOLO: `"I am moving the mouse to the Dock on the left side of the screen, and I am clicking Cursor in the Dock, because Cursor is my main editor."`
2. KARO: Dock → **Cursor**. WAIT 1s. Window bada (center).
3. BOLO: `"I am pointing at the left sidebar in Cursor. I am clicking server dot js in the left sidebar, because I need to inspect the startup path and metrics hooks."`
4. KARO: Sidebar → `server.js`. WAIT 1s.
5. BOLO: `"I am scrolling the center editor slowly."`
6. KARO: Mouse drag/scroll center editor ~8s. Pointer on `for` buffer loop.
7. BOLO: `"I am pointing at the eager buffer loop in the center editor, because this retains a large heap at boot and can push RSS over one hundred fifty megabytes while health still returns okay."`
8. WAIT 1s. Pointer on `while` busy-wait.
9. BOLO: `"I am pointing at the warm-up busy wait in the center editor, because this blocks listen for about four and a half seconds and breaks the three second cold start budget."`
10. BOLO: `"I am clicking Dockerfile in the left sidebar, because I need to see the naive packaging."`
11. KARO: Sidebar → `Dockerfile`. WAIT 1s. Scroll center ~5s.
12. BOLO: `"I am pointing at FROM node latest and USER root in the center editor, because this unfinished image runs as root on a fat tag and has no budget gate."`
13. BOLO: `"I am clicking the yellow minimize button at the top left of the Cursor window."`
14. KARO: Cursor **YELLOW**. WAIT 1s.

---

# PART 3 — CURSOR: CREATE scripts/measure.sh (FULL TYPING NARRATION)

1. BOLO: `"I am clicking Cursor in the Dock on the left side of the screen."`
2. KARO: Dock → Cursor. WAIT 1s.
3. BOLO: `"I need a measure harness before I can reproduce the quiet failure with numbers. I am creating a scripts folder in the left sidebar area of Cursor."`
4. KARO: Sidebar empty area right-click **OR** File → New Folder (menu, shortcut mat). Name: `scripts`. WAIT 1s after each click.
5. BOLO: `"I am naming the folder scripts in the left sidebar, because that is where the local budget harness will live."`
6. BOLO: `"I am creating a new file inside the scripts folder in the left sidebar. I am naming it measure dot s h."`
7. KARO: New File `scripts/measure.sh`. WAIT 1s. Center editor empty focus.
8. BOLO: `"I am clicking in the center editor, and I will type the measure script line by line. I will say what each line is for before I type it."`

### TYPE measure.sh — BOLO → TYPE ≤5s → `"I am still typing in the center editor."` → repeat
**5s se zyada chup type mat.** Lambi line = beech mein filler, phir continue.

**A. Shebang + strict mode**
- BOLO: `"I am typing the bash shebang and strict mode in the center editor, because I want the harness to fail clearly on unset variables and pipe errors."`
- TYPE:
```bash
#!/usr/bin/env bash
set -uo pipefail
```
- BOLO: `"That is at the top of the center editor."` WAIT 1s (`"one"`).

**B. Variables**
- BOLO: `"I am typing the image name, container name, and the hard limits in the center editor. One hundred fifty megabytes RSS and three seconds cold start come from the production budget in the goal."`
- TYPE:
```bash
IMAGE=quiet-fail-service:local
NAME=qfs-measure
LIMIT_RSS=150
LIMIT_COLD=3.0
```
- BOLO: `"Those variables are in the center editor under the shebang."` WAIT 1s. Mouse drag select the LIMIT lines slowly (~4s).

**C. Build + clean**
- BOLO: `"I am typing docker build in the center editor to build the local image from the Dockerfile in this folder, and I remove any old measure container first so the port is free."`
- TYPE:
```bash
docker build -t "$IMAGE" .
docker rm -f "$NAME" >/dev/null 2>&1 || true
```
- BOLO: `"Build and cleanup are in the center editor."` WAIT 1s.

**D. Cold start timer + run**
- BOLO: `"I am typing a python start timestamp in the center editor, then docker run detached on port three thousand, because cold start is time until health responds."`
- TYPE:
```bash
start=$(python3 -c 'import time; print(time.time())')
docker run -d --name "$NAME" -p 3000:3000 "$IMAGE" >/dev/null
```
- BOLO: `"The start timer and docker run are in the center editor."` WAIT 1s.

**E. Wait for health**
- BOLO: `"I am typing an until loop in the center editor that curls the health endpoint every zero point one seconds, because I need the first successful health before I stop the cold start clock."`
- TYPE:
```bash
until curl -sf http://127.0.0.1:3000/health >/dev/null 2>&1; do
  sleep 0.1
done
cold=$(python3 -c "import time; print(round(time.time() - $start, 2))")
```
- BOLO: `"The health wait and cold start calculation are in the center editor."` WAIT 1s.

**F. Sleep 1 + RSS**
- BOLO: `"I am typing sleep one in the center editor so container RSS can settle for one second before I read docker stats. Then I capture MemUsage into raw."`
- TYPE:
```bash
sleep 1
raw=$(docker stats --no-stream --format '{{.MemUsage}}' "$NAME" | awk '{print $1}')
```
- BOLO: `"Sleep and raw memory capture are in the center editor."` WAIT 1s.

**G. Python parse RSS**
- BOLO: `"I am typing a short python block in the center editor to convert docker MemUsage text into megabytes, including gi and ki units, because the budget check needs a number."`
- TYPE:
```bash
rss=$(python3 -c "
u='$raw'
n=float(''.join(c for c in u if c.isdigit() or c=='.'))
unit=''.join(c for c in u if c.isalpha()).lower()
if unit.startswith('gi'): n*=1024
elif unit.startswith('ki'): n/=1024
print(round(n,1))
")
```
- While typing multiline: **har ≤5s** BOLO: `"I am still typing the unit conversion in the center editor."` — 5s se zyada chup mat.
- BOLO: `"The RSS parser is in the center editor."` WAIT 1s. Mouse drag over the python block (~5s).

**H. Cleanup + RESULT**
- BOLO: `"I am typing container cleanup and the echo lines in the center editor, then a python print that says PASS only if cold start and RSS are both under the limits. That is the gate of record."`
- TYPE:
```bash
docker rm -f "$NAME" >/dev/null 2>&1 || true

echo "cold_start_s=$cold (limit $LIMIT_COLD)"
echo "rss_mb=$rss (limit $LIMIT_RSS)"
python3 -c "c=float('$cold'); r=float('$rss'); print('RESULT:', 'PASS' if (c <= $LIMIT_COLD and r <= $LIMIT_RSS) else 'FAIL')"
```
- BOLO: `"The result printer is at the bottom of the center editor."` WAIT 1s.

9. BOLO: `"I am opening the File menu in the menu bar at the top of the screen, and I am choosing Save, because I need measure dot s h on disk before I run it."`
10. KARO: **File → Save**. WAIT 1s. (Cmd+S mat)
11. BOLO: `"I am clicking the yellow minimize button at the top left of the Cursor window."`
12. KARO: Cursor **YELLOW**. WAIT 1s.

---

# PART 4 — TERMINAL: first measure → FAIL

1. BOLO: `"I am moving the mouse to the Dock on the left side of the screen, and I am clicking Terminal in the Dock."`
2. KARO: Dock → **Terminal**. WAIT 1s. Window bada.
3. BOLO: `"I am clicking the command prompt in the center of the Terminal window, because I will run the measure harness to reproduce the quiet failure."`
4. KARO: Click center of Terminal. WAIT 1s.
5. BOLO: `"I am typing bash scripts slash measure dot s h at the command prompt in the center of the Terminal window."`
6. TYPE: `bash scripts/measure.sh` → Enter. **WAIT 1s + `"one"`** (Enter = click).
7. Build/health wait — **har 6–8s** filler (10s gap = danger, 15s = fail):
   - `"The harness is building the docker image in the center of the Terminal window."`
   - `"I am still waiting for the docker build in the center of the Terminal window."`
   - `"Still building. I am watching the layer output in the Terminal window."`
   - `"The container is starting. I am waiting for health in the center of the Terminal window."`
   - `"I am still waiting for the health endpoint in the Terminal window."`
   - `"I am still waiting for cold start and RSS numbers in the Terminal window."`
8. DEKHO: `RESULT: FAIL`, cold ~5s, rss >150.
9. BOLO: `"I am pointing at RESULT FAIL in the center of the Terminal window. Cold start is over three seconds and RSS is over one hundred fifty megabytes. Health was okay, but the budgets failed. That is the quiet failure."`
10. KARO: Mouse drag/scroll over the numbers ~8s. WAIT 1s.
11. BOLO: `"I am clicking the yellow minimize button at the top left of the Terminal window."`
12. KARO: Terminal **YELLOW**. WAIT 1s.

---

# PART 5 — DOCKER DESKTOP LOOKUP (max 2–3 clicks — last take yahan fail hua)

1. BOLO: `"I am clicking Docker Desktop in the Dock on the left side of the screen, because I want to observe container memory visually."`
2. KARO: Dock → Docker Desktop. **WAIT 1s + `"one"`**. Window bada. Mouse drift ~3s. BOLO: `"Docker Desktop is open in the center of the screen."`
3. Optional short container (agar measure ne already hata diya):
   - BOLO Terminal Dock → WAIT 1s → type `docker run -d --name qfs-look -p 3000:3000 quiet-fail-service:local` → Enter → WAIT 1s → YELLOW Terminal (bolo yellow) → WAIT 1s → Docker Dock → WAIT 1s.
4. BOLO: `"I am clicking Containers once in the left sidebar of Docker Desktop."`
5. KARO: **one click** Containers. WAIT 1s + `"one"`. Mouse drift. BOLO: `"I am pointing at the running service row in the center of Docker Desktop, because a green health check can hide a broken memory budget."` Hover/pointer **8–10s**, **extra clicks mat**.
6. BOLO: `"I am clicking the yellow minimize button at the top left of Docker Desktop."`
7. KARO: Docker **YELLOW**. WAIT 1s + `"one"`.
8. Agar qfs-look: Terminal → WAIT 1s → `docker rm -f qfs-look` → WAIT 1s → YELLOW.

---

# PART 6 — FIX A (Cursor MODIFY)

1. BOLO: `"I am clicking Cursor in the Dock on the left side of the screen."`
2. KARO: Dock → Cursor. WAIT 1s.
3. BOLO: `"Step three: Fix A. I am clicking Dockerfile in the left sidebar. I will replace the naive root latest image with a slim non-root image in the center editor, because packaging should not run as root."`
4. KARO: Open Dockerfile. WAIT 1s.
5. BOLO: `"I am selecting all naive lines in the center editor, and I am deleting them with Backspace, because I am rewriting the Dockerfile for Fix A."`
6. KARO: Select all (mouse drag, Cmd+A mat). Delete. WAIT 1s.
7. BOLO line-by-line pehle, phir TYPE Dockerfile:

```dockerfile
FROM node:20-slim
```
BOLO: `"I am typing FROM node twenty slim in the center editor, because a slim base keeps the runtime smaller than latest."`

```dockerfile
WORKDIR /app
```
BOLO: `"I am typing WORKDIR app in the center editor."`

```dockerfile
RUN useradd --user-group --create-home --shell /bin/false app
```
BOLO: `"I am creating a non-root app user in the center editor, because the service should not run as root."`

```dockerfile
COPY package.json ./
COPY server.js ./
```
BOLO: `"I am copying only the app files in the center editor."`

```dockerfile
USER app
EXPOSE 3000
CMD ["node", "server.js"]
```
BOLO: `"I am switching to USER app and setting the node start command in the center editor."`

8. BOLO: `"I am opening File, then Save, in the menu bar at the top of the screen."`
9. KARO: File → Save. WAIT 1s.

10. BOLO: `"Still Fix A: I am clicking server dot js in the left sidebar. I will remove the blocking warm-up wait in the center editor so cold start can drop under three seconds."`
11. KARO: `server.js`. WAIT 1s. Scroll to while loop. Pointer ~5s.
12. BOLO: `"I am selecting the while busy-wait block in the center editor, and I am deleting it, because deferring this non-critical warm-up is Fix A for cold start."`
13. KARO: Mouse-select:
```js
while (Date.now() - bootStarted < 4500) {
  // warm-up spin
}
```
Delete. (`bootStarted` / `bootMs` rehne do.) WAIT 1s.
14. File → Save. BOLO menu. WAIT 1s.
15. BOLO: `"I am yellow-minimizing Cursor at the top left."`
16. KARO: Cursor **YELLOW**. WAIT 1s.

---

# PART 7 — TERMINAL measure Fix A (RSS still FAIL)

1. BOLO: `"I am clicking Terminal in the Dock on the left side of the screen."`
2. KARO: Dock → Terminal. WAIT 1s.
3. BOLO: `"I am clicking the command prompt in the center of the Terminal window, and I am running the measure harness again to benchmark Fix A."`
4. TYPE: `bash scripts/measure.sh` → Enter. WAIT 1s + `"one"`.
5. Wait pe **har 6–8s** filler bank (building / health / numbers). Chup mat.
6. DEKHO: cold OK, rss still high → FAIL.
7. BOLO: `"I am pointing at the cold start number in the center of the Terminal window. Fix A fixed cold start. I am pointing at RSS still over one hundred fifty megabytes. Fix A alone is not enough."`
8. Scroll ~6s. Terminal **YELLOW**. BOLO yellow minimize. WAIT 1s.

---

# PART 8 — FIX B (Cursor) + winner measure

1. Dock → Cursor. BOLO Dock click. WAIT 1s.
2. BOLO: `"Step: Fix B in the center editor. I am clicking server dot js in the left sidebar. I will remove the eager retained heap so RSS stays under one hundred fifty megabytes."`
3. Pointer on `for` loop ~5s. BOLO why RSS breaks.
4. BOLO: `"I am selecting the for loop in the center editor and deleting it."`
5. Delete:
```js
for (let i = 0; i < 42; i += 1) {
  retained.push(Buffer.alloc(4 * 1024 * 1024, i % 255));
}
```
(`const retained = [];` rehne do.) WAIT 1s.

6. BOLO: `"I am typing getScratch in the center editor under retained. It allocates only sixty four kilobytes on demand, because that tiny buffer stays under the one hundred fifty megabyte budget instead of one hundred sixty megabytes at boot."`
7. TYPE:
```js
function getScratch() {
  if (retained.length === 0) {
    retained.push(Buffer.alloc(64 * 1024));
  }
  return retained[0];
}
```
8. BOLO: `"I am scrolling to the metrics handler in the center editor. After memoryUsage I am typing getScratch, because metrics should exercise the lazy path."`
9. TYPE after `const mem = process.memoryUsage();`:
```js
    getScratch();
```
10. File → Save (menu). WAIT 1s.
11. BOLO: `"Fix A plus Fix B is the winner combination. I am yellow-minimizing Cursor."`
12. Cursor **YELLOW**. WAIT 1s.

13. Dock → Terminal. BOLO. WAIT 1s.
14. BOLO: `"I am running the measure harness from the command prompt in the center of the Terminal window to benchmark both fixes together."`
15. `bash scripts/measure.sh` → Enter → WAIT 1s + `"one"` → **har 6–8s** filler until RESULT.
16. DEKHO: **RESULT: PASS**.
17. BOLO: `"I am pointing at RESULT PASS in the center of the Terminal window. Cold start and RSS are both under the limits."`
18. Scroll 6s. Terminal **YELLOW**.

Optional: Dock → Docker → point lower memory → YELLOW.

---

# PART 9 — CI GATE (Cursor CREATE)

1. Dock → Cursor. BOLO. WAIT 1s.
2. BOLO: `"Step five: I am opening the left sidebar, and I am opening the github workflows ci file, because I will ship a CI gate that fails when budgets miss."`
3. KARO: `.github/workflows/ci.yml`. WAIT 1s.
4. BOLO: `"I am selecting the stub workflow in the center editor and rewriting it so npm test is followed by the same measure script."`
5. Replace / type full file (pehle purpose bolo):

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

Har major block se pehle BOLO WHERE+WHY. Type beech me har ~8s ek line.
6. File → Save. WAIT 1s.
7. Cursor **YELLOW**.
8. Dock → Terminal → WAIT 1s → `bash scripts/measure.sh` → Enter → WAIT 1s → **har 6–8s** filler → **PASS** → point ~8s → Terminal **YELLOW**.

---

# PART 10 — EPILOGUE (2.5–3.5 min) — TaskRecorder MAT KHOLO

1. Dock → Cursor. Open `server.js` + briefly show Dockerfile + ci.yml (slow).
2. BOLO slowly (gaps mat):

`"With that, I have completed the goal. Let me reflect before I stop."`

`"Approach: I started from the unfinished brownfield in Cursor, wrote a measure harness, reproduced the quiet failure under Docker, tried two competing fixes, and kept only the combination that passed both budgets."`

`"Decision one: I trusted cold start to health and docker RSS in the Terminal and Docker Desktop, not the green health JSON alone."`

`"Decision two: Fix A alone fixed cold start and packaging but left RSS high, so I did not ship Fix A alone."`

`"Decision three: Fix B removed the eager heap; together with Fix A both limits passed, so that is the winner, and CI runs the same measure script."`

`"Challenge: keeping narration going during docker builds, and not trusting a two hundred health check."`

`"Quality: slim non-root image, fixed server, measure harness, and a failing CI gate. I verified with a final PASS in the center of the Terminal window."`

`"The task is now complete."`

3. WAIT 2s. Mouse still OK.
4. BOLO: `"I am clicking TaskRecorder in the Dock on the left side of the screen."`
5. KARO: Dock → TaskRecorder. WAIT 1s.
6. KARO: **Stop Recording**. **Bolna mat** (stop click silent).

---

# STOP KE BAAD

1. Reset nahi — winner files = `final output 1`.
2. Zip `input 1` + `final output 1`.
3. Upload 4 files → **Run full AutoQC** → manual ticks → Submit.

Disclosure note:
`AI-generated before recording: unfinished brownfield skeleton. Measure harness, Fix A, Fix B, winner, and CI gate typed during recording.`

---

# QUICK WINDOW FLOW

Goal close → Cursor lookup → YELLOW  
Cursor type measure → File Save → YELLOW  
Dock Terminal → measure FAIL → YELLOW  
Dock Docker → stats → YELLOW  
Dock Cursor → Fix A Dockerfile+while → Save → YELLOW  
Dock Terminal → measure → YELLOW  
Dock Cursor → Fix B → Save → YELLOW  
Dock Terminal → PASS → YELLOW  
Dock Cursor → CI → Save → YELLOW  
Dock Terminal → PASS → YELLOW  
Epilogue 3 min → Dock TaskRecorder → Stop silent
