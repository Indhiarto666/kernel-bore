# Kernel BORE source package — Zero-Day 7.3.7-bore

Isi:
- `0001-linux7.3-rc2-bore-7.0.0.patch` — patch BORE 7.0.0 (Masahito S / firelzrd) yang dipakai di build ini, 14 file, kernel/sched/bore.c dll.
- `config-7.3.7-bore` — config build persis: CONFIG_SCHED_BORE=y, HZ 1000, full preempt, LOCALVERSION "-bore", vanilla base linux-7.3.7, gcc Ubuntu 13.3.0, localmodconfig trim buat laptop AMD A8-7410.

Catatan backport ke 6.8.12:
- Patch ini target linux 7.3-rc2, di 6.8.12 kemungkinan TIDAK apply bersih — sched/fair.c berubah banyak antar versi. Anggap bahan referensi, bukan plug-and-play.
- Cara pakai: ambil source vanilla, `git apply` / `patch -p1` patch-nya, selesaikan conflict di kernel/sched/fair.c + core.c, aktifkan CONFIG_SCHED_BORE=y, sesuaikan config (jangan copy mentah config 7.3 ke 6.8, pakai olddefconfig).
- Config di sini hasil localmodconfig laptop kentang, banyak driver dimatikan — jangan dipakai mentah di mesin lain.
