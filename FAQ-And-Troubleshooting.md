# FAQ and Troubleshooting

Stuck? Start here. Every answer below is tied back to the real files that ship
with this lab, so the fix is the fix — not a workaround.

If your issue isn't here, read [[Getting-Started]] end-to-end once more, then
check the chapter-specific pages ([[Chapter-01-Overview]], [[Chapter-02-Overview]])
and their stations.

---

## 1. `docker compose` command not found

**Symptom**

```text
docker: 'compose' is not a docker command.
```

or

```text
command not found: docker-compose
```

**Why it happens**

This lab uses **Compose v2**, which is the subcommand form `docker compose`
(two words, a space). Compose v1 was the separate binary `docker-compose` (one
word, a hyphen) and reached end-of-life in 2023. The `Makefile` and every doc
in this repo use v2.

**Fix**

Install a current Docker Desktop (macOS / Windows) or the `docker-compose-plugin`
package (Linux). Then verify:

```bash
docker compose version
```

You want `Docker Compose version v2.x` or newer. If you must stay on v1, every
`docker compose` in this repo becomes `docker-compose`, and the `Makefile`
line

```text
COMPOSE := docker compose
```

has to be overridden, for example:

```bash
make up COMPOSE=docker-compose
```

Upgrading is the real fix.

---

## 2. Can't resolve `target-suid` (or `target-cron`) from the attacker

**Symptom** — from inside the `attacker` container:

```text
ssh: Could not resolve hostname target-suid: Name or service not known
```

**Why it happens**

Containers resolve each other by name **only when they share a user-defined
Docker network**. In this repo that network is `labnet`, declared at the bottom
of `docker-compose.yml`:

```text
networks:
  labnet:
    driver: bridge
```

Every service (`attacker`, `target-suid`, `target-cron`) joins it with
`networks: [labnet]`. If you started the attacker and the target through
separate `docker run` commands, or edited the compose file, they are on
different networks and DNS between them is dead.

**Fix**

Bring the range up through `make up` (or `make up-cron`) so Compose wires both
sides onto `labnet`, then confirm:

```bash
docker network inspect labnet
```

Both containers must appear under `Containers`. If one is missing, run the
right `make up*` target again.

---

## 3. `Permission denied` on `/root/flag.txt`

**Symptom**

```text
cat: /root/flag.txt: Permission denied
```

**Why it happens**

Both targets create the flag like this:

```text
chown root:root /root/flag.txt
chmod 600 /root/flag.txt
```

Mode `600` means **read + write for the owner, nothing for anyone else**, and
the owner is `root`. `labuser1` is not root. That `Permission denied` is the
whole lab — it is telling you you haven't escalated yet.

**Fix**

Don't try to read the flag as `labuser1`. Pick a station from
[[Chapter-01-Overview]] or [[Chapter-02-Overview]], land a root shell, then
read it. On the SUID box the flag is
`R2R{su1d_b1ts_are_forever_check_your_perms}`; on the cron box it's
`R2R{cr0n_runs_what_you_can_wr1te_m1nd_the_perms}`. If you see anything else,
you're looking at the wrong file.

---

## 4. Cron never fires on `target-cron`

**Symptom** — you planted a payload, you waited two minutes, nothing happened.

**Why it happens**

Chapter 02 depends on the `cron` daemon being alive inside the container. Our
entrypoint handles it:

```bash
# targets/cron/entrypoint.sh
service cron start || cron
exec /usr/sbin/sshd -D -e
```

If someone (you, a test script, a stray `pkill`) stopped cron, no station in
Chapter 02 can ever fire.

**Fix**

From the attacker, log into `target-cron` as `labuser1` and check:

```bash
service cron status
pgrep -a cron
```

You should see a running `cron` process. If it's dead, you can either rebuild
the box fresh with `make reset-cron`, or get a maintenance shell with
`make shell-cron` and run `service cron start` manually. Also confirm you put
your payload in the right place — `ls -la /etc/cron.d/` lists the five root
cron entries (`rtr-rotate`, `rtr-backup`, `rtr-jobs`, `rtr-health`,
`rtr-archive`).

---

## 5. `rm: Operation not permitted` on `/tmp/rootbash`

**Symptom** — you want to clean up and try another station, but:

```text
rm: cannot remove '/tmp/rootbash': Operation not permitted
```

**Why it happens**

Every Chapter 02 exploit uses the same trick: have root `cp /bin/bash
/tmp/rootbash && chmod 6777 /tmp/rootbash`. That leaves a SUID-root copy of
`bash` sitting in `/tmp`. But `/tmp` is **sticky** (mode `1777`), which means
only the file's owner (root) can delete files in it — even though the directory
is world-writable. You are `labuser1`; you can't `rm` a file root owns.

**Fix**

Become root first using the file you just planted, **then** delete it:

```bash
/tmp/rootbash -p          # -p keeps the SUID effective uid (root)
# id
# uid=1000(labuser1) gid=1000(labuser1) euid=0(root) ...
rm -f /tmp/rootbash
exit
```

The `-p` flag is the magic — without it, `bash` drops privileges back to
`labuser1` on startup and the trick dies. See [[Cron-Privesc-Reference]] for
the full "SUID bash" pattern.

---

## 6. `/tmp/rootbash` is a directory, not a file

**Symptom**

```text
cp: cannot create regular file '/tmp/rootbash': Is a directory
```

or, worse, your SUID-bash drop silently does nothing because it landed inside
a directory.

**Why it happens**

A classic self-inflicted trap: you pre-created `/tmp/rootbash` as a directory
(for example `mkdir /tmp/rootbash` before the real exploit, or an earlier
payload used `cp -r`). Now when root tries `cp /bin/bash /tmp/rootbash`, cp
copies **into** the directory as `/tmp/rootbash/bash`, which is not SUID and
not where your exploit expects it.

**Fix**

Get a maintenance shell and clean up as root, since labuser1 can't:

```bash
make shell-cron      # root shell on the cron target
rm -rf /tmp/rootbash
exit
```

Then re-run the station cleanly. If your own payload created the directory,
scrub that too before planting again.

---

## 7. SSH host-key mismatch after a rebuild

**Symptom** — after `make reset-suid` or `make reset-cron`:

```text
@@@ WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! @@@
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
```

**Why it happens**

A rebuild generates a fresh SSH host key in the new container. Your attacker's
`~/.ssh/known_hosts` still remembers the old one and refuses to connect.
That's SSH doing its job — in this lab it is a false alarm.

**Fix**

From inside the attacker:

```bash
ssh-keygen -R target-suid
ssh-keygen -R target-cron
```

That drops the stale entries. Re-connect and accept the new fingerprint.

---

## 8. Apple Silicon (ARM) — "platform mismatch" or exec format error

**Symptom** — on an M1/M2/M3/M4 Mac:

```text
WARNING: The requested image's platform (linux/amd64) does not match
the detected host platform (linux/arm64/v8) ...
```

or binaries silently crash with `exec format error`.

**Why it happens**

The lab targets are `ubuntu:24.04`, which Docker will pull as `linux/arm64/v8`
on Apple Silicon by default. That's **fine** for most of the stations, but a
few tools (and some legacy demos you'll meet later) only ship amd64. Running
amd64 images under Rosetta also changes some SUID edge cases.

**Fix**

Pin the whole range to `linux/amd64` in one of two ways. Simplest, one-shot:

```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64
make reset-suid
make reset-cron
```

Permanent, in `docker-compose.yml`, add a `platform:` line to each service:

```text
target-suid:
  build: ./targets/suid
  platform: linux/amd64
  ...
```

Run `make up` / `make up-cron` after either change.

---

## 9. "I rebooted the box — my planted payloads are still there"

**Symptom** — you want a clean run, but old scripts you dropped in
`/opt/jobs/`, `/opt/maint/bin/`, or `/opt/data/` are still there.

**Why it happens**

`docker stop` + `docker start` keeps the container's writable filesystem
layer. Nothing you planted goes away. The labs are designed to be **rebuilt**,
not restarted.

**Fix**

Use the Makefile's reset targets — they pass `--build --force-recreate` so
Docker tears the container down and builds it again from the Dockerfile:

```bash
make reset-suid       # rebuild Chapter 01 to pristine-vulnerable
make reset-cron       # rebuild Chapter 02 to pristine-vulnerable
```

For a full wipe (containers *and* built images):

```bash
make clean
```

---

## 10. The flag doesn't look like `R2R{...}`

**Symptom** — you got a root shell, `cat` some file, and it isn't a flag.

**Why it happens**

Only one file on each target is the flag, and it is always `/root/flag.txt`.
Any other file you stumble across (an old payload, a scratch note, something
cron wrote under `/var/log/rtr/`) is noise.

**Fix**

As root:

```bash
cat /root/flag.txt
```

Expect exactly one of:

| Chapter | Target        | Flag                                                    |
|---------|---------------|---------------------------------------------------------|
| 01      | `target-suid` | `R2R{su1d_b1ts_are_forever_check_your_perms}`           |
| 02      | `target-cron` | `R2R{cr0n_runs_what_you_can_wr1te_m1nd_the_perms}`      |

Anything else means you're reading the wrong file or you aren't actually root
yet — recheck with `id` (look for `uid=0` or `euid=0`).

---

## 11. Makefile cheatsheet

Every command in the repo is wrapped in the top-level `Makefile`. Run
`make help` for the live list; here it is annotated.

| Target        | Underlying command                                                                | What it does                                                             |
|---------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| `help`        | pretty-print `Makefile`                                                           | Default target. Lists every other target with one-line descriptions.     |
| `up`          | `docker compose up -d --build attacker target-suid`                               | Build + start the **SUID** range (Chapter 01).                           |
| `up-cron`     | `docker compose up -d --build attacker target-cron`                               | Build + start the **cron** range (Chapter 02).                           |
| `down`        | `docker compose down`                                                             | Stop and remove every container on `labnet`.                             |
| `attacker`    | `docker exec -it attacker bash`                                                   | Drop into a shell on the attacker box.                                   |
| `shell-suid`  | `docker exec -it target-suid bash`                                                | **Root** shell on `target-suid` (for inspecting or resetting state).     |
| `shell-cron`  | `docker exec -it target-cron bash`                                                | **Root** shell on `target-cron`.                                         |
| `reset-suid`  | `docker compose up -d --build --force-recreate target-suid`                       | Rebuild Chapter 01 back to pristine-vulnerable.                          |
| `reset-cron`  | `docker compose up -d --build --force-recreate target-cron`                       | Rebuild Chapter 02 back to pristine-vulnerable.                          |
| `logs-suid`   | `docker logs -f target-suid`                                                      | Tail `sshd -e` auth logs from the SUID target.                           |
| `logs-cron`   | `docker logs -f target-cron`                                                      | Tail auth logs from the cron target.                                     |
| `test-suid`   | copy + run `tests/verify_suid.sh` as `labuser1`                                   | Self-test every Chapter 01 station; fast.                                |
| `test-cron`   | copy + run `tests/verify_cron.sh` as `labuser1`                                   | Self-test every Chapter 02 station (~2 min — cron must tick).            |
| `ps`          | `docker compose ps`                                                               | Range status at a glance.                                                |
| `clean`       | `docker compose down --rmi local`                                                 | Full teardown — containers **and** locally built images.                 |

`shell-suid` / `shell-cron` give you an **unprivileged-of-the-lab-fiction** root
shell as a maintenance door — they bypass the whole exercise. Use them to
inspect or clean up, not to "solve" a station.

---

## Still stuck?

- Re-read [[How-A-Chapter-Works]] and the station page you're on.
- Check [[Blue-Team-Playbook]] — it names the exact commands the defenders
  would use to spot each path, which doubles as a sanity check for attackers.
- Open an issue on the repo with: `make ps` output, the station you're on, the
  command you ran, and the error verbatim.
