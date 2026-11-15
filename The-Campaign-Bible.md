# The Campaign Bible

The story is a wrapper. The skills are real. Every mission in Road to Root is a genuine Linux privilege-escalation technique you will meet on real engagements and in CTFs — the fiction just gives you a reason to care who owns `uid=0`.

If you want the quickstart, go to [[Getting-Started]]. If you want the shape of a single lab, go to [[How-A-Chapter-Works]]. This page is the big picture: who you are, who you are hacking, and the rules the whole range plays by.

---

## Dramatis personae

Three parties, one engagement.

| Role | Who | What they want |
|---|---|---|
| **Operator** | **You** | Climb from `labuser1` to `root` on every box and read the flag |
| **BlackReef Security** | The red-team firm that pays you | A clean report per host: path, detection, fix |
| **Hollow Industries** | The client | Proof that the attacker can escalate, and a blue-team playbook to stop it |

- **You** are the *Operator*, a contractor for BlackReef.
- **BlackReef Security** is the consultancy that hired you out. They signed the contract.
- **Hollow Industries** is a mid-size logistics and data company with the usual sins: overworked admins, convenience hacks left in production, and nobody reading the audit logs. They *are* the range. Every host in the chapter roster below is one of their internal machines.

Codenames you will see on the boxes (`hollow-fileproc-01`, `hollow-backup-01`, …) all belong to Hollow Industries. The Docker service names (`target-suid`, `target-cron`) are what you actually `ssh` to.

---

## The premise and the rules of engagement

The rules of engagement (RoE) were signed before you landed. They read, in short:

> *Assume breach. Phishing succeeded — you have a standard user account on several internal hosts. Demonstrate what a real attacker could do next. Prove every root compromise by capturing the host flag. Write it up so our blue team can detect and fix it.*

That phrase **assume breach** does a lot of work. You never have to find the foothold — it is handed to you:

```text
user:     labuser1
password: password123
```

The entire campaign is about **what happens after the foothold**: the climb from user to root, one host, one root cause at a time.

**Proof of root** is non-negotiable. Every target hides the same file:

```bash
ls -l /root/flag.txt
# -rw------- 1 root root ... /root/flag.txt
```

Mode `0600`, owner `root:root`. `labuser1` cannot read it. If you can `cat /root/flag.txt` and get a line that starts `R2R{...}`, you were root — no hand-waving, no "I think I could have". That is the whole scoring rule.

---

## How a chapter works

Every host in the range is self-contained and runs the same five-step loop. [[How-A-Chapter-Works]] has the full tour; here is the skeleton.

1. **Briefing.** When you `ssh labuser1@target-suid`, the `/etc/motd` prints the in-world mission, and `~/MISSION.txt` carries the long version. That is your orders packet.
2. **Recon.** You enumerate the box. Each target has **one class of flaw** but **several independent paths** to root, so failing one does not end the chapter — you can still win from path B, C, D or E.
3. **Escalate.** You exploit a path. You become `root` (or an effective-UID 0 shell — see [[SUID-Privesc-Reference]] for what the `-p` flag is really doing).
4. **Capture.** You read `/root/flag.txt`. The flag format is `R2R{...}`. Pasting that string into your notes is the proof.
5. **Debrief.** The `WRITEUP.md` in the target folder shows **every** path, plus **detection** (what the log line, the audit event, the periodic scan would see) and **hardening** (the fix a real admin would ship). That is what BlackReef actually delivers to Hollow — see [[Blue-Team-Playbook]] for the pattern.

The `README.md` beside each target is the attacker-facing brief (try it yourself). The `WRITEUP.md` is spoilers. Open the WRITEUP only after you have the flag, or when you are stuck and ready to learn the path.

---

## Chapter log

The campaign grows one verified chapter at a time. A chapter lands only after every path has been run end-to-end and reaches `euid=0`.

| # | Chapter | Host (codename) | Theme | Status |
|---|---|---|---|:---:|
| 01 | **Set & Forget** | `target-suid` / `hollow-fileproc-01` | SUID convenience hacks — five independent paths on one jump box | Ready |
| 02 | **The 60-Second Window** | `target-cron` / `hollow-backup-01` | Root's timers trust the wrong things — five cron paths on a backup box | Ready |
| 03 | **The Trusted Shortcut** | `target-sudo` / `hollow-dmz-01` | Dangerous `sudoers` entries — five sudo paths on a DMZ box | Ready |
| 04 | **PATH Hijacking** | `target-path` / `hollow-ops-01` | Untrusted `$PATH` in a root context — three new paths (+2 reprised) on an ops box | Ready |
| 05 | Capabilities | — | `cap_setuid` on a non-SUID binary | Planned |
| 06 | Writable `/etc/passwd` | — | Weak file permissions on a sensitive file | Planned |
| 07 | NFS `no_root_squash` | — | An exported share mounts as root | Planned |
| 08 | Docker socket | — | `/var/run/docker.sock` exposed to a user | Planned |

Jump into the briefings at [[Chapter-01-Overview]], [[Chapter-02-Overview]], [[Chapter-03-Overview]], and [[Chapter-04-Overview]]. The station pages (for example [[C01-Station-A-GTFOBins-find]], [[C02-Station-E-Tar-Wildcard-Injection]]) are the step-by-step walkthroughs.

---

## Design principles

These are the rules every lab in this repo follows. If you build a new chapter (see [[Contributing-New-Chapters]]), you follow them too.

- **One root cause per box.** A lab teaches *one* idea well. Multiple *paths* to root inside that idea are encouraged — you learn by comparison. Chapter 01 is five SUID paths; Chapter 02 is five cron paths. You never mix "SUID + NFS" on the same box.
- **The flaw is a plausible human mistake.** No magic. Every planted vulnerability is something a tired admin, a 2 a.m. incident patch, or a deploy script could realistically leave behind.
- **Marked in the source.** The Dockerfile for every target has a visible section banner — `# === PLANTED SUID VULNERABILITIES ===`, `# === PLANTED CRON VULNERABILITIES ===` — with a per-station comment above each planted flaw explaining *what* was planted and *how to fire it*. The Dockerfile is teaching material; read it after you capture the flag.
- **Every exploit must actually fire.** No path ships until it has been run end-to-end, as `labuser1`, and reaches a shell with `euid=0`. No "this would work in theory".
- **Teach the fix, not just the break.** A path to root is not finished until the `WRITEUP.md` explains how to detect it and how to harden against it. Offense without defense is not the product.
- **Reset must be trivial.** One command puts any box back to pristine-vulnerable:

```bash
docker compose up --build --force-recreate target-suid
```

Burn the container, start again. That is why the whole thing runs in Docker.

---

## Why Docker

Containers are the right primitive for this range because:

- **Disposable.** You cannot "break" the box in a way that matters. `docker compose down` and rebuild.
- **Reproducible.** Every learner gets the exact same `uid`, `gid`, `PATH`, cron entry, mode bit, and flag.
- **Isolated.** The intentionally vulnerable stuff is pinned inside the container; the Docker bridge network `labnet` lets the `attacker` box reach targets by name without exposing anything to your real LAN.
- **Cheap.** No VMs to provision. No cloud bill. `docker compose up` on a laptop is the whole lab.

See [[Getting-Started]] for the minimum you need installed.

---

## What can't be done in a container

Honesty matters: a container is not a VM. Containers share the **host kernel**, so a class of privesc bugs cannot be practiced in this range safely:

- **Dirty COW** (CVE-2016-5195) — a kernel copy-on-write race.
- **Dirty Pipe** (CVE-2022-0847) — a kernel pipe-buffer bug.
- **PwnKit** (CVE-2021-4034) — a `pkexec` ring-0-flavoured user-space bug, but pinned to specific `polkit` versions you would not install on your laptop just for a lab.

Running a kernel exploit inside Docker would either not work (your host kernel has the fix) or pop a shell on **your actual machine**, which is the opposite of what a lab is for. For those, keep a small throwaway VM with an old kernel. Everything in the roster above is user-space misconfiguration and lives happily in Docker.

---

## Where next

- New here? [[Getting-Started]] — install Docker, start the range, land on your first box.
- Want the shape of one lab? [[How-A-Chapter-Works]].
- Jump into a chapter: [[Chapter-01-Overview]], [[Chapter-02-Overview]], [[Chapter-03-Overview]], [[Chapter-04-Overview]].
- Reference material: [[SUID-Privesc-Reference]], [[Cron-Privesc-Reference]], [[Blue-Team-Playbook]], [[Glossary]].
- Stuck? [[FAQ-And-Troubleshooting]].
