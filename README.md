# Tumbuh harian

Tracker perkembangan diri: checklist harian, dasbor persentase, kesehatan, keuangan, rank Mobile Legends, dan target.
Satu file, tanpa instalasi: buka `index.html` di browser.

- Dibuka sebagai file biasa atau lewat GitHub Pages, data disimpan di browser perangkat itu saja (`localStorage`).
- Dibuka sebagai artifact claude.ai, data disimpan privat di akun dan bisa dipakai lintas perangkat.
- Cadangkan atau pindahkan data lewat **Atur → Cadangan data**.

Rank dihitung dalam bintang: Mythic 0 = 0, Honor 25, Glory 50, Immortal 100; Legend ke bawah bernilai minus
(5 divisi × 5 bintang). Koreksi lewat **Sesuaikan rank** kalau berbeda dengan di game.

Rumus utama: skor kebiasaan = `min(capaian / target, 1)`; persentase hari, bidang, dan periode adalah
rata-rata skor semua kebiasaan yang terjadwal. Hari ini ikut dihitung.
