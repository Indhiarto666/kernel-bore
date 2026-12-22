# Kernel BORE source package — Zero-Day 7.3.7-bore

## Contents

- `0001-linux7.3-rc2-bore-7.0.0.patch` — BORE 7.0.0 patch (Masahito S / firelzrd) used in this build: 14 files, including `kernel/sched/bore.c`.
- `config-7.3.7-bore` — exact build config: `CONFIG_SCHED_BORE=y`, HZ 1000, full preempt, LOCALVERSION `-bore`, vanilla base linux-7.3.7, gcc Ubuntu 13.3.0, localmodconfig trim for an AMD A8-7410 laptop.

## Backport notes (6.8.12)

- The patch targets linux 7.3-rc2 and will likely NOT apply cleanly to 6.8.12 — `sched/fair.c` changed heavily between versions. Treat it as reference material, not plug-and-play.
- Usage: take a vanilla source tree, `git apply` / `patch -p1` the patch, resolve conflicts in `kernel/sched/fair.c` + `core.c`, enable `CONFIG_SCHED_BORE=y`, then adjust the config (do not copy the 7.3 config verbatim onto 6.8; use `olddefconfig`).
- The config here comes from localmodconfig on a low-end laptop — many drivers are disabled; do not use it verbatim on other machines.
