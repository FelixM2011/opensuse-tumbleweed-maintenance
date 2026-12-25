---
name: opensuse-tumbleweed-maintenance
description: openSUSE Tumbleweed updates, rollbacks, Snapper snapshots, and GPU setup.
version: 1.0
author: Felix Morocutti <https://github.com/FelixM2011>
license: MIT
metadata:
  hermes:
    tags: [opensuse, tumbleweed, linux, system-administration, snapper]
---

# openSUSE Tumbleweed – Updates & Rollback

## When to use

User asks about openSUSE systems: update/rollback/Snapper topics (Tumbleweed host or current 16.x desktops), Agama/YaST installation questions, or console repository setup for a fresh Leap installation from USB stick.

System runs Tumbleweed + XFCE on btrfs with Snapper and snapper-grub-plugin; 16+ desktops (Leap/KDE, Agama-installed) are separate machines — clarify which system is being addressed before each answer.

## Always-valid rules

1. **Live check before answering** – what auto-updates depends on installed packages/trainers; documentation alone is insufficient. Execute commands first, then answer from results.
2. **No surprise changes**: user wants auto-updates only with explicit opt-in. Formulate every automation recommendation as trade-off + reversibility (Snapper snapshots make them recoverable). Never run `zypper update/dup` without explicit approval.
3. **Sudo**: prefer read-only command variants; if root is needed, pass the exact command and let user execute it themselves — terminal session has no root here. For root-only steps never wait for approval: write a sudo command block directly into the deliverable.
4. **Never address wrong machine:** local Hermes terminal line reaches only the host (which itself is called Tumbleweed!) — never user desktop VM/PC. Before any "live-checked" statement about user's system: compare session context vs `/etc/os-release`, if in doubt get output from user; screenshot is their trusted source.

## Pitfalls

- `autorefresh=1` in `/etc/zypp/repos.d/*.repo` = only "reload repo on manual zypper call" – **not** a scheduled update mechanism. Never equate with auto-update, otherwise user (rightfully) gets concerned.
- File/unit existence ≠ activity: a timer/service must be checked via `systemctl list-timers --all` / status as *running* before claiming something updates automatically.
- **Don't confuse `dp` vs `dup` on Tumbleweed:** `zypper up` only updates already installed packages in place and doesn't change package set; the real system update is **`sudo zypper dup`** (distro upgrade: solver re-resolves entire system against current snapshot, may add/replace packages). User occasionally forgets the correct command – for questions about "the update command in console" directly name `zypper dup` and briefly distinguish `up` vs `dup`.
- **Repo URLs only pass live-verified**: deriving long host+path patterns from memory is forbidden — instead extend a known-working sibling entry (e.g. OSS URL of user) or real mirror directory listing. The exact `repodata/repomd.xml` must return HTTP 200 before the zypper command goes to user; arch segment exactly `x86_64`. For fresh minor releases update repodata may not yet be published — then honestly say "not online yet" instead of guessing.

## Workflow for update questions

1. Clarify what is being asked (repo refresh vs package updates vs auto-reboot); for "update command in console" the answer is `sudo zypper dup`.
2. Live check: `systemctl list-timers --all` | grep -iE 'zypp|post-install'; `rpm -q post-install`; `cat /etc/post-install/*.sh 2>/dev/null`; `grep -rE '^(autorefresh|enabled)' /etc/zypp/repos.d/`.
3. Answer from results: what runs automatically (timer + script), what not, and how to trigger manually (`sudo zypper ref && sudo zypper up` or `dup`).

## Rollback workflow (Snapper)

1. **Inventory:** `sudo snapper --color=never ls` → snapshot numbers with creation time + description; identify pre-update state ("before update" / "updated packages").
2. **Rollback:** `sudo snapper rollback <num>` sets that snapshot as default boot target, then reboot (`systemctl reboot`). After reboot: system is on old state again — new snapshots are created automatically from there.
3. **Single file restore (no full rollback):** `sudo snapper --config root diff <num> /path/to/file` shows changes; `sudo snapper --config root undochange <num>..0 /path/to/file` restores file to snapshot state without reboot.
4. **Cleanup:** old snapshots accumulate — check limits via `sudo snumber --color=never list-config`; delete manually only with explicit user approval (`sudo snapper delete <range>`).

## Repository setup for fresh Leap installation (console)

When installing openSUSE Leap from USB stick and repositories need to be set up in console before YaST/Agama:

1. **Check current repos:** `zypper lr -d` — note which are enabled/disabled, autorefresh on/off.
2. **Add/replace repo:** `sudo zypper ar <url> <alias>` (e.g. OSS mirror); for Tumbleweed→Leap migration use `sudo zypper migration` only if explicitly requested.
3. **Refresh metadata:** `sudo zypper ref` — verify HTTP 200 on repomd.xml before proceeding; arch segment exactly `x86_64`.
4. **Never guess repo URLs**: derive from known-working sibling entry or real mirror directory listing; live-verify with `curl -I <url>/repodata/repomd.xml` expecting HTTP 200.

## GPU setup (NVIDIA on Tumbleweed)

For NVIDIA GPUs on openSUSE Tumbleweed:
1. **Check current driver:** `nvidia-smi` or `lspci -k | grep -A 2 VGA`.
2. **Install recommended driver:** `sudo zypper install nvidia-gl-G05` (or newer G-series as available); reboot after installation.
3. **Verify:** `nvidia-smi` should show GPU + driver version; for CUDA workloads check `nvcc --version` if toolkit installed.

## Notes

- This skill covers general openSUSE Tumbleweed maintenance patterns; specific server configurations may vary — always live-check before making claims about auto-update status or snapshot availability.
- For Agama-installed Leap 16+ desktops: these are separate machines from the Tumbleweed host; clarify which system is being addressed before each answer.