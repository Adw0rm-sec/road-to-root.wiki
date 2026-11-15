# Getting Started

You need Docker. Check with `docker --version` and `docker compose version`.

```bash
git clone https://github.com/Adw0rm-sec/road-to-root.git
cd road-to-root
make up
make attacker
ssh labuser1@target-suid    # password: password123
```

`make up` starts two containers on a private network called `labnet`: an attacker box, and `target-suid` for Chapter 01. From the attacker, the target name resolves. Password is `password123`. You are uid 1001.

Read `/root/flag.txt`. Only root can.

Other hosts:

```bash
make up-cron     # then ssh labuser1@target-cron
make up-sudo     # ssh labuser1@target-sudo
make up-path     # ssh labuser1@target-path
```

Skip SSH with `docker exec -it -u labuser1 target-suid bash`.

Broke the box? `make reset-suid` (or `reset-cron`, `reset-sudo`, `reset-path`) rebuilds it. `make down` stops everything.

What to run first is on the [README](https://github.com/Adw0rm-sec/road-to-root#start). Then open the matching chapter: [[Chapter-01-Overview]], [[Chapter-02-Overview]], [[Chapter-03-Overview]], [[Chapter-04-Overview]].
