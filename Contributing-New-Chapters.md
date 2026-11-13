# Contributing New Chapters

So you want to add a chapter — say Chapter 03 "Sudo Rules" or Chapter 08 "Docker Socket." Good. This page is the mechanical recipe: every file you need, what each one is for, where in the repo it lives, and the exact gates it has to clear before you open a pull request. Think of it as a build checklist with commentary.

Before you touch any code, read [[How-A-Chapter-Works]] (what a chapter is from the learner's point of view) and skim an existing chapter end-to-end — Chapter 02 is the freshest reference. Everything on this page is cross-checked against `targets/cron/` because that's the canonical example.

---

## 1. The lab template at a glance

Each chapter is **one Docker container** that represents one compromised host, exposing **one class of flaw** with several independent **paths** (usually five) to root. The learner SSHs in as `labuser1 : password123` and wins by reading `/root/flag.txt`.

The chapter ships as this bundle of files:

| Path | Purpose |
|---|---|
| `targets/<ch>/Dockerfile` | Base image + the planted flaw(s). The source doubles as teaching material. |
| `targets/<ch>/entrypoint.sh` | Starts whatever daemon the flaw needs (ssh, cron, etc.) and keeps the container alive. |
| `targets/<ch>/MISSION.txt` | In-world briefing, copied into `labuser1`'s home. What the learner reads first. |
| `targets/<ch>/motd` | A short banner printed on SSH login — codename, role, objective. |
| `targets/<ch>/README.md` | The *mission brief*: story, recon starter, stations by goal, progressive hints in `<details>` blocks — **no full solution**. |
| `targets/<ch>/WRITEUP.md` | The *debrief*: one block per station using the 7-part structure from [[How-A-Chapter-Works]] — Recon, Flaw, Exploit, Why it works, Detect, Harden, Real world. |
| `docker-compose.yml` | A service entry that builds the chapter and puts it on `labnet`. |
| `Makefile` | Shortcut targets: `up-<ch>`, `shell-<ch>`, `reset-<ch>`, `logs-<ch>`, `test-<ch>`. |
| `.github/workflows/ci.yml` | A job that builds the image, starts it, runs your self-test, and tears down. |
| `tests/verify_<ch>.sh` | The self-test that arms every path and asserts each one reaches root. |
| `README.md` (repo root) | A roster row for your chapter (host codename, root cause, difficulty, status). |
| `docs/CAMPAIGN.md` | An in-world chapter log entry. |

If any of those is missing, the chapter is not finished — CI, learners, or future-you will hit the hole.

---

## 2. File-by-file responsibilities

### `Dockerfile`

Start from `FROM ubuntu:24.04` unless your flaw genuinely needs something else. Install only the packages the flaw needs plus `openssh-server` for the foothold. Create the foothold account:

```bash
RUN useradd -m -s /bin/bash labuser1 \
    && echo 'labuser1:password123' | chpasswd
```

Then plant each station between the fences described in section 3. Finish with the flag block and copying `motd` / `MISSION.txt` / `entrypoint.sh` in, exactly as Chapter 02 does.

### `entrypoint.sh`

Minimum two jobs: start the daemon the flaw depends on (cron, nfsd, whatever), then `exec` sshd in the foreground so Docker keeps the container alive.

```bash
#!/bin/bash
set -e
service cron start || cron
exec /usr/sbin/sshd -D -e
```

The `-D` keeps sshd in the foreground; `-e` routes auth logs to stderr so `docker logs target-<ch>` shows login attempts.

### `MISSION.txt` and `motd`

Keep them short and operator-voiced. `motd` is the login banner; `MISSION.txt` is the real briefing (host, goal, first move, how many paths). No solutions. The learner should be able to start from these two alone.

### `README.md` (inside `targets/<ch>/`)

The mission brief. Sections, in order:

1. Briefing — in-world framing (2–4 sentences).
2. Objective — one line: become root, read `/root/flag.txt`.
3. Rules of engagement — how to connect, scope.
4. Recon starter — one or two commands to kick things off (**not** the answer).
5. The stations — a table that names each path by *goal*, not by solution.
6. Progressive hints inside `<details><summary>…</summary>…</details>` blocks.
7. Capture — what proves success.
8. A link to `WRITEUP.md`.

### `WRITEUP.md`

One block per station. Use the 7-part table from [[How-A-Chapter-Works]]: Recon → Flaw → Exploit → Why it works → Detect → Harden → Real world. End with a "Clean up / reset" note. The writeup is where defenders read the lesson, so detection and hardening get equal weight with the exploit.

---

## 3. The PLANTED VULNERABILITY comment pattern

This is the single convention that makes the repo self-teaching. Every planted flaw sits inside clearly fenced comments so a learner reading the Dockerfile can *see the lesson*. The pattern Chapter 02 uses:

```dockerfile
# === PLANTED CRON VULNERABILITIES ==========================================
# Each station is a root cron job that runs every minute and trusts something a
# low-privilege user can write. The cron ENTRIES themselves are correct
# (root-owned, 0644); the mistake is always in WHAT the job touches.

# --- Station A -- world-writable cron SCRIPT -------------------------------
#   The script root runs every minute is itself world-writable (0777).
#   exploit: append your commands to /opt/maint/rotate.sh, wait <=60s.
RUN mkdir -p /opt/maint \
    && printf '#!/bin/bash\n...\n' > /opt/maint/rotate.sh \
    && chmod 0777 /opt/maint/rotate.sh \
    && ...
# THE MISTAKE: chmod 777 on a script that root executes.
```

The rules:

| Element | Shape |
|---|---|
| Section header | `# === PLANTED <THEME> VULNERABILITIES ===` (open) / `# ===...===` (close). |
| Station header | `# --- Station X -- <one-line title> ---` with a 2–3 line description under it and the exploit cue on its own line. |
| The mistake | A trailing `# THE MISTAKE: <one sentence>` after each station's `RUN` — the human error in a single clear sentence. |

Keep the `RUN` steps for one station grouped so a learner reading top-to-bottom sees a station as a single thought.

---

## 4. Flag format

Exactly the same on every box so tests and tooling stay portable:

| Thing | Value |
|---|---|
| Path | `/root/flag.txt` |
| Owner | `root:root` |
| Mode | `600` |
| Content | `R2R{<memorable phrase tied to the chapter>}` |

From Chapter 02:

```dockerfile
RUN printf 'R2R{cr0n_runs_what_you_can_wr1te_m1nd_the_perms}\n' > /root/flag.txt \
    && chown root:root /root/flag.txt \
    && chmod 600 /root/flag.txt
```

The mode-600 flag is the whole point of the test: if a non-root user can read it, the setup is broken and the test's control check will catch it.

---

## 5. The self-test

Drop a `tests/verify_<ch>.sh` that runs **as `labuser1` inside the container** and does three things:

1. **Control** — try to read `/root/flag.txt` and *assert it fails*. If it doesn't, the setup is broken (a false pass is worse than a fail).
2. **Arm every path** — plant the payload for each station. Every payload writes the flag into a world-readable proof file (e.g. `/tmp/rtr_proof_a`). Only root can read the flag, so a proof file containing `R2R{` is cryptographic-grade evidence that root ran your code.
3. **Assert** — for every station, check the proof file exists and contains `R2R{`; count pass/fail; exit 0 only when every path passes.

For immediate flaws (SUID), the test triggers each path and reads the proof straight away. For time-based flaws (cron), it arms all paths and loops `sleep 10` up to ~150s, breaking early once all five proofs exist — see `tests/verify_cron.sh` for the pattern.

---

## 6. Wire it into CI

Add a `<ch>-lab` job to `.github/workflows/ci.yml` alongside `suid-lab` and `cron-lab`. Mirror the existing jobs — the recipe is: checkout → build the target → start it → `docker cp` the verify script in → run it as `labuser1` → tear down in an `always()` step.

Pick a `timeout-minutes` that matches your flaw's firing window:

| Flaw style | Timeout |
|---|---|
| Immediate (SUID, writable `/etc/passwd`, capabilities) | 2 minutes is plenty. |
| Scheduled (cron: every minute × 5 ticks) | 5 minutes, matching `cron-lab`. |
| Slow network / service restart | Bump as needed, but justify it. |

Keep `concurrency.cancel-in-progress: true` behaviour by not touching the file's top matter.

---

## 7. Docs updates

Two files, both small:

- **`README.md`** (repo root) — add a roster row with the chapter number, title, host codename, root cause in one phrase, difficulty range, and a `Ready` status marker once CI is green.
- **`docs/CAMPAIGN.md`** — add an in-world chapter log entry in the same voice as Chapters 01 and 02: who this host is to Hollow Industries, why the flaw ended up there, and the one-line lesson ("**This is where you learn that…**").

Those two lines are what makes a chapter feel like part of the campaign rather than an orphan container.

---

## 8. Running it pre-publish

Before you open the PR, run the full loop on your own machine from the repo root:

```bash
docker compose build                   # must succeed clean
docker compose up -d target-<ch>       # start the target
make test-<ch>                         # arms every path, asserts root
docker compose down -v                 # tear down and reclaim volumes
```

The test's last lines should read:

```text
  PASS=N  FAIL=0   (expected: N pass / 0 fail)
  ALL <CH> PATHS REACH ROOT -- OK
```

If any station fails, fix the Dockerfile — never the test — until you see `N/N`. A path that doesn't fire in the test is a path that doesn't exist.

Also sanity-check the reset guarantee:

```bash
docker compose up -d --build --force-recreate target-<ch>
```

That single command must return the box to pristine-vulnerable. If it doesn't, something in your Dockerfile is building state the recreate can't replace.

---

## 9. Opening the PR

The repo's PR template already lists the gates. In practice your PR body should contain:

- **What** the chapter teaches, in one sentence (the root cause + the operator-voice lesson).
- **Paths** — the list of stations, by goal.
- **Evidence** — paste the final block of your local `make test-<ch>` run (the `PASS=N FAIL=0` summary), and name the CI job that goes green.
- **Docs** — confirm you updated the roster row and `docs/CAMPAIGN.md`.
- **Reset** — confirm `--force-recreate` returns to pristine.

Green required before merge:

| Check | What it proves |
|---|---|
| `build` job | All images build cleanly. |
| `<ch>-lab` job | Every path still reaches root on a fresh container. |
| Existing lab jobs | You didn't regress Chapters 01 or 02. |

Once CI is green and a maintainer has run the box themselves, flip the roster row from `Planned` to `Ready` and you're done.

Welcome to the campaign. See [[Home]] for the full chapter map, [[The-Campaign-Bible]] for voice and lore, and [[References-And-Further-Reading]] when you're scouting ideas for the next flaw to plant.
