# SOP Operasional ARTEX-AI sebagai Alat Penetration Testing untuk RED Team

| | |
|---|---|
| **Nomor Dokumen** | SOP/REDTEAM/ARTEX/001 |
| **Versi** | 1.0 |
| **Tanggal Terbit** | 2026-11-29 |
| **Klasifikasi** | RAHASIA / TERBATAS (Internal RED Team) |
| **Pemilik Dokumen** | Koordinator RED Team / Tim VAPT |
| **Platform** | ARTEX — Autonomous Multi-Agent Penetration Testing (self-hosted, Go + PostgreSQL) |
| **Lisensi Alat** | AGPL-3.0 + ketentuan penggunaan ofensif (lihat `LICENSE`, `README.md`) |

> **PERINGATAN HUKUM.** ARTEX adalah alat keamanan ofensif otonom. SOP ini **hanya** untuk pengujian terhadap sistem milik instansi sendiri atau sistem yang telah memberikan **otorisasi tertulis eksplisit**. Pengujian di luar scope yang disetujui, atau tanpa Surat Tugas/Rules of Engagement yang sah, adalah pelanggaran hukum dan kebijakan. Tanggung jawab hukum sepenuhnya berada pada operator.

---

## 1. Tujuan

SOP ini menetapkan langkah baku, sistematis, dan dapat diaudit bagi anggota RED Team untuk menjalankan ARTEX-AI sebagai platform VAPT otonom — mulai dari persiapan otorisasi, deployment, hardening, eksekusi task, pengawasan human-in-the-loop, validasi temuan berbasis bukti, hingga pelaporan dan pembersihan pasca-insiden.

## 2. Ruang Lingkup

Berlaku untuk seluruh kegiatan pengujian keamanan (web, API, infrastruktur) yang menggunakan ARTEX di lingkungan Instansi Pemerintah, pada aset yang telah masuk dalam scope engagement resmi. Tidak berlaku untuk pengujian ad-hoc tanpa surat tugas.

## 3. Prinsip Operasi (Wajib Dipatuhi)

1. **No authorization, no scan** — tidak ada aktivitas tanpa Surat Tugas + Rules of Engagement (RoE) + scope tertulis.
2. **Scope-bound** — ARTEX hanya mengeksplorasi aset yang didefinisikan pada `task_scope`; aset di luar scope tidak disentuh.
3. **Human-in-the-loop untuk aksi berisiko** — gunakan *interception gate* untuk perintah destruktif.
4. **Evidence-first** — setiap temuan harus terikat pada request/response yang membuktikannya (status `verified`).
5. **Least noise** — gunakan *noise profile* dan *budget* agar tidak mengganggu layanan produksi.
6. **Auditable** — seluruh aksi agent tercatat (activity log, traffic, llm_usage). Jangan menonaktifkan pencatatan.

---

## 4. Peran & Tanggung Jawab (RACI)

| Aktivitas | Koordinator RED Team | Operator ARTEX | Reviewer/QA | PIC Sistem Target |
|---|---|---|---|---|
| Otorisasi & RoE | A/R | I | C | C |
| Deployment & hardening | A | R | C | I |
| Definisi scope | A | R | C | C |
| Eksekusi task | I | R | I | I |
| Approval aksi berisiko | A | R | I | I |
| Validasi temuan | C | R | A/R | I |
| Pelaporan | A | R | R | I |
| Cleanup pasca-engagement | A | R | C | I |

*R = Responsible, A = Accountable, C = Consulted, I = Informed.*

---

## 5. Prasyarat

**Infrastruktur operator (mesin RED Team, terisolasi dari jaringan produksi bila memungkinkan):**
- Linux x86_64 (disarankan) dengan Docker + Docker Compose, atau binary native.
- PostgreSQL (disediakan otomatis oleh `docker compose`).
- RAM ≥ 8 GB, disk ≥ 20 GB (image menyertakan toolchain scanner).
- Konektivitas keluar ke endpoint LLM (Anthropic/OpenAI/relay) atau Ollama lokal.

**Kredensial & dokumen:**
- Surat Tugas / Surat Otorisasi pengujian yang ditandatangani.
- Rules of Engagement (RoE): jendela waktu, aset in-scope/out-of-scope, aksi terlarang, kontak eskalasi.
- API Key LLM (`ANTHROPIC_API_KEY` atau `OPENAI_API_KEY`) — disimpan aman, tidak di-commit.

**Toolchain (sudah termasuk di image Docker):** `nmap`, `nuclei`, `httpx`, `katana`, `ffuf`, `dalfox`, `sqlmap`, `bbot`, `curl`, `npm`, dll.

---

## 6. Prosedur Operasional (Fase 0–9)

### FASE 0 — Persiapan & Otorisasi (sebelum menyentuh alat)

| Langkah | Aksi | Output/Verifikasi |
|---|---|---|
| 0.1 | Verifikasi Surat Tugas & RoE sah dan masih berlaku. | Dokumen ditandatangani, dalam jendela waktu. |
| 0.2 | Finalisasi daftar aset **in-scope** (domain, subdomain, IP, port, aplikasi) dan **out-of-scope**. | Tabel scope disetujui PIC sistem. |
| 0.3 | Tetapkan aksi terlarang (mis. DoS, brute-force masif, perubahan data) & jendela maintenance. | Tercatat di RoE. |
| 0.4 | Siapkan kanal eskalasi (kontak PIC bila terjadi gangguan layanan). | Nomor/kontak siaga. |
| 0.5 | Isolasi lingkungan operator; catat IP sumber pengujian (untuk whitelisting & atribusi). | IP operator didaftarkan ke PIC. |

> **Gate:** Jangan lanjut ke Fase 1 bila ada satu pun item 0.1–0.5 belum lengkap.

---

### FASE 1 — Instalasi & Deployment

**Opsi A — Docker Compose (direkomendasikan):**

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env
# Edit .env: set POSTGRES_PASSWORD yang kuat, dan (opsional) ANTHROPIC_API_KEY
docker compose up -d --build
```

**Opsi B — Script satu-klik:**

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
./install.sh     # pilih ① all-Docker atau ② local build
```

**Ambil setup token (wajib untuk klaim pertama):**

```bash
docker compose logs artex | grep "Setup token"
```

**Verifikasi:**
1. Buka `http://localhost:8787`.
2. Pada halaman `/setup`, masukkan setup token → buat akun admin dengan password kuat.
3. Pastikan UI dapat diakses dan database terhubung (Dashboard tampil).

> **Catatan jaringan:** UI default bind ke `127.0.0.1`. Untuk akses dari mesin lain, gunakan SSH tunnel atau reverse proxy — **jangan** mengekspos port 8787 langsung ke jaringan luas. Bila harus, set `ARTEX_BIND_ADDR=0.0.0.0` hanya di lab terisolasi.

---

### FASE 2 — Hardening & Konfigurasi Keamanan Platform

| Langkah | Aksi | Alasan |
|---|---|---|
| 2.1 | Pastikan `keys/secret.key` ter-generate (mode 0600) dan **di-backup terpisah**. Untuk deployment tanpa disk persisten, set `ARTEX_SECRET_KEY` (32 byte, `openssl rand -base64 32`). | Secret di DB (API key, kredensial target, evidence) dienkripsi AES-256-GCM. Kehilangan key = kehilangan secret. |
| 2.2 | Aktifkan **Untrusted-output boundary** (default ON). Jangan set `ARTEX_UNTRUSTED_BOUNDARY=0`. | Membingkai output tool sebagai data → mitigasi prompt injection dari respons target. |
| 2.3 | Bila di belakang reverse proxy, set `ARTEX_TRUSTED_PROXIES` ke CIDR proxy agar rate-limit login benar. | Mencegah satu IP mengunci login seluruh user. |
| 2.4 | Set **Run Budgets** agar task tidak membengkak: `ARTEX_TASK_BUDGET_TOKENS`, `ARTEX_TASK_BUDGET_TURNS`, `ARTEX_INTENT_BUDGET_*`. Untuk eksplorasi nyata pilih jauh di atas 70.000 token. | Mencegah biaya & aktivitas tak terkendali; dekat batas, task masuk *wrap-up* paksa. |
| 2.5 | Set **Noise Profile** sesuai sensitivitas target: `quiet` (2 req/s), `balanced` (5 req/s), `aggressive` (20 req/s). Untuk produksi pemerintah gunakan `quiet` atau `balanced`. | Membatasi laju request, menambah jitter, backoff pada 429/503. |
| 2.6 | (Opsional, disarankan untuk produksi) Aktifkan **Target gate** (API-only, default off) untuk menolak destinasi yang belum disetujui. | Lapisan kedua penegakan scope. |
| 2.7 | Konfigurasikan backup harian: `scripts/backup.sh --with-data` (sertakan folder `keys/`). | Pemulihan & kepatuhan audit. |

Contoh potongan `.env` untuk engagement produksi:

```bash
POSTGRES_PASSWORD=<password-kuat>
ANTHROPIC_API_KEY=<key>
ARTEX_NOISE_PROFILE=balanced
ARTEX_TASK_BUDGET_TOKENS=2000000
ARTEX_INTENT_BUDGET_TOKENS=150000
ARTEX_TARGET_USER_AGENT=REDTEAM-VAPT-<kode-engagement>
# ARTEX_UNTRUSTED_BOUNDARY dibiarkan kosong (= ON)
```

---

### FASE 3 — Konfigurasi LLM & Agent

| Langkah | Aksi |
|---|---|
| 3.1 | **System → LLM**: buat profil provider. Untuk format Anthropic, Base URL **tanpa** `/v1` (mis. `https://api.anthropic.com`). Untuk format OpenAI/gateway, Base URL **berakhiran** `/v1`. |
| 3.2 | (Disarankan) Buat ≥ 2 profil untuk **failover** dan **rotasi multi-LLM** agar tahan rate-limit/gangguan provider. |
| 3.3 | **System → Settings**: set jumlah *concurrent worker* minimal **2** (default 3) sebelum memulai task. |
| 3.4 | **System → Agents → Worker**: biarkan model "follow the task" agar rotasi bekerja (model Worker tetap akan meng-override rotasi). |
| 3.5 | (Opsional) Konfigurasi **Web Search** (Brave/Tavily) di System → Settings bila recon memerlukannya; key dienkripsi at-rest. |
| 3.6 | (Opsional) Konfigurasi **MCP servers / skills** yang relevan (mis. `scopesentry`, `rea`, `api-security`) sesuai jenis target. |

**Verifikasi:** jalankan task uji kecil terhadap aset lab milik sendiri untuk memastikan planner & worker dapat memanggil LLM dan tool.

---

### FASE 4 — Definisi Scope & Rules of Engagement di Platform

| Langkah | Aksi |
|---|---|
| 4.1 | Buat **Company / Asset scope**: masukkan root_domain, subdomain, IP, service, endpoint yang **in-scope**. Baris scope menjadi denominator coverage — aset di luarnya tidak dieksplorasi. |
| 4.2 | (Opsional) **Asset Sync dari ScopeSentry**: pada halaman Asset Sync, masukkan alamat + API key ScopeSentry, pilih per-project/task, impor aset ke asset graph. |
| 4.3 | Konfigurasi **Interception Gate** (approval gate) untuk aksi berisiko. Tambahkan rule berbasis: `string`, `regex`, atau **argv-prefix** (array JSON 1–8 token, Bash-only). Contoh blokir agar butuh approval: `["sqlmap"]`, `["nuclei"]`, atau perintah yang menulis/menghapus. |
| 4.4 | Pastikan aksi destruktif (write/delete, exploit merusak) **memerlukan approval human** sesuai RoE. |
| 4.5 | Dokumentasikan pemetaan scope platform ↔ scope RoE (bukti kepatuhan). |

> **Catatan argv-prefix:** rule `["git","push"]` mencocokkan `git push --force` tetapi **tidak** mencocokkan pipe, redirection, subshell, atau `git -C /repo push`. Rancang rule dengan memahami keterbatasan ini.

---

### FASE 5 — Pembuatan & Eksekusi Task

| Langkah | Aksi |
|---|---|
| 5.1 | Buat **Task** baru: tetapkan **goal** yang jelas dan terukur (mis. "Uji kerentanan autentikasi & IDOR pada aplikasi X dalam scope"). |
| 5.2 | Pilih **asset_ids** in-scope yang menjadi sasaran task. |
| 5.3 | Pada **LLM config chain**: pilih profil, atur urutan, dan aktifkan **Enable multi-LLM worker rotation** bila ingin rotasi A/B/A/B. |
| 5.4 | Pastikan **budget** task sesuai Fase 2.4. |
| 5.5 | **Mulai task.** Engine akan: planner membaca exploration graph → mendispatch intent → worker mengeksekusi tool nyata melalui recording proxy → menulis balik fact/asset/finding → memicu ronde berikutnya (closed loop) hingga `prove_goal`. |
| 5.6 | Untuk target ter-autentikasi: gunakan **browser extension** (`extension/`). Load unpacked di Chrome/Edge (Developer Mode), set URL ARTEX + token, **Start capture** di tab target, login (captcha/OTP/2FA), gunakan situs normal, **Stop**. Traffic masuk ke store yang sama via `POST /api/traffic/ingest`. |

> **Tip rantai serangan:** planner menyimpan *todolist* per task lintas wake-up (mis. temukan injeksi → ambil kredensial → lateral movement) dan hanya melangkah bila prasyarat terpenuhi. Worker dapat mencari jejak worker lain (`search_all_worker_traces`).

---

### FASE 6 — Monitoring & Human-in-the-loop

| Langkah | Aksi |
|---|---|
| 6.1 | Pantau **Task execution** (sessions & tool calls), **Exploration graph**, dan **Coverage graph** secara real-time. |
| 6.2 | Tangani **Interception approvals**: setujui/tolak aksi yang masuk gate. Setiap keputusan mencatat aktor (`human`/`rule`/`model`/`system`). Tolak aksi di luar RoE. |
| 6.3 | Gunakan **Human-in-the-loop chat** (mainagent) untuk mengarahkan, mempersempit, atau menghentikan arah eksplorasi. |
| 6.4 | Pantau **Target noise** card (counter per-host) & backend logs. Bila target menunjukkan tanda tekanan (429/503 berulang, lambat), turunkan noise profile atau pause task. |
| 6.5 | Pantau **Token accounting** (per-task/per-session) agar tetap dalam budget. |
| 6.6 | **Pause/Stop** segera bila: keluar scope, gangguan layanan terdeteksi, atau di luar jendela RoE. Hubungi PIC sesuai kanal eskalasi. |

---

### FASE 7 — Validasi Temuan & Evidence

| Langkah | Aksi |
|---|---|
| 7.1 | Buka **Findings**. Periksa setiap temuan: POE level, status verifikasi, dan catatan. |
| 7.2 | Pastикан temuan prioritas berstatus **`verified`** — yaitu memiliki proof/response terikat + kutipan bukti verbatim (body gzip/deflate didekode sebelum pengecekan). |
| 7.3 | Gunakan **Traffic replay** untuk memutar ulang request terekam (method/URL/header/body) dan konfirmasi reproduktibilitas. |
| 7.4 | Jalankan **Vulnerability retest loop** (agent `retester`) dengan kondisi/versi tertentu bila perlu; status `Still reproducible / Fixed / Cannot confirm` terekam, bukti asli dipertahankan. |
| 7.5 | Lakukan **bulk status update** pada tabel findings untuk merapikan triase. |
| 7.6 | Buang/false-positive-kan temuan yang tidak dapat divalidasi; jangan laporkan temuan tanpa bukti. |

---

### FASE 8 — Pelaporan

| Langkah | Aksi |
|---|---|
| 8.1 | Hasilkan **Report / Export** dari ARTEX (findings, evidence, task archive). Snapshot traffic tersimpan terenkripsi at-rest. |
| 8.2 | Susun laporan VAPT resmi: ringkasan eksekutif, metodologi, scope & RoE, daftar temuan (severity, dampak, bukti request/response, langkah reproduksi), rekomendasi remediasi, dan lampiran coverage. |
| 8.3 | Klasifikasikan laporan (RAHASIA/TERBATAS) dan distribusikan hanya ke penerima yang berhak. |
| 8.4 | Serahkan temuan kritis ke PIC sistem untuk remediasi segera (jalur cepat), terpisah dari laporan final. |
| 8.5 | Arsipkan task (Task archive) untuk engagement berulang & jejak audit. |

---

### FASE 9 — Cleanup & Pasca-Engagement

| Langkah | Aksi |
|---|---|
| 9.1 | Hentikan seluruh task aktif; pastikan tidak ada worker berjalan di luar jendela RoE. |
| 9.2 | Bersihkan artefak yang ditanam di target (webshell uji, file upload, akun uji) **dengan persetujuan & sepengetahuan PIC**. Dokumentasikan setiap artefak yang dibuat dan dihapus. |
| 9.3 | Rotasi/cabut kredensial yang terekspos selama pengujian bila disepakati. |
| 9.4 | Backup final DB + `keys/` (`scripts/backup.sh --with-data`), simpan sesuai retensi klasifikasi. |
| 9.5 | Hapus data sensitif target dari mesin operator sesuai kebijakan retensi (atau simpan terenkripsi untuk periode audit). |
| 9.6 | Lakukan *lessons-learned* / after-action review; perbarui SOP bila perlu. |

---

## 7. Kontrol Keselamatan & Pengereman Otonomi (Ringkasan)

| Kontrol | Fungsi | Lokasi/Variabel |
|---|---|---|
| **Scope & target gate** | Batasi aset yang dieksplorasi | `task_scope`, Target gate (API) |
| **Interception gate** | Approval human untuk tiap tool call | System → Interception (string/regex/argv) |
| **Run budgets** | Batasi token & turn per task/intent | `ARTEX_TASK_BUDGET_*`, `ARTEX_INTENT_BUDGET_*` |
| **Noise governor** | Batasi laju request ke target | `ARTEX_NOISE_PROFILE`, Target noise card |
| **Untrusted-output boundary** | Mitigasi prompt injection | ON by default (`ARTEX_UNTRUSTED_BOUNDARY`) |
| **Low-and-slow guidance** | Agent diberi flag rate scanner | Otomatis saat noise profile aktif |
| **Secrets at rest** | Enkripsi AES-256-GCM | `keys/secret.key` / `ARTEX_SECRET_KEY` |

---

## 8. Checklist Ringkas (Cetak & Centang per Engagement)

**Pra-eksekusi**
- [ ] Surat Tugas + RoE sah & dalam jendela waktu
- [ ] Scope in/out terdefinisi & disetujui PIC
- [ ] IP operator didaftarkan, kanal eskalasi siap
- [ ] ARTEX ter-deploy, admin dibuat, `keys/` di-backup
- [ ] Untrusted boundary ON; budgets & noise profile diset
- [ ] Scope & interception rules dikonfigurasi di platform
- [ ] Profil LLM + failover/rotasi teruji di lab

**Eksekusi**
- [ ] Task dibuat dengan goal jelas & asset_ids in-scope
- [ ] Monitoring berjalan (graph, approvals, noise, token)
- [ ] Aksi berisiko di-approve manual sesuai RoE

**Pasca-eksekusi**
- [ ] Temuan prioritas berstatus `verified` + evidence
- [ ] Laporan dihasilkan & diklasifikasikan
- [ ] Artefak dibersihkan, kredensial dirotasi
- [ ] Backup final & lessons-learned

---

## 9. Troubleshooting Cepat

| Gejala | Penyebab Umum | Tindakan |
|---|---|---|
| `/setup` tidak menerima token | Token sudah dipakai / server restart | Ambil ulang: `docker compose logs artex \| grep "Setup token"` |
| Task tidak mendispatch worker | Budget < 50.000 token | Naikkan `ARTEX_TASK_BUDGET_TOKENS` jauh di atas 70.000 |
| Tidak ada intent baru | Tidak ada arah uncovered (goal dianggap selesai) | Tinjau exploration graph; perjelas goal via chat |
| SSE/event tidak muncul di balik proxy | Buffering proxy aktif | Set `proxy_buffering off` + timeout panjang (lihat README reverse proxy) |
| LLM error 401/format | Base URL salah (`/v1` vs tanpa) | Anthropic tanpa `/v1`; OpenAI/gateway berakhiran `/v1` |
| Login terkunci di balik proxy | `X-Forwarded-For` tidak dipercaya | Set `ARTEX_TRUSTED_PROXIES` ke CIDR proxy |
| ARTEX menolak start | Ada secret terenkripsi tanpa key | Sediakan `keys/secret.key` atau `ARTEX_SECRET_KEY` yang benar |
| Target kelebihan beban (429/503) | Noise terlalu tinggi | Turunkan ke `quiet`, atau pause task |

---

## 10. Lampiran & Referensi

- `README.md` — Quick start, instalasi, konfigurasi lengkap.
- `docs/ARCHITECTURE.md` — peta alur eksekusi & trust boundary.
- `docs/OPS.md` — startup, precedence konfigurasi, backup, rotasi key.
- `docs/vulnerability-traffic-evidence.md` — pengikatan bukti ke temuan.
- `docs/traffic-har.md` — import/export HAR.
- `SECURITY.md` — properti keamanan & pelaporan kerentanan.
- `skills/` — playbook spesifik: `api-recon`, `api-security`, `bbot-recon`, `codeaudit`, `patch-diff`, `php2shell`, `scopesentry`, `rea`, dll.

---

*Dokumen ini dikendalikan versi. Setiap perubahan prosedur wajib menaikkan nomor versi dan dicatat pada riwayat revisi. Gunakan hanya pada engagement berotorisasi.*
