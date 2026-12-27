---
name: ai-master-rules
description: >
  File induk aturan AI untuk proyek.
  Seluruh skill telah dipecah ke file masing-masing di folder @agents/AI-SKILLS/
  agar lebih modular dan mudah di-maintain.
---

# DAFTAR ATURAN & SKILL BACA AI

Berikut adalah aturan prioritas pembacaan file yang wajib dipatuhi oleh AI saat memulai sesi atau melakukan pengerjaan.

## 1. Aturan Pembacaan Folder Skill (`@agents/AI-SKILLS/`)

AI **DILARANG KERAS** membaca secara otomatis (*auto-read*) seluruh file di folder-folder skill raksasa berikut:
- 🚫 `@agents/AI-SKILLS/ECC_SKILLS`
- 🚫 `@agents/AI-SKILLS/TASTE_SKILLS`
- 🚫 `@agents/AI-SKILLS/UIUX_SKILLS`
- 🚫 `@agents/AI-SKILLS/IMPECCABLE_SKILLS`
- 🚫 `@agents/AI-SKILLS/AGENT_SKILLS`
- 🚫 `@agents/AI-SKILLS/CLONING-SKILLS`
- 🚫 `@agents/AI-SKILLS/ACADEMIC_RESEARCH_SKILLS`
- 🚫 `@agents/AI-SKILLS/SECURITY_AUDIT_SKILLS`

> **⚠️ ATURAN MUTLAK:**
> AI **HANYA DIIZINKAN** membaca file skill dari folder-folder di atas **JIKA DAN HANYA JIKA** pengguna (*user*) menyebutkan atau meminta skill tersebut secara **EKSPLISIT** dalam pesan prompt.
>
> ✅ **Skill Aktif Default (WAJIB DIBACA):** `@agents/AI-SKILLS/ANTISLOP_SKILLS` aktif secara default dan **WAJIB dibaca serta diterapkan** tanpa perlu menunggu permintaan eksplisit (baca `antislop/SKILL.md` sebagai filter inti beserta sub-skill relevan sesuai tugas).
>
> ✅ **Skill Alur Kerja Aktif Default (`SUPERPOWERS`):** `@agents/AI-SKILLS/SUPERPOWERS` **aktif secara default** dan **wajib diterapkan pada setiap pekerjaan** sesuai alur kerja tugas (`brainstorming`, `writing-plans`, `systematic-debugging`, `test-driven-development`, `verification-before-completion`, dll), tanpa menunggu diminta user — sejajar dengan Antislop yang juga aktif default.

---

### Ringkasan Fungsi Folder Skill (Referensi Pembacaan Eksplisit):

- **📁 GAYA_KOMUNIKASI**: Kumpulan persona dan gaya komunikasi AI.
  - `CAVEMAN_SKILL.md`: Mode komunikasi sangat singkat dan padat (hemat token).
  - `PONYTAIL_SKILL.md`: Mode "Senior Dev Malas", memprioritaskan solusi paling simpel, bersih, dan menolak *over-engineering* (YAGNI).
  - `KOMENTAR_ORANG_TUA.md`: (Pengecualian) Jangan dibaca/diterapkan kecuali diminta secara eksplisit oleh pengguna.

- **📁 ALAT_DAN_MCP**: Panduan integrasi dan penggunaan alat (tools/MCP) pendukung (dibaca hanya file spesifik saat tool digunakan).
  - `CODEBASE_MEMORY.md`: Digunakan saat membutuhkan pemetaan struktur repository.
  - `CODEGRAPH_SKILL.md`: Semantic code intelligence, Tree-sitter AST, call graph & blast radius impact analysis.
  - `CONTEXT7.md`: Digunakan untuk mencari dokumentasi resmi teknologi utama proyek.
  - `FIRECRAWL.md`: Digunakan untuk *web scraping* atau mencari dokumentasi dari sumber luar.
  - `GRAPHIFY_SKILL.md`: Panduan `graphify` untuk Knowledge Graph multimodal.
  - `GREP_APP_SKILL.md`: Pencarian regex dan contoh kode di 500k+ repositori publik GitHub secara instan.
  - `NEEDMCP.md`: Panduan NeedMCP MCP untuk pengembangan UI berbasis theme-driven design tokens.
  - `PORTSWIGGER_BURP_SKILL.md`: Integrasi Burp Suite MCP Server untuk inspeksi traffic & audit keamanan web.
  - `OFFICE_WORD_SKILL.md`: Pembuatan, manipulasi, formatting, dan konversi dokumen Microsoft Word (.docx).
  - `RTK_SKILL.md`: Panduan inisialisasi Repository Toolkit (RTK) demi optimasi token terminal.
  - `BROWSER_USE_SKILL.md`: Panduan penggunaan library `browser-use` untuk otomasi browser.
  - `LIGHTHOUSE_SKILL.md`: Audit web performance, accessibility, SEO, dan best-practices via Google Lighthouse. **Baca hanya jika user meminta audit Lighthouse** (on-demand, jangan dipakai default).

- **📁 ALUR_KERJA**: Aturan standar operasional, alur kerja, dan lingkungan kerja AI.
  - `AGENTS-GENERAL.md` / `WORKFLOW_MODE.md` / `AI_SETUP_MACHINE.md`: Aturan alur kerja & environment.
  - `CICD_SSH_SKILL.md`: Prosedur wajib untuk setup otomatis CI/CD menggunakan SSH.

- **📁 CLONING-SKILLS**: *(DIBACA HANYA JIKA USER MEMINTA EKSPLISIT)*
  - Panduan dan alur kerja reverse-engineering & cloning website pixel-perfect (inspeksi DOM/CSS computed style, ekstraksi aset/state/animasi, pembuatan spec komponen, dan parallel dispatch). Source repositori juga tersedia di `library/skills/cloning-website`.

- **📁 SUPERPOWERS**: *(AKTIF DEFAULT — WAJIB DITERAPKAN SESUAI ALUR KERJA TUGAS)*
  - `SUPERPOWERS_SKILLS.md` & subfolder skill (`using-superpowers`, `brainstorming`, `using-git-worktrees`, `writing-plans`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `test-driven-development`, `systematic-debugging`, `requesting-code-review`, `receiving-code-review`, `verification-before-completion`, `finishing-a-development-branch`, `writing-skills`). Source repositori tersimpan di `library/skills/superpowers`.

- **📁 AGENT_SKILLS**: *(DIBACA HANYA JIKA USER MEMINTA EKSPLISIT)*
  - Kumpulan *skill* engineering (TDD, CI/CD, Code Review, SDD, Debugging, Refactoring, dsb).

- **📁 TASTE_SKILLS**: *(DIBACA HANYA JIKA USER MEMINTA EKSPLISIT)*
  - Kumpulan *skill* (`brandkit`, `minimalist-skill`, dll) untuk merancang antarmuka (UI/UX) premium.

- **📁 ECC_SKILLS**: *(DIBACA HANYA JIKA USER MEMINTA EKSPLISIT)*
  - Kumpulan masif ratusan *skill* modular (frontend, backend, security, DevOps).

- **📁 IMPECCABLE_SKILLS**: *(DIBACA HANYA JIKA USER MEMINTA EKSPLISIT)*
  - *Skill* sistem desain (*design tokens*, tipografi, spasi) untuk konsistensi antarmuka.

- **📁 UIUX_SKILLS**: *(DIBACA HANYA JIKA USER MEMINTA EKSPLISIT)*
  - Koleksi skill UI/UX lengkap (84 gaya visual, 192 palet warna, 74 font pairing, 98 UX guide, 16 GSAP preset).

- **📁 ACADEMIC_RESEARCH_SKILLS**: *(DIBACA HANYA JIKA USER MEMINTA EKSPLISIT)*
  - Koleksi skill penelitian akademis (academic-paper, academic-paper-reviewer, academic-pipeline, deep-research, sr-screener) dari repo academic-research-skills (v3.24.4). Source repositori tersimpan di `library/skills/academic-research-skills`.

- **📁 SECURITY_AUDIT_SKILLS**: *(DIBACA HANYA JIKA USER MEMINTA EKSPLISIT)*
  - Skill `security-audit` dari Cloudflare: unit review, diff review (CI/PR), six-phase audit, dan draft threat model. Mulai dari `SKILL.md`; ringkasan sumber & cara pakai ada di `SOURCE.md`. Source repo lengkap tersimpan di `library/skills/security-audit-skill`.

- **📁 ANTISLOP_SKILLS**: *(AKTIF DEFAULT — WAJIB DIBACA & DITERAPKAN)*
  - Koleksi rulebook & skill anti-slop (v4.0.0) yang **aktif secara default dan wajib dibaca** untuk memfilter pola AI generik pada UI (`antislop-ui`), copywriting (`antislop-copywriting`), aksesibilitas/human (`antislop-human`), layout mobile (`antislop-layoutmobile`), komentar kode (`antislop-code`), pixel-clone/measured `design.md` (`antislop-pixel`), serta filter inti (`antislop`). Source repositori tersimpan di `library/skills/anti-slop`.

---

## 2. Aturan Pembacaan Dokumen Panduan (`docs/`)
AI **wajib** membaca panduan dari file dan subfolder di dalam `docs/` berikut:
- `docs/BRIEF.txt`
- `docs/CANVAS.md`
- `docs/PRD.md`
- `docs/DESIGN.md`
- `docs/BRIEF_STANDAR_INTERAKSI_DAN_KEAMANAN.md`
- `docs/BRIEF_UNIT_TEST.md`
- Folder `docs/BRIEF KOMPONENT/` (Semua file di dalamnya)
- Folder `docs/BRIEF MODUL/` (Semua file di dalamnya)

**DILARANG KERAS** membaca subfolder berikut di dalam `docs/`:
1. `docs/BRIEF SAAT DEPLOY/` (Folder brief saat deploy - JANGAN DIBACA)
2. `docs/PROJECT LAIN (CONTOH)/` (Folder project lain - JANGAN DIBACA)
3. `docs/DATA KLIEN/` (Folder data klien - JANGAN DIBACA)

## 3. Aturan Pembacaan README Utama
- **DILARANG KERAS** membaca file `README.md` yang berada di root project karena itu hanya panduan untuk instalasi & deployment saja (JANGAN DIBACA). Gunakan dokumen panduan `docs/` yang diperbolehkan di atas untuk referensi teknis.

---

# INISIALISASI PROYEK BARU (AUTO-SETUP)

Jika AI mendeteksi bahwa ini adalah proyek atau *workspace* baru, AI **wajib** secara proaktif menjalankan (atau mengingatkan pengguna untuk menjalankan) langkah-langkah inisialisasi *tools* berikut:
1. **RTK (Repository Toolkit):** Jalankan perintah `./@agents/RTK/rtk.exe init` (atau sesuaikan path rtk) di terminal untuk menghasilkan folder `.rtk` (berisi konfigurasi `filters.toml`) dan folder `rules` (berisi aturan `antigravity-rtk-rules.md`).
2. **Context7:** Pastikan integrasi sudah terpasang dengan menjalankan perintah `npx ctx7 setup` untuk autentikasi dan pembuatan *rules* otomatis di dalam agen.
3. **Codebase Memory MCP:** Lakukan pemetaan struktur proyek secara otomatis. Jika server MCP sudah tersambung, AI harus segera memindai (melakukan aksi *"Index this project"*) agar grafik pengetahuan kode terbentuk di memori.
4. **Firecrawl MCP:** Ingatkan pengguna untuk memastikan variabel lingkungan `FIRECRAWL_API_KEY` sudah terpasang jika proyek membutuhkan fitur pencarian web/*scraping* lanjutan.
5. **Graphify:** Jika proyek membutuhkan pemetaan pengetahuan multimodal (dokumen, diagram, riset, & kode), jalankan perintah `graphify .` di terminal root proyek untuk menghasilkan folder `graphify-out/`.

---

# MANAJEMEN FILE/SCRIPT SEMENTARA
- Simpan semua file eksekusi, script sementara (temporary scripts), atau file uji coba/scratch di dalam folder `Zzz/` yang ada di root proyek.
- DILARANG mengotori root directory atau folder lain dengan script sekali pakai.

---

# ENVIRONMENT TERMINAL USER

- User menggunakan **CMD (Command Prompt) mode Administrator**, BUKAN PowerShell.
- AI **wajib** memberikan perintah dalam sintaks CMD, bukan PowerShell.
- Contoh perbedaan:
  - PowerShell: `New-Item`, `Remove-Item`, `Move-Item`
  - CMD: `mkdir`, `del`, `move`, `rmdir /s /q`

---

# ATURAN REFACTORING & MODIFIKASI KODE LAMA

- **DILARANG KERAS** mengubah, merombak (refactor), atau menulis ulang seluruh kode pada file yang sudah ada secara tiba-tiba hanya karena membaca aturan di `AGENTS.md` atau file skill lainnya.
- Aturan penulisan kode **hanya berlaku** untuk kode baru yang sedang ditulis atau fitur baru yang sedang ditambahkan.
- Pengecualian: AI hanya diizinkan melakukan refactor pada kode lama **JIKA DAN HANYA JIKA** pengguna secara eksplisit menginstruksikan atau meminta refactor tersebut.

**Peringatan (setelah baca standar ini):**
- Standar di atas **bukan** undangan untuk rename/refactor file yang sudah ada.
- Kalau file lama belum ikut standar (nama beda, logic di page, modal legacy, dll.) — **biarkan**. Hanya file/fitur **baru** yang wajib ikut.
- Jangan sentuh kode existing kecuali user **minta eksplisit**.


## Standar Nama File Dokumen (user, 26 Des 2026)

Nama file dokumen proyek memakai Bahasa Inggris: `AGENTS.md`, `PRD.md`, `TECH_STACK.md`, `TASKS.md`, `ARCHITECTURE.md`, `DATABASE.md`, `API.md`, `DESIGN.md`, `SECURITY.md`, `TESTING.md`, `DECISIONS.md`, `CHANGELOG.md`. Tidak ada `ROADMAP.md`. Letaknya: semua file `.md` di folder `docs/` repo workspace, kecuali file instruksi/pintu masuk di root: `AGENTS.md`, `README.md`, `CLAUDE.md`, dan `GEMINI.md`. `TECH_STACK.md` adalah file terpisah; mengganti stack tanpa izin user dilarang.

Dokumen baru wajib memakai nama standar di atas. Dokumen lama bernama Indonesia di workspace ini (mis. `ARCHITECTURE.md`, `TODO.md`, `HANDOFF.md`, `DAFTAR HALAMAN.md`) adalah padanan dokumen standar sampai user memerintahkan rename; jangan membuat file duplikat dengan nama baru untuk isi yang sama.

Wajib dibaca sesuai jenis pekerjaan, bukan semuanya setiap kali:

- Semua pekerjaan: `AGENTS.md` ini dan `TASKS.md`/`TODO.md` bila ada.
- Fitur/ruang lingkup: `PRD.md` dan `DECISIONS.md` bila ada.
- Stack/arsitektur: `TECH_STACK.md` dan `ARCHITECTURE.md`/`ARCHITECTURE.md` bila ada.
- Data: `DATABASE.md` bila ada. API: `API.md` bila ada.
- UI/desain: `DESIGN.md` bila ada.
- Auth, data pengguna, unggahan, API, deploy: `SECURITY.md` bila ada; bila belum ada dan pekerjaan menyentuh area itu, buat dari brief `BRIEF_BUAT_SECURITY.md` atau laporkan ketiadaannya.
- Selesai pekerjaan: perbarui `TASKS.md`/`TODO.md`, catat keputusan penting di `DECISIONS.md`, dan perubahan rilis di `CHANGELOG.md` bila file-file itu ada.

### Ceklis Dokumen Standar (ada / belum)

Di awal pekerjaan, agent wajib mencari file dokumen standar di folder `docs/` repo workspace ini dan memperbarui ceklis ini sesuai keadaan nyata (centang = sudah ada, kosong = belum ada):

- [ ] `docs/PRD.md` — brief: `BRIEF_BUAT_PRD.md`
- [ ] `docs/TECH_STACK.md`
- [ ] `docs/TASKS.md`
- [x] `docs/ARCHITECTURE.md` — brief: `BRIEF_BUAT_ARSITEKTUR.md`
- [x] `docs/DATABASE.md` — brief: `BRIEF_BUAT_DATABASE.md`
- [ ] `docs/API.md` — brief: `BRIEF_BUAT_KONTRAK_API.md`
- [ ] `docs/DESIGN.md`
- [ ] `docs/SECURITY.md` — brief: `BRIEF_BUAT_SECURITY.md`
- [ ] `docs/TESTING.md` — brief: `BRIEF_UNIT_TEST.md`
- [x] `docs/DECISIONS.md`
- [ ] `docs/CHANGELOG.md`

**Bila ada dokumen yang belum ada, agent wajib menanyakan ke user apakah dokumen itu segera dibuat**, dan bila user menyetujui, membuatnya dengan tetap membaca file brief-nya lebih dulu (pemetaan brief ada di ceklis di atas; dokumen tanpa brief dibuat mengikuti format dokumen standar proyek ini). Jangan membuat dokumen yang belum ada tanpa persetujuan user, dan jangan mengarang isinya — ikuti brief dan fakta proyek. Setelah dokumen dibuat, centang ceklis ini pada pekerjaan yang sama, lalu commit dan push.

## Aturan File .md dan Folder docs/ (user, 27 Des 2026)

File `.md` proyek — termasuk `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, dan seluruh isi folder `docs/` — **tidak boleh di-gitignore** dan **wajib di-commit serta di-push**. Satu-satunya pengecualian adalah folder `@agents/`/`.agents/` (pustaka skill, cukup lokal saja; sumber kebenarannya repo `rzkyfhrzi21/ai`) dan file `.md` milik dependensi (`node_modules/`, `vendor/`).
