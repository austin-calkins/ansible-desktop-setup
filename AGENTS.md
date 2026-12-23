# AGENTS.md

Ansible playbook that provisions a Linux desktop (Debian/Ubuntu and Arch/CachyOS) by running against `localhost`.

## Layout

| Path | Purpose |
| --- | --- |
| `local.yml` | The whole playbook. `ansible-pull` runs this file by default, so keep the name. |
| `files/ansible-install.sh` | Bootstrap: installs Ansible and the Galaxy collection and roles. |
| `files/sudoer_ansible` | Sudoers drop-in granting the `ansible` user passwordless root. |
| `README.md` | User-facing setup instructions. |
| `ansible_collections/` | Untracked, installed third-party code. Don't edit, search or commit it. |

## Safety

- **Pushing to `main` deploys.** The playbook sets up a cron job that runs `ansible-pull` from this repo every 10 minutes and applies it with root privileges. Work on a branch and don't push to `main` unless asked.
- **Running the playbook changes this machine.** It installs packages, adds a user and edits sudoers. Don't run it without being asked.
- A broken `files/sudoer_ansible` can break `sudo`. Check it with `visudo -cf files/sudoer_ansible` after any edit.
- Never commit secrets.

## Checking changes

```bash
ansible-playbook local.yml --syntax-check
ansible-playbook local.yml --check --diff --ask-become-pass   # dry run; some tasks may not simulate accurately
```

There are no tests or CI. `ansible-lint` and `yamllint` may not be installed.

## Conventions

- Support both OS families. Branch on `ansible_facts['os_family']` (`Debian` or `Archlinux`).
- Add native packages to **both** lists under `vars.package_names`; names can differ (`vim-nox`/`vim`, `gpg`/`gnupg`).
- Add GUI apps to the Flatpak task, using the Flathub application ID.
- Keep tasks idempotent. Prefer modules over `command`/`shell`.
- A new Galaxy collection or role must also be added to `files/ansible-install.sh`.
- Update `README.md` when behavior changes.

## Known issues

Found by reading the code; not reproduced on a running system. Don't fix them as a side effect of other work.

- The cron file is written to `/var/spool/cron/ansible`. Debian's cron reads `/var/spool/cron/crontabs/`, so the job likely never runs there.
- The playbook doesn't install or enable a cron daemon, which Arch/CachyOS may not have by default.
- Galaxy content is installed under the bootstrapping user's `~/.ansible`, so the `ansible` user's pull may not find `gantsign.visual-studio-code`.
- On Debian, VS Code is installed twice: by the role and as a Flatpak.
- The bootstrap script uses an Ubuntu PPA, which may fail on plain Debian.
- `robertdebock.autofs` is installed by the bootstrap script but unused.
