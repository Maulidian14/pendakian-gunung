# 🏔️ Pendakian Gunung — Menuju Puncak Senja

Game petualangan web (HTML5/Canvas + JavaScript) bertema pendakian gunung di Indonesia.
Daki **Gunung Senja** dari basecamp sampai puncak 900 m — lewati hutan, panjat tebing
pakai tangga & tali, hadapi hujan, kabut, dan malam. Jaga stamina & suhu tubuhmu!

**Main langsung:** https://maulidian14.github.io/pendakian-gunung/

## Cara main

| Aksi | HP (sentuh) | Keyboard |
|---|---|---|
| Gerak kiri/kanan | ◀ ▶ | ← → / A D |
| Lompat | LOMPAT | Spasi |
| Panjat tangga/tali | ▲ ▼ (di dekat tangga) | ↑ ↓ / W S |
| Ngobrol NPC | 💬 (di dekat pendaki) | E |
| Pakai tenda | tombol ⛺ di HUD | T |
| Mute / Jeda | tombol 🔊 / ⏸️ | M / P |

## Fitur

- 🗺️ Dunia side-view vertikal 3 zona: **Hutan** (0–400 m) → **Tebing** (400–800 m,
  tangga & tali) → **Puncak** (800–900 m, salju + bendera merah putih)
- 🎒 Item: air 💧, makanan 🍎, senter 🔦, tenda ⛺
- ⚡ **Stamina** — habis saat lari/lompat/memanjat, pulih saat diam/makan/minum
- 🌡️ **Suhu tubuh** — turun saat hujan/malam/kabut/ketinggian; naik dengan makan,
  api unggun di pos, dan istirahat di tenda. Suhu 0 = hipotermia → respawn di pos terakhir
- 🌦️ **Cuaca berubah berkala:** cerah → hujan → kabut → malam
- 🚩 **Pos pendakian 1–3** — checkpoint + api unggun + NPC pendaki dengan dialog lucu
  (Bang Raka, Mbak Sari, Kang Dedi)
- 🏆 Layar kemenangan di puncak + statistik waktu & item
- 🔊 Suara disintesis WebAudio: angin, hujan, kicau burung, musik pentatonik, efek suara
- 📱 Kontrol sentuh besar untuk HP + keyboard untuk desktop

## Teknis

Satu file `index.html` mandiri — CSS + JS inline, **tanpa dependensi eksternal**,
tanpa aset download. Semua gambar digambar di canvas, semua suara disintesis WebAudio.
Tinggal buka di browser, langsung bisa dimainkan.

## Lisensi

MIT
