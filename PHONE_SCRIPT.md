# PHONE SCRIPT — Dawn (approved idea pe locked)

Studio status: Task **2hib41e2** = **In Progress** (idea approved).  
**Metadata.rtf** = Mercor download at `/Users/dsthakur/mercor/dawn/Metadata.rtf` (project folder me **nahi** — recording pe mat dikhao).

**Request / Goal (EXACT — TaskRecorder + Goal.txt + Metadata Request):**
> I will diagnose why an existing unfinished Node.js microservice looks healthy but silently breaks a hard production constraint (RSS must stay under 150MB and cold start under 3.0s under a synthetic burst). In Cursor I will reproduce the quiet failure from logs and metrics hooks, implement two competing fixes on camera, measure both against the limits, and ship only the winner with a CI gate that fails if the limit is missed—for a small platform team that cannot raise the memory budget.

**Metadata Task Description (Mercor download — mat badal):**
1. Investigate Node.js metrics and reproduce silent constraint violations under burst load.
2. Observe real-time container memory and startup latency in Docker Desktop.
3. Implement two competing architectural optimizations in Cursor.
4. Benchmark both approaches against the 150MB RSS and 3.0-second cold start limits.
5. Ship the winning optimization along with an automated CI enforcement gate.

Topology: Cursor LOOKUP → Docker LOOKUP → Cursor MODIFY → Docker LOOKUP → Cursor MODIFY → Cursor CREATE

Apps (TaskRecorder): **Cursor**, **Docker Desktop**, **Terminal.app**  
(Terminal measure commands ke liye — idea supporting = Docker Desktop; Terminal add karo.)

Rule: pehle **BOLO**, phir **KARO/TYPE**. Type chup. 5s+ silent mat. Paste mat. AI OFF.

Project: `/Users/dsthakur/mercor/dawn/quiet-fail-service`

---

# PART 0 — RECORD SE PEHLE (camera OFF)

1. DND. Slack/Studio/browser band. Insightful minimize.
2. Accessibility Inspector on, window band.
3. Docker Desktop running. Cursor AI OFF.
4. `cursor --classic /Users/dsthakur/mercor/dawn/quiet-fail-service`
5. Sidebar me hona chahiye: `server.js`, **naive** `Dockerfile`, `docker-compose.yml`, stub `.github/workflows/ci.yml`, `package.json`, `README.md` — **scripts/measure.sh NAHI** (tu type karega reproduce ke liye).
6. TextEdit: sirf `Goal.txt` (exact Goal).
7. TaskRecorder Goal = exact Goal. Apps = Cursor, Docker Desktop, Terminal.app.
8. Terminal title blank +:
   ```bash
   cd /Users/dsthakur/mercor/dawn/quiet-fail-service
   export PS1='%1~ %# '
   DISABLE_AUTO_TITLE=true
   set_blank_title() { print -Pn "\e]0;Terminal\a" }
   precmd_functions=(set_blank_title)
   print -Pn "\e]0;Terminal\a"
   clear
   ```

**Metadata.rtf:** path = `/Users/dsthakur/mercor/dawn/Metadata.rtf` only. Project/`input 1`/`final output` me mat dalna. Recording screen pe **mat** kholna.

---

# PART 1 — START

1. Record → TaskRecorder minimize.
2. Goal window.
3. BOLO: `"I will be beginning my task soon. Here is the workflow I have in mind."`
4. BOLO: `"I have an unfinished Node service that looks healthy on health checks but quietly breaks one hundred fifty megabytes RSS and three second cold start. I will reproduce that with Docker metrics, try two competing fixes, keep the winner, and add a CI gate."`
5. Goal band.

---

# STEP 1 — Metadata #1 (investigate + reproduce setup)

1. Cursor → `server.js`.
2. BOLO: `"Step one: I am investigating the Node metrics and startup path in the center editor to understand the quiet failure."`
3. Point buffer loop + busy-wait.
4. BOLO: `"I am pointing at the eager buffer pool and the warm-up busy wait. These can push RSS and cold start over budget while health still returns okay."`
5. Open naive `Dockerfile`.
6. BOLO: `"I am pointing at the naive Dockerfile in the center editor: latest tag and root user. Packaging is unfinished."`
7. Open stub `ci.yml` briefly — no budget gate.
8. BOLO: `"CI only runs a unit stub. There is no budget gate yet."`

---

# CREATE measure harness (DevOps — reproduce ke liye)

BOLO: `"To reproduce the quiet failure with numbers, I am writing a measure harness in the center editor that builds the image, times cold start to health, reads container RSS, and prints PASS or FAIL."`

New file `scripts/measure.sh` — TYPE:

```bash
#!/usr/bin/env bash
set -uo pipefail
IMAGE=quiet-fail-service:local
NAME=qfs-measure
LIMIT_RSS=150
LIMIT_COLD=3.0
docker build -t "$IMAGE" .
docker rm -f "$NAME" >/dev/null 2>&1 || true
start=$(python3 -c 'import time; print(time.time())')
docker run -d --name "$NAME" -p 3000:3000 "$IMAGE" >/dev/null
until curl -sf http://127.0.0.1:3000/health >/dev/null 2>&1; do sleep 0.1; done
cold=$(python3 -c "import time; print(round(time.time() - $start, 2))")
sleep 1
raw=$(docker stats --no-stream --format '{{.MemUsage}}' "$NAME" | awk '{print $1}')
rss=$(python3 -c "
u='$raw'
n=float(''.join(c for c in u if c.isdigit() or c=='.'))
unit=''.join(c for c in u if c.isalpha()).lower()
if unit.startswith('gi'): n*=1024
elif unit.startswith('ki'): n/=1024
print(round(n,1))
")
docker rm -f "$NAME" >/dev/null 2>&1 || true
echo "cold_start_s=$cold (limit $LIMIT_COLD)"
echo "rss_mb=$rss (limit $LIMIT_RSS)"
python3 -c "c=float('$cold'); r=float('$rss'); print('RESULT:', 'PASS' if (c <= $LIMIT_COLD and r <= $LIMIT_RSS) else 'FAIL')"
```

Save.

---

# STEP 2 — Metadata #2 (Docker memory / startup observe) + FAIL

1. Terminal.
2. BOLO: `"Step two: I am running the measure harness from the command prompt in the center of the Terminal window, then I will observe memory and startup in Docker Desktop."`
3. RUN: `bash scripts/measure.sh`
4. Build ke dauran bolo: building image, waiting for health, reading RSS.
5. DEKHO: `RESULT: FAIL` (cold ~5s, rss >150).
6. BOLO: `"I am pointing at RESULT FAIL. Cold start and RSS are both over the hard limits while health was okay."`
7. Docker Desktop → memory/stats point.
8. BOLO: `"I am pointing at container memory in Docker Desktop. This is the quiet failure a green health check hides."`

---

# STEP 3 — Metadata #3 (Fix A — first competing optimization)

Approved idea Fix A: lean packaging + defer non-critical init.

1. BOLO: `"Step three: I am implementing the first competing optimization in the center editor. I am replacing the naive root latest Dockerfile with a slim non-root image, and removing the blocking warm-up wait so cold start can drop under three seconds."`
2. `Dockerfile` **replace** TYPE:

```dockerfile
FROM node:20-slim
WORKDIR /app
RUN useradd --user-group --create-home --shell /bin/false app
COPY package.json ./
COPY server.js ./
USER app
EXPOSE 3000
CMD ["node", "server.js"]
```

3. `server.js` — DELETE busy-wait:

```js
while (Date.now() - bootStarted < 4500) {
  // warm-up spin
}
```

4. Save.

---

# STEP 4 — Metadata #4 (benchmark Fix A)

1. BOLO: `"Step four: I am benchmarking Fix A against one hundred fifty megabytes RSS and three seconds cold start."`
2. RUN: `bash scripts/measure.sh`
3. DEKHO: cold OK, **RSS still FAIL**.
4. BOLO: `"Fix A fixed cold start and improved packaging, but RSS is still over one hundred fifty megabytes. Fix A alone is not enough."`
5. Optional: Docker Desktop pe memory point.

---

# STEP 5 — Metadata #3 cont. / #4 cont. (Fix B) + winner

Approved idea Fix B competing path — RSS side (eager heap).

1. BOLO: `"I am implementing the second competing optimization in the center editor. I am removing the eager retained heap so RSS can stay under one hundred fifty megabytes."`
2. DELETE:

```js
for (let i = 0; i < 42; i += 1) {
  retained.push(Buffer.alloc(4 * 1024 * 1024, i % 255));
}
```

3. TYPE:

```js
function getScratch() {
  if (retained.length === 0) {
    retained.push(Buffer.alloc(64 * 1024));
  }
  return retained[0];
}
```

4. `/metrics` me `getScratch();` after `memoryUsage()`.
5. Save.
6. RUN: `bash scripts/measure.sh` → **PASS** (benchmark both / winner).
7. BOLO: `"I am pointing at RESULT PASS. Comparing both fixes: Fix A won cold start and packaging; Fix B won RSS. The winner is keeping both measured changes."`
8. Winner = slim Dockerfile + no busy-wait + lazy buffers.

---

# STEP 6 — Metadata #5 (ship winner + CI gate)

1. Open `.github/workflows/ci.yml`.
2. BOLO: `"Step five: I am shipping the winning optimization with a CI gate in the center editor so the build fails if RSS or cold start miss the limit."`
3. Stub TODO hatao / replace — TYPE full file:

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

4. Optional: README me 2 line decision record (numbers).
5. RUN: `bash scripts/measure.sh` → PASS.
6. BOLO: `"The gate is green."`

---

# EPILOGUE (~3 min)

BOLO:
- `"With that, I have completed the goal."`
- Verification / decisions / tip (health lies; measure RSS + cold start).
- `"The task is now complete."`
→ Stop (click mat bolo).

---

# STOP KE BAAD

1. `deliverables-pack/final output 1/` = winner project.
2. Zip: `input 1` + `final output 1`.
3. Metadata.rtf: Studio auto-draft check → Request = exact Goal; steps recording se match → upload (zip ke bahar).
4. AutoQC → manual checks → Submit for Review.

Disclosure:
`"AI-assisted before recording: unfinished brownfield app skeleton with naive Dockerfile and stub CI. The measure harness, Fix A, Fix B, winner selection, and CI budget gate were typed during the recording."`

---

# QUICK

1. LOOKUP server + naive Dockerfile  
2. TYPE measure.sh → FAIL + Docker stats  
3. Fix A: slim Dockerfile + delete while → measure (RSS still fail)  
4. Fix B: lazy buffers → PASS  
5. CI gate → PASS  
6. Epilogue → Stop  

```bash
bash scripts/measure.sh
```
