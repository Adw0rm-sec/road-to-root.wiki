# How a chapter works

One host. One idea. Several ways that idea becomes root.

A chapter page tells you the question to ask and links the stations. A station page has four parts:

1. **Spot it** — the command, and what the interesting line looks like.
2. **Do it** — the commands from `labuser1` to the flag.
3. **Why** — the one mechanism, in a few sentences.
4. **Fix** — the change that removes the bug.

Read the station after you have tried the check. The commands are the lesson. The long version used to repeat them as a story, a diagram, and a timeline. That is gone.

Cron and service stations copy bash out before the job exits:

```bash
cp /bin/bash /tmp/rootbash && chmod 6777 /tmp/rootbash
/tmp/rootbash -p
```

`-p` keeps root on a shell that was started as root. A setuid shell needs it too, unless the exploit already called `setuid(0)`.

When the flag prints, you are done with that path. Reset and try the next station on the same host.
