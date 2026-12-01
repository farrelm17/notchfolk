# Log Iterasi — vision + mode cepat Notchfolk

## Ronde 1 — 2026-12-01 23:37 WIB
### Target
- Gate: G1 build daemon (baseline)
### Hasil
- G1 HIJAU: cargo build -p notchfolk-daemon --no-default-features, exit 0, 1m05s
- G2 HIJAU: target/debug/notchfolkd ada (227MB)
### Temuan arsitektur (riset, belum ubah kode)
- Provider dikirim PER-REQUEST via context JSON (controller.js:2953 aiSettings)
- brain.rs: Provider enum {Agy,Claude,Codex,Grok,Hermes,OpenAi,OhMyPi,Opencode}
- Hermes & OpenAi share openai::Client (brain.rs:113)
- openai.rs:270-274 stream_complete pakai "content": string polos -> vision perlu ubah jadi array
### Rencana
- Fitur Cepat: override provider di context (Shell only, risiko kecil)
- Fitur Vision: edit openai.rs content-array + slot gambar D-Bus (risiko besar)

## Ronde 2 — 2026-12-01 23:55 WIB
### Target
- Fitur "Cepat" (fast mode): tombol toggle di island, jawaban instan tanpa tool
### Perubahan
- gnome-extension/src/voice.js: signal fast-toggled, tombol pill "Cepat", setFastMode(), fast_mode di voiceContext
- gnome-extension/src/controller.js: _fastMode state, listener fast-toggled, kirim fast_mode ke context
- crates/.../assistant/mod.rs: field Context.fast_mode, start_brain paksa Provider::Hermes saat fast_mode
- gnome-extension/stylesheet.css: .notchfolk-voice-fast-on (hijau #30d158, teks #07140a, kontras 9.33:1)
### Keputusan desain (asumsi)
- "Cepat" = paksa jalur Hermes API (Provider::Hermes), TANPA ubah tool/instruksi (versi minimal,
  pasti kompilasi). Refinement "tanpa tool + instruksi ringkas" ditunda agar build tak gagal.
- Relay cepat localhost:20128 MATI (plan_expired 8 Nov) -> tak bisa dipakai.
### Gate
- G8 (node --check): dijalankan
- G1 (cargo build): sedang berjalan
