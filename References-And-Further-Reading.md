# References and Further Reading

Every chapter in this lab stands on top of other people's work. This page is
the curated shortlist of what you should actually bookmark, read, and run
alongside the stations. If you only save one page from this wiki, save this
one.

New to any of this? Start with [[Getting-Started]], run [[Chapter-01-Overview]]
and [[Chapter-02-Overview]], then come back here to go deeper on whatever
technique bit you.

---

## 1. GTFOBins — the single most-used link in this repo

- Site: <https://gtfobins.github.io/>

GTFOBins catalogs Unix binaries that can be abused to break out of restricted
shells, read files, write files, or escalate to root when the binary is
`SUID-root`, callable via `sudo`, or holds Linux capabilities. Every SUID
station in this wiki — [[C01-Station-A-GTFOBins-find]],
[[C01-Station-B-GTFOBins-python]] — lifts its one-liner straight from
GTFOBins. Learn to read a GTFOBins entry fluently and half of
[[SUID-Privesc-Reference]] is already in your head.

## 2. HackTricks — the field manual

- Book: <https://book.hacktricks.xyz/>

Carlos Polop's HackTricks is the closest thing offensive security has to a
pragmatic Wikipedia. The "Linux Privilege Escalation" section covers SUID,
`sudo`, capabilities, cron, PATH, NFS, Docker socket, and kernel exploits with
copy-pasteable commands and "why this works" notes.

## 3. PayloadsAllTheThings — the payload drawer

- Repo: <https://github.com/swisskyrepo/PayloadsAllTheThings>

A giant, battle-tested collection of payloads and bypasses. For this lab, the
"Methodology and Resources/Linux - Privilege Escalation.md" file is the one to
read; it mirrors HackTricks but is organized by injection primitive.

## 4. The Filesystem Hierarchy Standard

- Spec: <https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html>

Every PATH-hijack station in this wiki
([[C01-Station-C-PATH-Hijack]], [[C02-Station-D-Cron-PATH-Hijack]]) lives
because someone misunderstood which directories a root process trusts. FHS
tells you what each directory is *supposed* to hold. Read the one-page summary
of `/bin`, `/usr/bin`, `/usr/local/bin`, and `/tmp`.

## 5. Linux man pages — the ground truth

These are the primary source. Prefer the man page over any blog. Each link is
to `man7.org`, which renders the current upstream man pages.

| Topic | Command | Link |
|---|---|---|
| Linux capabilities | `man 7 capabilities` | <https://man7.org/linux/man-pages/man7/capabilities.7.html> |
| SUID semantics | `man 2 setuid` | <https://man7.org/linux/man-pages/man2/setuid.2.html> |
| How exec drops / keeps privilege | `man 2 execve` | <https://man7.org/linux/man-pages/man2/execve.2.html> |
| Cron table format | `man 5 crontab` | <https://man7.org/linux/man-pages/man5/crontab.5.html> |
| Cron daemon behavior | `man 8 cron` | <https://man7.org/linux/man-pages/man8/cron.8.html> |

On the lab's attacker box (`docker exec -it attacker bash`) you can read all
of these offline too:

```bash
man 7 capabilities
man 5 crontab
```

## 6. Tools you will actually use

The attacker container builds these in at `/opt/tools/`; see
[[Getting-Started]] for how to copy them to a target.

- **LinPEAS** — <https://github.com/peass-ng/PEASS-ng> — one-shot Linux
  enumeration script; flags SUID, cron, PATH, caps, and more in color-coded
  output. Prefetched as `/opt/tools/linpeas.sh`.
- **linux-exploit-suggester** — <https://github.com/mzet-/linux-exploit-suggester>
  — maps the target's kernel version to candidate kernel exploits.
  Prefetched as `/opt/tools/linux-exploit-suggester.sh`.
- **pspy** — <https://github.com/DominicBreuker/pspy> — unprivileged
  process-and-filesystem spy; the only sane way to confirm a cron job is
  actually firing (see [[Chapter-02-Overview]]).

## 7. Courses and books

Pick one and commit to it; all three cover the same ground with different
teaching styles.

| Resource | Format | Why it's worth your time |
|---|---|---|
| Tib3rius — "Linux Privilege Escalation for OSCP and Beyond" (Udemy) | Video + vulnerable VM | Short videos, each with an exercise; the OSCP-adjacent standard. |
| HTB Academy — "Linux Privilege Escalation" path | Guided labs | Deeper than most; the capabilities and D-Bus modules are gold. |
| TryHackMe — "Linux PrivEsc" room | Guided lab | Free tier; good for a first pass before this repo. |

## 8. CVEs every Linux operator should recognize

These are *kernel / system-service* bugs you cannot practice inside Docker
(see the "What can't be done in a container" note in the project `README.md`),
but you must know them by name because they still show up on real engagements
and in CTF scoping docs.

- **CVE-2021-3156 — "Baron Samedit"** — heap overflow in `sudo` reachable by
  any local user; instant root on unpatched boxes.
- **CVE-2021-4034 — "PwnKit"** — argv-handling bug in `polkit`'s `pkexec`;
  trivially weaponized local root for a decade of distros.
- **CVE-2023-4911 — "Looney Tunables"** — buffer overflow in `glibc`'s
  `GLIBC_TUNABLES` env parsing; local root on most Linux distros shipped
  2023-10 and earlier.

For each, read the original write-up, not just the CVE entry — Qualys
published full technical analyses of all three.

---

Where next? Jump back to [[Home]], pick an unfinished station from the
[[_Sidebar]], or skim [[FAQ-And-Troubleshooting]] if a lab is acting up.
