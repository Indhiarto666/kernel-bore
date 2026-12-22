# Kernel BORE source package — Zero-Day 7.3.7-bore

BORE (Burst-Oriented Response Enhancer) is a scheduler patch by Masahito Suzuki (firelzrd) that scores tasks by their recent CPU burst length and demotes CPU hogs, so short interactive work keeps the CPU. This repo holds the exact patch and config used for the Zero-Day kernel.

## Contents

- `0001-linux7.3-rc2-bore-7.0.0.patch` — BORE 7.0.0 against linux 7.3-rc2: 14 files, +947 / −11, adds `kernel/sched/bore.c` (530 lines) and `include/linux/sched/bore.h`.
- `config-7.3.7-bore` — exact build config: `CONFIG_SCHED_BORE=y`, `CONFIG_HZ=1000`, `CONFIG_PREEMPT=y` (full preempt), `CONFIG_MIN_BASE_SLICE_NS=2000000`, `CONFIG_LOCALVERSION="-bore"`, `CC_OPTIMIZE_FOR_PERFORMANCE`, gcc Ubuntu 13.3.0, localmodconfig trim for an AMD A8-7410 laptop.

## How it works

- **Burst penalty.** `update_curr_bore()` accumulates `burst_time` per task. `calc_burst_penalty()` takes `log2p1(burst_time)`, subtracts a tolerance (`sched_burst_penalty_offset`, default 24), scales by `sched_burst_penalty_scale` (default 1536, `>> 10`), caps at `MAX_BURST_PENALTY` (`(40 << 8) - 1`). `effective_prio_bore()` adds `penalty >> 8` to `static_prio` and reweights the task through `reweight_task_fair()`, so a long burst loses deadline priority. Kernel threads are not penalised.
- **Sleep credit.** `bore_credit_ns` is capped at `sched_credit_cap_us` (default 16000 µs = 16 ms); on `ENQUEUE_WAKEUP` the task's deadline is moved earlier by the credit, so a process that just woke from sleep gets scheduled sooner.
- **Burst inheritance.** `sched_burst_inherit_type` default 2 (inherit + ancestor), cached for `sched_burst_cache_lifetime` (75000000 ns = 75 ms, sampled up to 63 tasks). `CLONE_THREAD` inherits from the thread group, so a shell that forks a build is not punished for its child's CPU time.
- **Slice protection.** `sched_burst_protect_slice_lv` default 1 (range 0–3); futex waiters are skipped, and a heavier waker can cancel protection (`do_preempt_weight`).
- **Base slice.** Minimum 2 ms at HZ 1000 (`nsecs_per_tick * ceil(min_base_slice / nsecs_per_tick)`), versus EEVDF's 0.70 ms × (1 + ilog(ncpus)).

## Why it is worth it

- **Responsiveness under load.** Compiles, `ffmpeg`, backups and `apt` at 100% CPU no longer starve the terminal or desktop; the Kconfig states the goal as better interactive responsiveness under heavy background load with little impact on fairness.
- **Runtime toggle.** `sched_bore` (0/1) switches the whole thing off through a static key and reweights every task — A/B comparison without a reboot.
- **Tunable.** Everything sits in `/proc/sys/kernel/`: `sched_bore`, `sched_burst_inherit_type` (0–2), `sched_burst_smoothness` (0–3), `sched_burst_penalty_offset` (0–63), `sched_burst_penalty_scale` (0–4095), `sched_burst_cache_lifetime`, `sched_burst_protect_slice_lv` (0–3), `sched_credit_cap_us` (0–1000000).
- **Small footprint.** Two new files, 14 touched, no ABI or userspace change — it lives inside `sched/fair.c`'s existing EEVDF path.

## Backport notes (6.8.12)

- The patch targets linux 7.3-rc2 and will likely NOT apply cleanly to 6.8.12 — `sched/fair.c` changed heavily between versions (7.3 splits `reweight_entity` / `reweight_eevdf`). Treat it as reference material, not plug-and-play.
- Usage: take a vanilla source tree, `git apply` / `patch -p1` the patch, resolve conflicts in `kernel/sched/fair.c` + `core.c`, enable `CONFIG_SCHED_BORE=y`, then adjust the config (do not copy the 7.3 config verbatim onto 6.8; run `make olddefconfig`).
- The config here comes from localmodconfig on an AMD A8-7410 laptop — many drivers are disabled; do not use it verbatim on other machines.
