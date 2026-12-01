# Project notes for AI agents

## Git identity: personal account only

This is a personal project. All git and GitHub activity for this repository uses the owner's
personal GitHub account `hubs99git`, never a work account, even when developed on a work machine.

The repository is https://github.com/hubs99git/powerzone (remote `origin`, SSH).

Per-repository settings make this automatic once configured. They live in `.git/config`, which is
not pushed, so repeat them on every new machine (including Windows):

```sh
git config user.name "hubs99git"
git config user.email "197105373+hubs99git@users.noreply.github.com"
git config core.sshCommand "ssh -i ~/.ssh/id_ed25519_personal -o IdentitiesOnly=yes"
```

The key `~/.ssh/id_ed25519_personal` is registered on the personal GitHub account. On a new machine,
generate a new key with `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_personal` and add its `.pub`
half at https://github.com/settings/ssh/new.

Do not use the `gh` CLI for this repository unless it is signed in as `hubs99git`; on the current
machine it is signed in to a work account.

## Platform

Target platform is Windows. Do not introduce macOS-only tools or bash-only scripts.
