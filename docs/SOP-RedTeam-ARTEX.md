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
| 7.2 | Pastikan temuan prioritas berstatus **`verified`** — yaitu memiliki proof/response terikat + kutipan bukti verbatim (body gzip/deflate didekode sebelum pengecekan). |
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

## 8. Mitigasi Keamanan & Hardening Instans ARTEX

> **Kapan dipakai.** Terapkan bagian ini saat **menyiapkan instans** (langkah 8.1–8.9 memperkuat Fase 1–2) dan **wajib dijalankan penuh** apabila ada **indikasi instans ARTEX pernah diakses pihak tidak berwenang** (8.10–8.14). Instans ARTEX menyimpan kredensial LLM, kredensial & lalu lintas target yang sangat sensitif — kompromi terhadap instans dapat mengekspos data pihak yang diuji.
>
> **Catatan verifikasi versi/CVE (PENTING).** Nomor CVE dan versi perbaikan spesifik **harus diverifikasi langsung ke [GitHub Security Advisory resmi ARTEX](https://github.com/BaaRai/ARTEX/security/advisories)** sebelum dikutip dalam dokumen resmi instansi. Checkout kode yang menjadi dasar SOP ini tidak memuat nomor CVE tersebut dan riwayat rilisnya baru sampai `0.5.1`. **Jangan mencantumkan nomor CVE/versi yang belum dikonfirmasi** sebagai fakta — gunakan prinsip "selalu ke release line resmi terbaru".

### 8.1 Pembaruan & Manajemen Versi

| Langkah | Aksi |
|---|---|
| 8.1 | **Upgrade ke release line resmi terbaru.** Kebijakan keamanan ARTEX hanya menambal *release line* terbaru; versi lama tidak menerima perbaikan. Verifikasi daftar CVE yang diperbaiki + versi aman ke Security Advisory resmi, lalu pasang versi tersebut (atau yang lebih baru). **Jangan** menjalankan build dari commit sembarang/`main` untuk produksi. |
| 8.1a | Setelah upgrade, **konfirmasi seluruh instans benar-benar berjalan pada versi yang ditambal** (cek `GET /api/health` dengan token → field `version`, dan banner update bila `ARTEX_UPDATE_CHECK=1`). Jangan asumsikan container lama sudah tergantikan. |

### 8.2 Pengerasan Deployment (saat setup — perkuat Fase 1–2)

| Langkah | Aksi | Dasar di ARTEX |
|---|---|---|
| 8.2 | **Selesaikan inisialisasi sebelum terekspos jaringan.** Buat akun admin + kata sandi saat instans masih host-local (`127.0.0.1`), agar klaim pertama (`/setup`, setup token) tidak dapat direbut pihak lain. | Setup token 128-bit, `POST /api/auth/init` |
| 8.3 | **Kata sandi admin kuat & panjang** (min. 12 karakter — divalidasi ARTEX; gunakan jauh lebih panjang). **Rate limiting login sudah bawaan** (10 percobaan/menit/IP); di belakang reverse proxy **wajib** set `ARTEX_TRUSTED_PROXIES` agar atribusi IP benar. Tambahkan perlindungan tambahan di WAF/reverse proxy. **MFA tidak tersedia secara bawaan** → terapkan MFA/SSO di lapis reverse proxy atau Identity Provider di depan ARTEX. | Password min 12, login rate limit, `ARTEX_TRUSTED_PROXIES` |
| 8.4 | **Jalankan dengan hak akses minimal.** Pakai container terisolasi dengan `no-new-privileges` (sudah di `docker-compose.yml`); subproses agent sudah drop privilege ke uid/gid tak-berhak (`-exec-uid`/`-exec-gid`, default 10001). Batasi direktori yang dapat ditulis. **Risiko residual penulisan via symlink oleh proses root tetap ada** → isolasi host mengurangi dampaknya. | Agent Process Isolation (`SECURITY.md`) |
| 8.5 | **Batasi akses jaringan masuk.** Jangan ekspos ARTEX ke internet; tempatkan di balik jaringan internal/VPN tepercaya; batasi akses ke antarmuka API & manajemen. Pertahankan bind default `127.0.0.1`. | Bind default loopback |
| 8.6 | **Egress filtering (defense-in-depth).** Blokir akses keluar ARTEX ke loopback, link-local, jaringan internal yang tidak perlu, dan endpoint metadata cloud (`169.254.169.254`); aktifkan **IMDSv2** untuk meredam SSRF & DNS rebinding. *Catatan:* endpoint `POST /api/llm/models` **sudah** memblokir host privat/metadata di lapis aplikasi (termasuk saat redirect & dial); endpoint privat yang sah didaftarkan eksplisit via `ARTEX_LLM_PRIVATE_ENDPOINTS`. | SSRF guard bawaan + filter jaringan |
| 8.7 | **Batasi & awasi fitur berisiko:** recording proxy, traffic capture, integrasi MCP & LLM. Lindungi akun admin (model ARTEX pada dasarnya **single-admin**, bukan RBAC multi-peran) karena pengaturan `base_url`/`proxy` LLM dikendalikan dari sana. **Nonaktifkan transport MCP SSE legacy**, utamakan Streamable HTTP; hubungkan hanya ke server MCP tepercaya; nonaktifkan fitur yang tidak dipakai. Tool persistensi (custom tool/MCP/skill) **sudah memerlukan approval operator** secara default — jangan longgarkan. | Transport MCP http/SSE, approval persistensi |
| 8.8 | **Lindungi kunci enkripsi secret.** Backup `keys/` (`secret.key`, `jwt.key`) terpisah dari dump DB; untuk deployment tanpa disk persisten set `ARTEX_SECRET_KEY`. | Secrets at rest AES-256-GCM |
| 8.9 | **Siapkan baseline log & monitoring** sebelum engagement (lihat 8.13). | — |

### 8.3 Respons Pasca-Kompromi (jika instans diduga diakses pihak tak berwenang)

| Langkah | Aksi |
|---|---|
| 8.10 | **Rotasi seluruh kredensial yang berpotensi terekspos:** API key LLM, kredensial task, serta **cookie, token sesi, dan header `Authorization` milik aplikasi target** yang pernah diuji/tercapture. Anggap semua secret dalam DB telah bocor. |
| 8.11 | **Buat ulang CA MITM capture-proxy.** Hapus sertifikat CA lama dari seluruh trust store browser/klien yang pernah mempercayainya, agar CA yang mungkin tercuri tidak lagi bisa dipakai menyadap TLS. |
| 8.12 | **Audit akun & integritas sistem:** periksa akun admin tak dikenal; periksa perubahan berkas **di luar direktori aplikasi pada host** (konsisten dengan risiko residual symlink root R/W); periksa indikasi akses data **lintas-task** di luar kewenangan. |
| 8.13 | **Pantau log secara berkala & terfokus:** aktivitas autentikasi (login gagal/429, perubahan password yang mencabut sesi), permintaan keluar (outbound) tak wajar, akses berkas, dan unggahan mencurigakan. |
| 8.14 | **Tangani insiden** sesuai prosedur instansi: isolasi sistem, cabut kredensial, lakukan IR. **Beri tahu klien/pemilik sistem target** bila data hasil pengujian mereka berpotensi terekspos. Dokumentasikan kronologi untuk audit. |

> Rujukan teknis: `SECURITY.md` (Agent Process Isolation, Outbound Model Listing, Trusted Inputs), `README.md` (Backups, Reverse proxy deployment), `docs/OPS.md` (rotasi kunci).

---

## 9. Checklist Ringkas (Cetak & Centang per Engagement)

**Pra-eksekusi**
- [ ] Surat Tugas + RoE sah & dalam jendela waktu
- [ ] Scope in/out terdefinisi & disetujui PIC
- [ ] IP operator didaftarkan, kanal eskalasi siap
- [ ] ARTEX pada **release line resmi terbaru** (versi dikonfirmasi via `/api/health`)
- [ ] Inisialisasi admin selesai saat masih host-local; kata sandi kuat (≥12)
- [ ] ARTEX tidak terekspos internet; di balik VPN/jaringan internal; bind `127.0.0.1`
- [ ] Hardening Bagian 8 diterapkan (least privilege, egress filter, MFA di proxy, `ARTEX_TRUSTED_PROXIES`)
- [ ] ARTEX ter-deploy, admin dibuat, `keys/` di-backup terpisah
- [ ] Untrusted boundary ON; budgets & noise profile diset
- [ ] Scope & interception rules dikonfigurasi di platform
- [ ] SSE MCP legacy nonaktif; hanya server MCP tepercaya terhubung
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
- [ ] (Bila instans diduga tersusupi) Bagian 8.10–8.14 dijalankan: rotasi kredensial, regen CA MITM, audit, notifikasi pemilik target

---

## 10. Troubleshooting Cepat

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

## 11. Lampiran & Referensi

- `README.md` — Quick start, instalasi, konfigurasi lengkap.
- `docs/ARCHITECTURE.md` — peta alur eksekusi & trust boundary.
- `docs/OPS.md` — startup, precedence konfigurasi, backup, rotasi key.
- `docs/vulnerability-traffic-evidence.md` — pengikatan bukti ke temuan.
- `docs/traffic-har.md` — import/export HAR.
- `SECURITY.md` — properti keamanan & pelaporan kerentanan.
- `skills/` — playbook spesifik: `api-recon`, `api-security`, `bbot-recon`, `codeaudit`, `patch-diff`, `php2shell`, `scopesentry`, `rea`, dll.

---

*Dokumen ini dikendalikan versi. Setiap perubahan prosedur wajib menaikkan nomor versi dan dicatat pada riwayat revisi. Gunakan hanya pada engagement berotorisasi.*
