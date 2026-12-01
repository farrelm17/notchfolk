# Definisi "Done" — Tambah fitur vision + mode cepat di Notchfolk

## Tujuan (1 kalimat)
Tambahkan ke island Notchfolk dua kemampuan voice baru — **tombol "Cepat"** (jalur LLM
ringan instan, tanpa memory/skill/tool) dan **tombol "Tanya Layar"** (screenshot
layar dikirim ke model vision agar AI menjawab tentang isi layar) — dengan **rebuild
binary Rust** di laptop, dan **semua fitur bawaan yang sudah ada tetap berfungsi**
(tanpa regresi).

## Gate verifikasi
| ID | Gate | Mesin | Perintah | Kriteria HIJAU |
|----|------|-------|----------|----------------|
| G1 | build daemon | [LAPTOP] | `cd ~/notchfolk-build && cargo build -p notchfolk-daemon --no-default-features 2>&1 \| tail -5` | exit 0, tanpa `error[` |
| G2 | binary ada | [LAPTOP] | `ls -la target/debug/notchfolkd` | file ada, non-zero |
| G3 | unit test | [LAPTOP] | `cargo test -p notchfolk-daemon --no-default-features 2>&1 \| tail -8` | exit 0, 0 failed |
| G4 | lint | [LAPTOP] | `cargo clippy -p notchfolk-daemon --no-default-features -- -D warnings 2>&1 \| tail -5` | exit 0 |
| G5 | slot gambar di D-Bus | [LAPTOP] | `grep -n "image\|screenshot" src/daemon.js \| head` | ada method/arg gambar baru |
| G6 | tombol baru di UI | [LAPTOP] | `grep -n "Cepat\|Tanya layar\|screenshot" gnome-extension/src/voice.js \| head` | tombol Cepat & Tanya-layar terdaftar |
| G7 | fitur lama utuh (regression) | [LAPTOP] | `git diff --stat HEAD` + review | tidak ada file Music/Prayer/Timer/Reminders/Media yang perilakunya berubah |
| G8 | extension JS valid | [LAPTOP] | `node --check gnome-extension/src/voice.js` (jika berubah) | exit 0 |

## Batas lingkup (apa yang TIDAK dikerjakan)
- **JANGAN mengubah perilaku fitur bawaan**: Music, Prayer (BMKG/AlAdhan), Timer,
  Reminders, Media, Water, Calories, Weather, Calendar, Shelf, Usage, Lyrics.
  Hanya tambah, jangan ganti.
- Jangan upgrade dependensi mayor (`Cargo.toml`).
- Jangan mengubah provider default user (tetap `hermes`). Tombol "Cepat" adalah
  pilihan tambahan, bukan mengganti default.
- Jangan rebuild `notchfolk-shelf` / `notchfolk-whisper` (butuh GTK/Vulkan yang
  tidak tersedia). Cukup daemon.

## Kuota
- MAX_ROUNDS = 20
- WALL_CLOCK_BUDGET = 8 jam

## Yang HANYA user bisa verifikasi (di luar jangkauan skill)
- Apakah tombol "Cepat" / "Tanya Layar" **muncul rapi** di island (tampilan visual).
- Apakah klik tombolnya **benar-benar merespon** dan jawaban vision "melihat" layar.
- Kecepatan & kualitas jawaban "Cepat" terasa instan.

## Catatan realistis (jujur)
- Slot gambar di interface D-Bus `Ask(text, context)` **tidak ada** — menambah slot
  gambar butuh ubah binary Rust (`crates/notchfolk-daemon`). Ini bagian tersulit.
  Jika terbukti terlalu besar untuk satu malam, prioritas: **tombol "Cepat" dulu**
  (bisa lewat provider `openai-compatible`, tanpa ubah binary), lalu vision.
- "Cepat" via `openai-compatible` butuh relay yang terjangkau dari laptop. Relay
  cepat ada di NUC `localhost:20128` (tidak terjangkau laptop langsung tanpa
  kunci). Alternatif: jalur `openai-compatible` ke endpoint Hermes `:8642` dengan
  model instan — tapi itu tetap lewat Hermes. Perlu dievaluasi saat implementasi.
