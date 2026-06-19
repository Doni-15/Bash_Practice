# Roadmap Terminal Linux untuk Daily Use & Cybersecurity Learning

> Versi: **v3 - Project-Based & Lab-Based**
> Fokus: **memahami terminal Linux untuk penggunaan harian, troubleshooting, automation, dan pembelajaran cybersecurity di lab legal**.
> Target pembaca: **mulai dari nol**, tidak diasumsikan sudah paham Linux, tetapi level akhir tetap diarahkan sampai advanced practical skill.

---

## Daftar Isi

1. [Filosofi Roadmap](#1-filosofi-roadmap)
2. [Batas Legal, Etika, dan Cara Belajar Cybersecurity](#2-batas-legal-etika-dan-cara-belajar-cybersecurity)
3. [Tech Stack dan Lab yang Digunakan](#3-tech-stack-dan-lab-yang-digunakan)
4. [Cara Membaca Modul Ini](#4-cara-membaca-modul-ini)
5. [Format Latihan yang Dipakai](#5-format-latihan-yang-dipakai)
6. [Beginner - Intermediate Level](#6-beginner---intermediate-level)
   - Module 1: Terminal, Shell, Command, dan Cara Berpikir CLI
   - Module 2: Navigasi Filesystem dan Operasi File
   - Module 3: Membaca File, Output, dan Log
   - Module 4: Permission, User, Group, dan Ownership
   - Module 5: Pipe, Redirect, dan Standard Stream
   - Module 6: Text Processing untuk Data dan Log
   - Module 7: Find, Filter, dan Operasi Massal Aman
   - Module 8: Bash Scripting Dasar
   - Module 9: Process, Job, Service, dan System Log
   - Module 10: Network Daily Use dari Terminal
   - Module 11: Package Management Distro-Agnostic
   - Module 12: Git, SSH, dan Workflow Developer
   - Module 13: Daily Linux Troubleshooting Capstone
7. [Cybersecurity Foundation Lab Level](#7-cybersecurity-foundation-lab-level)
   - Module 14: Setup Lab Cybersecurity yang Legal
   - Module 15: Networking Lab untuk Security
   - Module 16: HTTP, Browser, Proxy, dan Web Fundamental
   - Module 17: Reconnaissance di Lab
   - Module 18: Web Security Basic di Lab
   - Module 19: Linux Security Audit di Lab
   - Module 20: Crypto, Hash, Encoding, dan Password Concept
   - Module 21: Blue Team Basic - Log, Detection, dan Incident Notes
   - Module 22: Risk Map Teknik Offensive di Lab
8. [Advanced Level](#8-advanced-level)
   - Advanced Module 1: Bash Advanced dan CLI Tooling
   - Advanced Module 2: Terminal Productivity dan Dotfiles
   - Advanced Module 3: Advanced Troubleshooting Linux
   - Advanced Module 4: Traffic Analysis dan Packet Capture
   - Advanced Module 5: Web Security Intermediate di Lab
   - Advanced Module 6: Hardening Linux dan Service Exposure
   - Advanced Module 7: Automation for Daily Security Audit
   - Advanced Module 8: Final Capstone Project
9. [Appendix A - Command Reference Berdasarkan Fungsi](#appendix-a---command-reference-berdasarkan-fungsi)
10. [Appendix B - Package Manager Antar Distro](#appendix-b---package-manager-antar-distro)
11. [Appendix C - Arch/AUR Opsional](#appendix-c---archaur-opsional)
12. [Appendix D - Rubrik Penilaian Diri](#appendix-d---rubrik-penilaian-diri)

---

# 1. Filosofi Roadmap

Roadmap ini tidak dibuat untuk membuat kamu menghafal ribuan command Linux.

Roadmap ini dibuat agar kamu bisa menjawab pertanyaan seperti:

- “Aku sekarang ada di folder mana?”
- “File ini ada di mana?”
- “Kenapa permission denied?”
- “Service apa yang sedang berjalan?”
- “Port mana yang terbuka?”
- “Log error-nya di mana?”
- “Output command ini bisa diproses jadi data apa?”
- “Bagaimana cara membuat script kecil untuk mengulang pekerjaan?”
- “Apa bedanya belajar cybersecurity di lab dan menyerang sistem orang lain?”
- “Command ini aman dijalankan atau berisiko?”

Di terminal Linux, yang penting bukan hafalan command, tetapi pola berpikir:

```text
Input -> command -> output -> filter -> keputusan -> aksi aman
```

Contoh:

```bash
journalctl -p err -b --no-pager | grep -i network
```

Artinya:

```text
Ambil log error sejak boot sekarang -> jangan buka pager -> filter yang berhubungan dengan network
```

Itulah inti terminal: **mengubah output menjadi informasi yang bisa dipakai untuk mengambil keputusan**.

---

# 2. Batas Legal, Etika, dan Cara Belajar Cybersecurity

Cybersecurity punya dua sisi:

1. **Memahami risiko dan teknik serangan**.
2. **Menggunakan pemahaman itu untuk melindungi sistem**.

Masalah muncul saat teknik yang sama dipakai ke target tanpa izin.

## Prinsip Wajib

```text
[WAJIB] Belajar hanya di lab, CTF, VM sendiri, localhost, atau platform yang memberi izin.
[WAJIB] Jangan scan IP publik tanpa izin.
[WAJIB] Jangan brute force akun asli.
[WAJIB] Jangan mencoba bypass login sistem nyata.
[WAJIB] Jangan mengambil data milik orang lain.
[WAJIB] Jangan membuat malware untuk disebarkan.
```

## Cara Memahami Teknik Berisiko Tanpa Menjadi Ilegal

Kita boleh mempelajari konsep seperti:

- scanning;
- enumeration;
- password attack concept;
- SQL injection concept;
- XSS concept;
- privilege escalation concept;
- log analysis;
- malware behavior concept.

Tetapi praktiknya harus di:

```text
- DVWA lokal
- OWASP Juice Shop lokal
- PortSwigger Web Security Academy
- OverTheWire
- TryHackMe/Hack The Box lab yang memang memberikan scope
- VM sendiri
- localhost
```

Tujuan belajar bukan “menyerang orang”, tetapi:

```text
Teknik -> Risiko -> Bukti di lab -> Dampak -> Cara mitigasi -> Report
```

---

# 3. Tech Stack dan Lab yang Digunakan

## 3.1 Sistem Harian

Pilih salah satu:

```text
Linux Mint / Ubuntu / Fedora / Arch Linux
```

Roadmap ini dibuat distro-agnostic. Artinya, materi inti tidak bergantung ke Arch saja.

## 3.2 Shell

```text
Shell utama: Bash
```

Kenapa Bash?

- Banyak dipakai di server Linux.
- Banyak tutorial Linux memakai Bash.
- Cocok untuk automation kecil.
- Cocok untuk memahami command line.

## 3.3 Editor

Minimal:

```text
nano
```

Naik level:

```text
vim / neovim / VS Code
```

## 3.4 Tools Harian

```text
coreutils, findutils, grep, sed, awk, less, tree, curl, wget, git, openssh
```

## 3.5 Tools Cyber Lab

```text
nmap, netcat, tcpdump, wireshark, jq, Burp Suite Community, OWASP ZAP
```

## 3.6 Lab Cybersecurity yang Jelas

Roadmap ini memakai lab berikut:

| Lab | Fungsi | Dipakai di Modul |
|---|---|---|
| Localhost | latihan aman di komputer sendiri | hampir semua modul |
| Python HTTP Server | belajar HTTP lokal | Module 16, Advanced 4 |
| DVWA | web vulnerability lab | Module 18, Advanced 5 |
| OWASP Juice Shop | web security lab modern | Module 18, Advanced 5 |
| PortSwigger Academy | lab web security legal | Module 18, Advanced 5 |
| OverTheWire Bandit | basic Linux/security CLI | Module 14-17 |
| VM Linux lokal | audit permission, service, log | Module 19, Advanced 6 |

---

# 4. Cara Membaca Modul Ini

Setiap module punya struktur:

```text
1. Tujuan
2. Gambaran sederhana
3. Command yang dipelajari
4. Penjelasan command
5. Materi inti
6. Contoh terarah
7. Latihan berbasis misi
8. Deliverable
9. Checklist siap lanjut
```

Perbedaan penting:

```text
Contoh  = command ditunjukkan agar kamu tahu bentuknya.
Latihan = kamu diberi misi, syarat, dan hasil yang harus dicapai.
```

Jadi kalau ada command seperti:

```bash
mkdir -p ~/linux-cyber-roadmap/module-01
```

Itu **bukan latihan utama**. Itu hanya setup area kerja.

Latihan utama harus berbentuk misi, misalnya:

```text
Kamu diberi folder berantakan. Rapikan berdasarkan tipe file, buat laporan isi folder, dan jelaskan command yang kamu pakai.
```

---

# 5. Format Latihan yang Dipakai

Setiap latihan serius memakai format ini:

```text
Nama Misi:
Skenario:
Lab:
Kondisi awal:
Tugas:
Batasan:
Hint:
Deliverable:
Kriteria lulus:
Pertanyaan refleksi:
```

Contoh:

```text
Nama Misi:
Audit folder download.

Skenario:
Folder Downloads kamu berisi banyak file campur aduk. Kamu harus tahu file apa saja yang ada, mana yang besar, dan mana yang harus dipindahkan.

Lab:
Folder lokal buatan sendiri.

Tugas:
1. Buat minimal 20 file dummy dengan ekstensi berbeda.
2. Cari 5 file terbesar.
3. Hitung jumlah file per ekstensi.
4. Pindahkan file .log ke folder logs.
5. Buat laporan audit.md.

Batasan:
Tidak boleh memakai file manager GUI.

Deliverable:
- Struktur folder akhir.
- File audit.md.
- Daftar command yang dipakai.

Kriteria lulus:
Kamu bisa menjelaskan kenapa memakai ls, find, du, sort, awk, dan mv.
```

---

# 6. Beginner - Intermediate Level

---

# Module 1: Terminal, Shell, Command, dan Cara Berpikir CLI

## Tujuan

Setelah module ini, kamu paham:

- terminal itu apa;
- shell itu apa;
- Bash itu apa;
- command itu apa;
- option/flag itu apa;
- argument itu apa;
- cara membaca command Linux dari kiri ke kanan.

## Gambaran Sederhana

Terminal adalah tempat kamu mengetik perintah.
Shell adalah program yang membaca perintahmu.
Bash adalah salah satu shell paling umum.
Command adalah program/perintah yang kamu jalankan.

Contoh:

```bash
ls -lah /etc
```

Dibaca:

```text
ls      = command untuk melihat isi folder
-lah    = opsi/flag untuk mengubah tampilan
/etc    = folder target yang ingin dilihat
```

## Command yang Dipelajari

| Command | Untuk Apa | Kapan Dipakai | Catatan Risiko |
|---|---|---|---|
| `pwd` | Menampilkan lokasi folder saat ini | Saat kamu bingung sedang berada di mana | Aman |
| `ls` | Melihat isi folder | Saat ingin melihat file/folder | Aman |
| `cd` | Pindah folder | Saat navigasi | Salah folder bisa bikin bingung |
| `clear` | Membersihkan layar terminal | Saat terminal penuh output | Aman |
| `history` | Melihat command sebelumnya | Saat ingin mengulang command | Hati-hati kalau history berisi secret |
| `man` | Membuka manual command | Saat ingin belajar opsi command | Aman |
| `--help` | Bantuan cepat command | Saat butuh ringkasan opsi | Aman |
| `type` | Menjelaskan command itu apa | Saat ingin tahu command builtin/alias/file | Aman |
| `which` | Mencari path program | Saat ingin tahu lokasi binary | Aman |
| `command -v` | Cara lebih reliable mencari command | Saat scripting | Aman |
| `echo` | Menampilkan teks | Saat tes output/variabel | Aman |
| `date` | Menampilkan tanggal/waktu | Saat logging | Aman |
| `whoami` | Menampilkan user aktif | Saat cek user | Aman |
| `id` | Menampilkan UID/GID/group | Saat cek permission | Aman |
| `uname -a` | Info kernel/sistem | Saat troubleshooting | Aman |

## Materi Inti

### 1. Pola Command

```bash
command
command argument
command -o argument
command --option argument
command -abc argument
```

Contoh:

```bash
ls
ls /etc
ls -l /etc
ls --all /etc
ls -lah /etc
```

### 2. Command Bisa Berupa Beberapa Jenis

```bash
type cd
type ls
type echo
```

Kemungkinan hasil:

```text
builtin shell
alias
program binary
function
```

### 3. Manual adalah Sumber Utama

```bash
man ls
ls --help
```

Di dalam `man`:

```text
q        keluar
/word    cari kata
n        hasil berikutnya
```

## Contoh Terarah

Contoh ini hanya untuk memahami bentuk command:

```bash
pwd
whoami
id
uname -a
ls -lah
man ls
ls --help
```

## Latihan Berbasis Misi

### Misi 1.1 - Kenali Lingkungan Terminalmu

**Skenario:**
Kamu baru membuka terminal Linux untuk pertama kali. Kamu harus membuat laporan singkat tentang sistem yang sedang kamu gunakan.

**Lab:**
Terminal lokal di Linux kamu.

**Tugas:**

1. Cari tahu folder tempat kamu berada sekarang.
2. Cari tahu user yang sedang aktif.
3. Cari tahu informasi UID, GID, dan group.
4. Cari tahu versi kernel/sistem secara umum.
5. Cari tahu shell yang sedang dipakai.
6. Cari tahu lokasi program `bash`, `ls`, dan `cat`.
7. Buat file `environment-report.md` yang berisi hasilnya.

**Batasan:**

- Tidak boleh memakai file manager GUI.
- Tidak boleh copy paste mentah tanpa paham.
- Setiap command yang dipakai harus diberi penjelasan satu kalimat.

**Hint Command:**

```text
pwd, whoami, id, uname, echo, command -v, type
```

**Deliverable:**

```text
environment-report.md
```

Isi minimal:

```markdown
# Environment Report

## Current Directory
...

## Current User
...

## User ID and Groups
...

## Kernel/System Info
...

## Shell
...

## Command Locations
- bash: ...
- ls: ...
- cat: ...

## Command Explanation
- pwd: ...
- whoami: ...
```

**Kriteria Lulus:**

```text
[ ] File report dibuat.
[ ] Semua informasi terisi.
[ ] Kamu bisa menjelaskan perbedaan whoami dan id.
[ ] Kamu bisa menjelaskan fungsi command -v.
```

**Pertanyaan Refleksi:**

1. Kenapa mengetahui user aktif penting di Linux?
2. Kenapa `cd` tidak selalu muncul sebagai file program biasa?
3. Kenapa command `history` bisa berisiko kalau kamu mengetik password di terminal?

---

# Module 2: Navigasi Filesystem dan Operasi File

## Tujuan

Kamu bisa bergerak di filesystem Linux, memahami path, dan mengelola file/folder tanpa file manager.

## Gambaran Sederhana

Linux melihat hampir semua hal sebagai file atau path. Folder, disk, device, konfigurasi, log, semuanya berada dalam struktur filesystem.

Path ada dua jenis:

```text
Absolute path: dimulai dari /, contoh /home/doni/Documents
Relative path: relatif dari posisi sekarang, contoh ../data/file.txt
```

## Command yang Dipelajari

| Command | Untuk Apa | Kapan Dipakai | Risiko |
|---|---|---|---|
| `pwd` | Cek lokasi saat ini | Saat navigasi | Aman |
| `ls` | Lihat isi folder | Saat eksplorasi | Aman |
| `cd` | Pindah folder | Saat masuk/keluar folder | Bisa tersesat lokasi |
| `mkdir` | Membuat folder | Saat menata project | Aman |
| `mkdir -p` | Membuat folder bertingkat | Saat struktur belum ada | Aman |
| `touch` | Membuat file kosong/mengubah timestamp | Saat butuh file dummy | Aman, tapi bisa mengubah timestamp |
| `cp` | Menyalin file | Backup/manual copy | Bisa menimpa file |
| `cp -r` | Menyalin folder | Copy project/folder | Bisa menimpa folder |
| `mv` | Memindah/rename | Rename atau pindah file | Bisa menimpa file |
| `rm` | Menghapus file | Hapus file | Berbahaya kalau salah target |
| `rm -r` | Menghapus folder | Hapus folder | Sangat hati-hati |
| `tree` | Menampilkan struktur folder | Audit struktur project | Aman |
| `file` | Menebak jenis file | Cek tipe file | Aman |
| `stat` | Info detail file | Cek metadata | Aman |
| `basename` | Ambil nama file dari path | Scripting | Aman |
| `dirname` | Ambil folder dari path | Scripting | Aman |
| `realpath` | Ubah path menjadi absolute | Validasi path | Aman |

## Materi Inti

### 1. Path Dasar

```bash
/
/home
/etc
/var
/tmp
/usr
```

### 2. Hidden File

File yang diawali titik dianggap hidden:

```text
.bashrc
.profile
.config
.local
```

Lihat dengan:

```bash
ls -a
```

### 3. Hati-Hati dengan `rm`

Jangan biasakan langsung:

```bash
rm -rf *
```

Biasakan lihat dulu:

```bash
ls
find . -maxdepth 1 -type f -name "*.tmp" -print
```

baru hapus kalau yakin.

## Contoh Terarah

```bash
mkdir -p ~/latihan-linux/{docs,logs,data,scripts}
cd ~/latihan-linux
pwd
touch docs/readme.txt
cp docs/readme.txt docs/readme-copy.txt
mv docs/readme-copy.txt data/
tree .
```

## Latihan Berbasis Misi

### Misi 2.1 - Rapikan Folder Download Berantakan

**Skenario:**
Kamu punya folder `Downloads` yang berisi file campur aduk. Kamu diminta merapikannya tanpa GUI.

**Lab:**
Folder dummy lokal.

**Setup Awal:**

Buat folder latihan dan file dummy:

```bash
mkdir -p ~/linux-cyber-roadmap/module-02/downloads
cd ~/linux-cyber-roadmap/module-02/downloads

touch laporan.pdf invoice.pdf foto1.jpg foto2.png app.log error.log notes.txt todo.txt archive.zip script.sh data.csv
mkdir old-folder temp-folder
```

**Tugas:**

1. Buat folder kategori:
   - `documents`
   - `images`
   - `logs`
   - `archives`
   - `scripts`
   - `data`
2. Pindahkan file sesuai kategori.
3. Rename `notes.txt` menjadi `catatan.txt`.
4. Buat file `README.md` yang menjelaskan struktur folder.
5. Tampilkan struktur akhir dengan `tree`.
6. Buat `command-log.txt` berisi command yang kamu pakai.

**Batasan:**

- Tidak boleh pakai file manager GUI.
- Tidak boleh hapus file apa pun.
- Tidak boleh memakai wildcard berbahaya seperti `rm *`.

**Hint Command:**

```text
mkdir, mv, cp, tree, ls, pwd, touch, echo
```

**Deliverable:**

```text
README.md
command-log.txt
output tree struktur akhir
```

**Kriteria Lulus:**

```text
[ ] Semua file pindah ke kategori yang tepat.
[ ] Tidak ada file hilang.
[ ] README.md menjelaskan isi tiap folder.
[ ] Kamu bisa menjelaskan perbedaan cp dan mv.
[ ] Kamu bisa menjelaskan kenapa rm tidak digunakan di misi ini.
```

**Pertanyaan Refleksi:**

1. Apa risiko memakai `mv * folder/` tanpa mengecek isi folder?
2. Kenapa `tree` membantu audit struktur folder?
3. Kapan kamu perlu memakai absolute path dibanding relative path?

---

### Misi 2.2 - Audit Struktur Project Mahasiswa

**Skenario:**
Kamu diberi folder project yang tidak rapi. Kamu harus membuat struktur project yang bisa dipahami orang lain.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-02/project-acak
cd ~/linux-cyber-roadmap/module-02/project-acak

touch main.py README_old.txt catatan.txt result.log error.log data1.csv data2.csv screenshot.png diagram.jpg
```

**Tugas:**

1. Buat struktur:

```text
src/
docs/
logs/
data/
assets/images/
```

2. Pindahkan file:
   - source code ke `src/`
   - catatan/readme ke `docs/`
   - log ke `logs/`
   - CSV ke `data/`
   - gambar ke `assets/images/`
3. Rename `README_old.txt` menjadi `README.md`.
4. Buat `project-map.md` berisi struktur akhir dan alasan pemindahan.

**Deliverable:**

```text
project-map.md
struktur tree akhir
```

**Kriteria Lulus:**

```text
[ ] Struktur project rapi.
[ ] File berada pada folder yang logis.
[ ] Ada dokumentasi struktur.
[ ] Bisa menjelaskan command mkdir -p.
```

---

# Module 3: Membaca File, Output, dan Log

## Tujuan

Kamu bisa membaca isi file, output command, dan log. Ini skill penting untuk daily troubleshooting dan cybersecurity.

## Command yang Dipelajari

| Command | Untuk Apa | Kapan Dipakai | Risiko |
|---|---|---|---|
| `cat` | Menampilkan seluruh isi file | File kecil | Tidak cocok untuk file besar |
| `less` | Membaca file panjang halaman demi halaman | Log/file besar | Aman |
| `head` | Melihat awal file | Cek header/format | Aman |
| `tail` | Melihat akhir file | Cek log terbaru | Aman |
| `tail -f` | Mengikuti update file real-time | Monitoring log | Bisa berjalan terus sampai dihentikan |
| `wc -l` | Hitung jumlah baris | Statistik file/log | Aman |
| `nl` | Tampilkan nomor baris | Review file | Aman |
| `grep` | Cari teks/pola | Filter log/output | Bisa salah interpretasi kalau pattern salah |

## Materi Inti

### 1. Jangan Pakai `cat` untuk Semua Hal

Untuk file kecil:

```bash
cat file.txt
```

Untuk file panjang:

```bash
less file.txt
```

Untuk log terbaru:

```bash
tail -n 50 app.log
```

Untuk monitoring:

```bash
tail -f app.log
```

### 2. Log Biasanya Dibaca dari Akhir

Log bertambah ke bawah. Jadi error terbaru biasanya ada di bagian akhir.

## Latihan Berbasis Misi

### Misi 3.1 - Investigasi Log Aplikasi Mini

**Skenario:**
Aplikasi mini kamu bermasalah. Ada file log berisi info, warning, dan error. Kamu harus membuat ringkasan insiden.

**Lab:**
File log dummy lokal.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-03
cd ~/linux-cyber-roadmap/module-03

cat > app.log <<'LOG'
2026-06-19 08:00:01 INFO app started
2026-06-19 08:01:10 INFO user doni login success
2026-06-19 08:02:20 WARNING disk usage 82%
2026-06-19 08:03:11 ERROR database connection failed
2026-06-19 08:03:40 INFO retry database connection
2026-06-19 08:04:01 ERROR database timeout
2026-06-19 08:05:15 INFO user guest access /home
2026-06-19 08:06:22 WARNING high memory usage
2026-06-19 08:07:03 ERROR failed to write cache
LOG
```

**Tugas:**

1. Lihat 3 baris pertama log.
2. Lihat 3 baris terakhir log.
3. Hitung jumlah total baris.
4. Cari semua baris `ERROR`.
5. Cari semua baris `WARNING`.
6. Buat file `incident-summary.md` berisi:
   - jumlah error;
   - jumlah warning;
   - error pertama;
   - error terakhir;
   - dugaan masalah utama.

**Batasan:**

- Tidak boleh membuka file dengan editor GUI.
- Gunakan command terminal untuk mengambil informasi.

**Hint Command:**

```text
head, tail, wc, grep, nl, less
```

**Deliverable:**

```text
incident-summary.md
```

**Kriteria Lulus:**

```text
[ ] Bisa menemukan error pertama dan terakhir.
[ ] Bisa menghitung jumlah ERROR dan WARNING.
[ ] Bisa menjelaskan kenapa tail berguna untuk log.
[ ] Bisa membuat ringkasan insiden dari log.
```

**Pertanyaan Refleksi:**

1. Kenapa membaca semua log dari awal bisa tidak efisien?
2. Apa bedanya `grep ERROR app.log` dan `grep -i error app.log`?
3. Kalau log sangat besar, kenapa `less` lebih aman daripada `cat`?

---

### Misi 3.2 - Audit Aktivitas Login Simulasi

**Skenario:**
Kamu diberi log login palsu. Kamu harus mencari aktivitas gagal login.

**Setup Awal:**

```bash
cat > auth-sim.log <<'LOG'
08:00 user=doni action=login status=success ip=192.168.1.10
08:01 user=admin action=login status=failed ip=192.168.1.20
08:02 user=guest action=login status=failed ip=192.168.1.30
08:03 user=doni action=logout status=success ip=192.168.1.10
08:04 user=admin action=login status=failed ip=192.168.1.20
08:05 user=admin action=login status=success ip=192.168.1.20
LOG
```

**Tugas:**

1. Temukan semua login gagal.
2. Hitung berapa kali login gagal terjadi.
3. Temukan IP yang muncul pada login gagal.
4. Buat `auth-report.md` berisi kesimpulan.

**Hint Command:**

```text
grep, wc, cut, awk
```

**Kriteria Lulus:**

```text
[ ] Bisa menemukan status=failed.
[ ] Bisa menyimpulkan IP yang gagal login.
[ ] Bisa menjelaskan kenapa log login penting dalam security.
```

---

# Module 4: Permission, User, Group, dan Ownership

## Tujuan

Kamu paham kenapa Linux bisa menolak akses file, kenapa script tidak bisa dijalankan, dan kenapa permission penting dalam security.

## Command yang Dipelajari

| Command | Untuk Apa | Kapan Dipakai | Risiko |
|---|---|---|---|
| `whoami` | Cek user aktif | Saat cek identitas | Aman |
| `id` | Cek UID/GID/group | Saat debug permission | Aman |
| `groups` | Cek group user | Saat akses device/file group | Aman |
| `ls -l` | Lihat permission | Saat permission denied | Aman |
| `chmod` | Ubah permission | Saat file perlu executable/private | Bisa membuat file terlalu terbuka |
| `chown` | Ubah owner | Saat owner salah | Butuh sudo, bisa merusak akses |
| `chgrp` | Ubah group | Saat akses berbasis group | Bisa salah group |
| `umask` | Default permission file baru | Saat konfigurasi security | Bisa membingungkan |
| `sudo` | Jalankan command sebagai root | Administrasi sistem | Berbahaya jika command salah |
| `sudo -l` | Lihat hak sudo user | Audit privilege | Aman |

## Materi Inti

Contoh output:

```text
-rwxr-xr-- 1 doni users 123 Jun 19 10:00 script.sh
```

Dibaca:

```text
-      tipe file biasa
rwx    owner bisa read/write/execute
r-x    group bisa read/execute
r--    others hanya read
```

Permission umum:

```text
600 = file rahasia, hanya owner bisa baca/tulis
644 = file biasa, owner tulis, orang lain baca
700 = folder private
755 = script/folder bisa dieksekusi/dimasuki orang lain
```

## Latihan Berbasis Misi

### Misi 4.1 - Perbaiki Script yang Tidak Bisa Jalan

**Skenario:**
Kamu menerima script `backup.sh`, tapi saat dijalankan muncul error permission.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-04
cd ~/linux-cyber-roadmap/module-04

cat > backup.sh <<'SCRIPT'
#!/usr/bin/env bash
echo "Backup dimulai"
echo "Backup selesai"
SCRIPT

chmod 644 backup.sh
```

**Tugas:**

1. Cek permission file.
2. Coba jalankan script dan amati error.
3. Ubah permission agar script bisa dijalankan.
4. Jalankan script.
5. Buat `permission-report.md` yang menjelaskan:
   - permission awal;
   - penyebab error;
   - permission akhir;
   - command yang dipakai.

**Batasan:**

- Jangan memakai `chmod 777`.
- Jangan memakai `sudo`.

**Hint Command:**

```text
ls -l, chmod +x, chmod 755
```

**Deliverable:**

```text
permission-report.md
```

**Kriteria Lulus:**

```text
[ ] Script berhasil berjalan.
[ ] Tidak menggunakan chmod 777.
[ ] Bisa menjelaskan fungsi execute bit.
```

---

### Misi 4.2 - Audit Folder Rahasia

**Skenario:**
Kamu ingin membuat folder berisi file rahasia. Folder dan file tidak boleh bisa dibaca user lain.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-04/secrets
cd ~/linux-cyber-roadmap/module-04/secrets

echo "API_KEY=contoh_dummy_jangan_pakai_secret_asli" > secret.env
```

**Tugas:**

1. Set folder agar hanya owner yang bisa masuk.
2. Set file `secret.env` agar hanya owner yang bisa baca/tulis.
3. Cek permission akhir.
4. Buat `secret-permission.md` berisi alasan memilih permission tersebut.

**Hint:**

```text
chmod 700 folder
chmod 600 file
```

**Kriteria Lulus:**

```text
[ ] Folder memakai permission private.
[ ] File secret memakai permission private.
[ ] Bisa menjelaskan kenapa secret tidak boleh 644.
```

---

# Module 5: Pipe, Redirect, dan Standard Stream

## Tujuan

Kamu bisa menghubungkan command, menyimpan output, memisahkan error, dan membuat alur data di terminal.

## Command/Operator yang Dipelajari

| Operator | Untuk Apa | Kapan Dipakai | Risiko |
|---|---|---|---|
| `>` | Simpan output, overwrite file | Membuat file baru dari output | Bisa menimpa file lama |
| `>>` | Tambah output ke akhir file | Logging | File bisa membesar |
| `2>` | Simpan error | Debug error | Aman |
| `2>&1` | Gabung output dan error | Logging lengkap | Bisa mencampur info/error |
| `&>` | Shortcut stdout+stderr | Bash | Tidak POSIX universal |
| `|` | Kirim output ke command lain | Filter data | Output bisa salah diproses |
| `tee` | Tampilkan sekaligus simpan | Logging sambil lihat output | Bisa overwrite tanpa `-a` |
| `/dev/null` | Buang output | Silent command | Bisa menyembunyikan error penting |
| `&&` | Jalankan command berikut jika sukses | Workflow aman | Perlu paham exit code |
| `||` | Jalankan command jika gagal | Fallback/error handling | Bisa menutupi error |

## Materi Inti

Linux punya 3 stream utama:

```text
stdin  = input
stdout = output normal
stderr = output error
```

Contoh:

```bash
ls > files.txt
ls tidak-ada 2> error.txt
ls -lah | grep ".txt"
```

## Latihan Berbasis Misi

### Misi 5.1 - Buat Laporan Output dan Error

**Skenario:**
Kamu diminta menjalankan beberapa command dan memisahkan output normal serta error agar mudah dianalisis.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-05
cd ~/linux-cyber-roadmap/module-05

touch ada.txt
```

**Tugas:**

1. Jalankan command yang sukses dan simpan output ke `success.log`.
2. Jalankan command yang gagal dan simpan error ke `error.log`.
3. Jalankan command yang menghasilkan output dan error, lalu gabungkan ke `combined.log`.
4. Buat `stream-report.md` yang menjelaskan isi tiap file.

**Batasan:**

- Jangan hapus file log.
- Jangan copy paste isi terminal manual ke file; gunakan redirect.

**Hint Command:**

```text
ls, >, 2>, 2>&1, tee
```

**Kriteria Lulus:**

```text
[ ] success.log berisi output normal.
[ ] error.log berisi error.
[ ] combined.log berisi gabungan output/error.
[ ] Bisa menjelaskan bedanya stdout dan stderr.
```

---

### Misi 5.2 - Pipeline Audit File

**Skenario:**
Kamu punya folder berisi banyak file. Kamu harus membuat ringkasan nama file `.log` dan menyimpannya ke report.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-05/pipeline
cd ~/linux-cyber-roadmap/module-05/pipeline

touch app.log auth.log error.log notes.txt data.csv script.sh
```

**Tugas:**

1. Tampilkan semua file.
2. Filter hanya file `.log`.
3. Simpan hasil filter ke `log-files.txt`.
4. Tampilkan hasil ke terminal sekaligus simpan ke file menggunakan `tee`.
5. Hitung jumlah file `.log`.

**Hint Command:**

```text
ls, grep, tee, wc -l
```

**Kriteria Lulus:**

```text
[ ] log-files.txt hanya berisi file .log.
[ ] Jumlah file log diketahui.
[ ] Bisa menjelaskan alur pipeline dari kiri ke kanan.
```

---

# Module 6: Text Processing untuk Data dan Log

## Tujuan

Kamu bisa mengubah teks mentah menjadi informasi: mengambil kolom, menghitung frekuensi, mencari pola, dan membuat ringkasan.

## Command yang Dipelajari

| Command | Untuk Apa | Kapan Dipakai | Catatan |
|---|---|---|---|
| `grep` | Cari baris berdasarkan pola | Cari error/login/IP | Bisa pakai regex |
| `cut` | Ambil kolom sederhana | Data delimiter jelas | Kurang fleksibel |
| `awk` | Ambil/proses kolom | Log, CSV, perhitungan | Sangat kuat |
| `sort` | Mengurutkan | Sebelum `uniq` | Penting untuk counting |
| `uniq` | Menggabungkan baris duplikat berurutan | Hitung frekuensi | Biasanya setelah sort |
| `wc` | Hitung baris/kata/byte | Statistik cepat | Aman |
| `tr` | Ubah/hapus karakter | Normalisasi teks | Hati-hati delimiter |
| `sed` | Edit stream teks | Replace/filter baris | Bisa edit file dengan `-i` |
| `column` | Rapikan tampilan tabel | CSV sederhana | Aman |
| `diff` | Bandingkan file | Cek perubahan config | Aman |

## Materi Inti

Pola umum analisis log:

```text
ambil data -> filter -> ambil kolom -> sort -> hitung -> urutkan hasil
```

Contoh:

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -nr
```

Artinya:

```text
Ambil kolom IP -> urutkan -> hitung kemunculan -> urutkan dari terbanyak
```

## Latihan Berbasis Misi

### Misi 6.1 - Analisis Access Log Web

**Skenario:**
Kamu menjadi admin web kecil. Kamu diberi access log dan harus menjawab IP mana yang paling sering akses, endpoint mana yang error, dan status code apa yang paling banyak.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-06
cd ~/linux-cyber-roadmap/module-06

cat > access.log <<'LOG'
192.168.1.10 GET /index.html 200
192.168.1.20 GET /login 200
192.168.1.10 POST /login 403
192.168.1.30 GET /admin 404
192.168.1.10 GET /dashboard 200
192.168.1.20 POST /login 401
192.168.1.40 GET /admin 404
192.168.1.40 GET /admin 404
192.168.1.50 GET /api/users 500
192.168.1.10 GET /profile 200
LOG
```

**Tugas:**

1. Hitung jumlah total request.
2. Temukan IP paling sering muncul.
3. Hitung jumlah status code masing-masing.
4. Tampilkan hanya request yang status code-nya 4xx atau 5xx.
5. Temukan endpoint yang paling sering menghasilkan 404.
6. Buat `web-log-analysis.md` berisi kesimpulan.

**Batasan:**

- Jangan menghitung manual dengan mata.
- Gunakan pipeline.

**Hint Command:**

```text
awk, sort, uniq -c, sort -nr, grep -E, wc -l
```

**Deliverable:**

```text
web-log-analysis.md
```

**Kriteria Lulus:**

```text
[ ] Bisa menemukan IP teraktif.
[ ] Bisa menghitung status code.
[ ] Bisa menemukan error 4xx/5xx.
[ ] Bisa menjelaskan kenapa sort dibutuhkan sebelum uniq.
```

---

### Misi 6.2 - Bersihkan Data CSV User

**Skenario:**
Kamu menerima data user sederhana. Data harus dirapikan untuk laporan.

**Setup Awal:**

```bash
cat > users.csv <<'CSV'
name,role,city
Doni,admin,Medan
Budi,user,Jakarta
Andi,user,Bandung
Sari,manager,Medan
Rina,user,Jakarta
CSV
```

**Tugas:**

1. Tampilkan data sebagai tabel rapi.
2. Ambil hanya kolom nama.
3. Hitung jumlah user per kota.
4. Hitung jumlah user per role.
5. Buat `user-summary.md`.

**Hint Command:**

```text
column, awk -F ',', cut -d ',', sort, uniq -c
```

**Kriteria Lulus:**

```text
[ ] Bisa membaca CSV sederhana.
[ ] Bisa memilih kolom tertentu.
[ ] Bisa menghitung frekuensi kota dan role.
```

---

# Module 7: Find, Filter, dan Operasi Massal Aman

## Tujuan

Kamu bisa mencari file berdasarkan nama, tipe, ukuran, waktu, permission, dan melakukan operasi massal dengan aman.

## Command yang Dipelajari

| Command | Untuk Apa | Kapan Dipakai | Risiko |
|---|---|---|---|
| `find` | Cari file/folder fleksibel | Audit file | Bisa berbahaya jika digabung `-delete` |
| `xargs` | Jalankan command dari daftar input | Operasi massal | Bermasalah dengan spasi jika tidak pakai `-0` |
| `-print0` | Output aman null separator | File dengan spasi | Aman |
| `xargs -0` | Baca input null separator | Pasangan `-print0` | Aman |
| `rg` | Search teks cepat | Search project | Opsional modern tool |
| `fd` | Find modern lebih nyaman | Search file | Opsional modern tool |

## Materi Inti

Gunakan pola aman:

```bash
find . -name "*.tmp" -print
```

Baru hapus kalau yakin:

```bash
find . -name "*.tmp" -delete
```

Untuk file dengan spasi:

```bash
find . -name "*.txt" -print0 | xargs -0 wc -l
```

## Latihan Berbasis Misi

### Misi 7.1 - Bersihkan File Temporary dengan Mode Aman

**Skenario:**
Folder project memiliki file temporary yang harus dibersihkan. Kamu harus audit dulu, baru hapus.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-07/project/{src,logs,tmp,docs}
cd ~/linux-cyber-roadmap/module-07/project

touch src/main.py src/app.tmp logs/app.log logs/debug.tmp tmp/cache.tmp docs/readme.md "docs/file dengan spasi.tmp"
```

**Tugas:**

1. Cari semua file `.tmp`.
2. Simpan daftar file `.tmp` ke `tmp-files-before.txt`.
3. Hitung jumlah file `.tmp`.
4. Hapus file `.tmp` setelah daftar dibuat.
5. Buktikan tidak ada file `.tmp` tersisa.
6. Buat `cleanup-report.md`.

**Batasan:**

- Wajib print/audit dulu sebelum delete.
- Harus aman untuk nama file dengan spasi.

**Hint Command:**

```text
find, -name, -type f, -print0, xargs -0, wc -l, -delete
```

**Kriteria Lulus:**

```text
[ ] Ada daftar sebelum penghapusan.
[ ] File dengan spasi ikut terdeteksi.
[ ] Tidak ada .tmp tersisa.
[ ] Bisa menjelaskan kenapa audit sebelum delete penting.
```

---

### Misi 7.2 - Cari File Besar dan Buat Rekomendasi

**Skenario:**
Disk hampir penuh. Kamu harus mencari file besar di folder tertentu dan membuat rekomendasi.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-07/storage
cd ~/linux-cyber-roadmap/module-07/storage

truncate -s 1M small.bin
truncate -s 20M medium.bin
truncate -s 50M large.bin
truncate -s 80M video-cache.bin
```

**Tugas:**

1. Cari file lebih besar dari 10M.
2. Tampilkan ukuran file secara human-readable.
3. Urutkan dari terbesar ke terkecil.
4. Buat `storage-audit.md` berisi file mana yang kandidat dihapus/diarsipkan.

**Hint Command:**

```text
find -size, du -h, sort -hr
```

**Kriteria Lulus:**

```text
[ ] Bisa menemukan file besar.
[ ] Bisa mengurutkan ukuran.
[ ] Tidak menghapus file tanpa rekomendasi tertulis.
```

---

# Module 8: Bash Scripting Dasar

## Tujuan

Kamu bisa membuat script Bash sederhana untuk mengotomasi tugas berulang.

## Konsep yang Dipelajari

| Konsep | Untuk Apa | Contoh |
|---|---|---|
| Shebang | Menentukan interpreter | `#!/usr/bin/env bash` |
| Variable | Menyimpan nilai | `name="Doni"` |
| Quoting | Mencegah error spasi/glob | `"$file"` |
| Argument | Input dari command line | `$1`, `$2`, `$@` |
| Exit code | Menandakan sukses/gagal | `exit 1` |
| If | Percabangan | cek file ada/tidak |
| Case | Subcommand/pilihan | start/stop/status |
| Loop | Mengulang | proses banyak file |
| Function | Mengelompokkan logic | `log() { ...; }` |

## Command/Tools

```text
bash, chmod, shellcheck, shfmt
```

## Latihan Berbasis Misi

### Misi 8.1 - Buat Script File Inspector

**Skenario:**
Kamu sering menerima path file/folder dan ingin script yang menjelaskan jenis path tersebut.

**Tugas:**

Buat script `inspect-path.sh` yang:

1. menerima 1 argument path;
2. menolak jika argument kosong;
3. memberi tahu apakah path adalah file, folder, atau tidak ada;
4. jika file, tampilkan jenis file dengan `file`;
5. jika folder, tampilkan jumlah item di dalamnya;
6. exit code gagal jika path tidak ada.

**Batasan:**

- Wajib quote variable.
- Wajib ada usage.
- Jangan pakai `sudo`.

**Hint:**

```text
$1, if, -f, -d, -e, file, ls, wc -l
```

**Deliverable:**

```text
inspect-path.sh
contoh-output.md
```

**Kriteria Lulus:**

```text
[ ] Script menangani argument kosong.
[ ] Script bisa membedakan file/folder.
[ ] Script tidak error pada path dengan spasi.
[ ] Bisa menjelaskan fungsi "$1" dan "$@".
```

---

### Misi 8.2 - Buat Script Log Counter

**Skenario:**
Kamu ingin script yang menghitung jumlah INFO, WARNING, dan ERROR dari file log.

**Tugas:**

Buat `log-counter.sh` yang:

1. menerima path file log;
2. validasi file ada;
3. hitung jumlah `INFO`, `WARNING`, `ERROR`;
4. tampilkan hasil dalam format rapi;
5. exit gagal kalau file tidak ditemukan.

**Hint:**

```text
grep -c, printf, if [ -f ], usage
```

**Kriteria Lulus:**

```text
[ ] Script reusable untuk file log apa pun.
[ ] Ada validasi input.
[ ] Output mudah dibaca.
[ ] Tidak menghitung manual.
```

---

# Module 9: Process, Job, Service, dan System Log

## Tujuan

Kamu bisa memahami program yang sedang berjalan, menghentikan proses bermasalah, dan membaca log sistem.

## Command yang Dipelajari

| Command | Untuk Apa | Kapan Dipakai | Risiko |
|---|---|---|---|
| `ps` | Lihat proses | Audit proses | Aman |
| `pgrep` | Cari PID berdasarkan nama | Cari proses tertentu | Aman |
| `top/htop/btop` | Monitor resource | CPU/memory tinggi | Aman |
| `kill` | Kirim signal ke proses | Stop proses | Bisa menghentikan proses penting |
| `pkill` | Kill berdasarkan nama | Stop proses massal | Hati-hati pattern |
| `jobs` | Lihat job shell | Background job | Aman |
| `fg/bg` | Foreground/background | Job control | Aman |
| `systemctl` | Kelola service | Start/stop/status | Butuh hati-hati dengan sudo |
| `journalctl` | Baca log systemd | Debug service/system | Aman |
| `dmesg` | Kernel log | Debug hardware/driver | Aman |

## Latihan Berbasis Misi

### Misi 9.1 - Investigasi Proses Boros Waktu

**Skenario:**
Ada proses dummy yang berjalan lama. Kamu harus menemukannya dan menghentikannya dengan aman.

**Setup Awal:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-09
cd ~/linux-cyber-roadmap/module-09

sleep 9999 &
echo $! > sleep.pid
```

**Tugas:**

1. Temukan proses `sleep`.
2. Catat PID-nya.
3. Cek apakah PID sama dengan isi `sleep.pid`.
4. Hentikan proses dengan signal normal.
5. Pastikan proses sudah berhenti.
6. Buat `process-report.md`.

**Batasan:**

- Jangan langsung memakai `kill -9`.
- Jangan kill proses yang tidak kamu buat.

**Hint Command:**

```text
ps, pgrep -a, cat, kill, jobs
```

**Kriteria Lulus:**

```text
[ ] Proses ditemukan.
[ ] PID dicatat.
[ ] Proses dihentikan tanpa kill -9.
[ ] Bisa menjelaskan kapan kill -9 dipakai.
```

---

### Misi 9.2 - Baca Error Boot dan Service

**Skenario:**
Kamu ingin melakukan health check sistem setelah boot.

**Tugas:**

1. Cek service yang gagal.
2. Cek error log sejak boot sekarang.
3. Cek log kernel terbaru.
4. Buat `system-health.md` berisi ringkasan.

**Hint Command:**

```text
systemctl --failed, journalctl -p err -b, dmesg, journalctl -b
```

**Kriteria Lulus:**

```text
[ ] Bisa menemukan service failed jika ada.
[ ] Bisa melihat error boot.
[ ] Bisa membedakan journalctl dan dmesg secara sederhana.
```

---

# Module 10: Network Daily Use dari Terminal

## Tujuan

Kamu bisa mengecek koneksi internet, IP, DNS, route, port listening, dan request HTTP.

## Command yang Dipelajari

| Command | Untuk Apa | Kapan Dipakai | Risiko |
|---|---|---|---|
| `ip a` | Lihat IP interface | Cek koneksi | Aman |
| `ip route` | Lihat gateway/routing | Internet tidak jalan | Aman |
| `ping` | Test koneksi ICMP | Cek host reachable | Jangan spam target publik |
| `curl` | Request HTTP/HTTPS | Cek API/web | Hati-hati kirim token |
| `wget` | Download file | Ambil file | Hati-hati sumber file |
| `ss` | Lihat socket/port | Cek service listening | Aman |
| `lsof -i` | Lihat proses network | Cari proses pakai port | Aman |
| `dig` | Query DNS | Debug DNS | Aman |
| `resolvectl` | Cek DNS resolver | Debug DNS Linux modern | Aman |
| `nmcli` | NetworkManager CLI | Wi-Fi/network | Bisa mengubah koneksi |
| `rfkill` | Cek radio block | Wi-Fi/Bluetooth mati | Aman untuk list |

## Latihan Berbasis Misi

### Misi 10.1 - Diagnosa Internet Tidak Jalan

**Skenario:**
Browser tidak bisa buka website. Kamu harus cek masalahnya dari terminal.

**Tugas:**

1. Cek apakah interface punya IP.
2. Cek default route/gateway.
3. Coba ping IP publik.
4. Coba ping domain.
5. Cek DNS resolver.
6. Cek apakah Wi-Fi diblokir.
7. Buat `network-diagnosis.md` berisi kemungkinan masalah:
   - tidak ada IP;
   - tidak ada route;
   - DNS rusak;
   - host tertentu bermasalah.

**Hint Command:**

```text
ip a, ip route, ping, dig, resolvectl status, nmcli device status, rfkill list
```

**Kriteria Lulus:**

```text
[ ] Bisa membedakan masalah koneksi dan masalah DNS.
[ ] Bisa menemukan default gateway.
[ ] Bisa menjelaskan fungsi ping IP vs ping domain.
```

---

### Misi 10.2 - Audit Port Lokal

**Skenario:**
Kamu ingin tahu service apa saja yang membuka port di laptopmu.

**Tugas:**

1. Tampilkan semua port listening.
2. Temukan proses yang membuka port.
3. Jalankan HTTP server lokal sementara.
4. Cek port-nya terbuka.
5. Matikan server.
6. Buat `local-port-audit.md`.

**Setup HTTP server:**

```bash
mkdir -p ~/linux-cyber-roadmap/module-10/web
cd ~/linux-cyber-roadmap/module-10/web
echo "hello local web" > index.html
python -m http.server 8000
```

Buka terminal kedua untuk audit.

**Hint Command:**

```text
ss -tulpn, lsof -i :8000, curl -I http://127.0.0.1:8000
```

**Kriteria Lulus:**

```text
[ ] Bisa menemukan port 8000.
[ ] Bisa menghubungkan port dengan proses.
[ ] Bisa menjelaskan kenapa port listening penting untuk security.
```

---

# Module 11: Package Management Distro-Agnostic

## Tujuan

Kamu bisa memahami konsep package manager tanpa panik jika pindah distro.

## Kenapa Bukan AUR di Materi Utama?

AUR hanya relevan untuk Arch-based distro. Roadmap ini ingin terminal Linux dan cybersecurity foundation yang bisa dibawa ke distro lain. Karena itu:

```text
Konsep package manager = materi utama.
AUR = appendix opsional untuk pengguna Arch.
```

## Konsep yang Dipelajari

| Konsep | Maksud |
|---|---|
| Repository | Sumber package resmi distro |
| Package | Aplikasi/library yang dikelola sistem |
| Install | Memasang package |
| Remove | Menghapus package |
| Update metadata | Memperbarui daftar package |
| Upgrade | Memperbarui package terpasang |
| Search | Mencari package |
| Query | Melihat package yang sudah terpasang |
| Dependency | Package yang dibutuhkan package lain |

## Command Berdasarkan Distro

| Fungsi | Debian/Ubuntu/Mint | Fedora | Arch |
|---|---|---|---|
| Update metadata + upgrade | `sudo apt update && sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` |
| Install | `sudo apt install nama` | `sudo dnf install nama` | `sudo pacman -S nama` |
| Remove | `sudo apt remove nama` | `sudo dnf remove nama` | `sudo pacman -Rns nama` |
| Search | `apt search nama` | `dnf search nama` | `pacman -Ss nama` |
| Info | `apt show nama` | `dnf info nama` | `pacman -Si nama` |
| Installed list | `apt list --installed` | `dnf list installed` | `pacman -Q` |

## Latihan Berbasis Misi

### Misi 11.1 - Install Tools Inti Secara Distro-Agnostic

**Skenario:**
Kamu baru install Linux. Kamu harus menyiapkan tools terminal dasar.

**Tugas:**

1. Identifikasi distro yang kamu pakai.
2. Tentukan package manager yang sesuai.
3. Install tools:
   - `git`
   - `curl`
   - `wget`
   - `tree`
   - `jq`
   - `htop`
4. Verifikasi setiap command tersedia.
5. Buat `package-setup.md` berisi command yang dipakai sesuai distro.

**Hint Command:**

```text
cat /etc/os-release, command -v, apt/dnf/pacman
```

**Kriteria Lulus:**

```text
[ ] Tahu distro yang dipakai.
[ ] Tahu package manager yang dipakai.
[ ] Tools berhasil diverifikasi dengan command -v.
[ ] Tidak mencampur command antar distro.
```

---

# Module 12: Git, SSH, dan Workflow Developer

## Tujuan

Kamu bisa memakai terminal untuk workflow coding, version control, dan koneksi remote legal.

## Command yang Dipelajari

| Command | Untuk Apa | Catatan |
|---|---|---|
| `git init` | Membuat repository | Lokal |
| `git status` | Cek perubahan | Sering dipakai |
| `git add` | Stage file | Sebelum commit |
| `git commit` | Simpan snapshot | Butuh identitas git |
| `git log` | Lihat history | Audit perubahan |
| `git diff` | Lihat perubahan detail | Sebelum commit |
| `ssh` | Login remote | Butuh izin |
| `ssh-keygen` | Buat SSH key | Untuk auth key |
| `scp` | Copy via SSH | Simpler copy |
| `rsync` | Sync file/folder | Cocok backup |

## Latihan Berbasis Misi

### Misi 12.1 - Version Control Project Kecil

**Skenario:**
Kamu membuat project script kecil. Kamu harus melacak perubahan dengan Git.

**Tugas:**

1. Buat folder project.
2. Inisialisasi Git.
3. Buat `README.md`.
4. Buat script `hello.sh`.
5. Commit versi awal.
6. Ubah script.
7. Lihat perbedaan dengan `git diff`.
8. Commit perubahan kedua.
9. Buat `git-report.md` berisi ringkasan commit.

**Batasan:**

- Jangan langsung commit tanpa melihat `git status`.
- Wajib lihat `git diff` sebelum commit kedua.

**Kriteria Lulus:**

```text
[ ] Ada minimal 2 commit.
[ ] Bisa membaca git status.
[ ] Bisa membaca git diff.
[ ] Bisa menjelaskan fungsi commit.
```

---

### Misi 12.2 - Backup Folder dengan Rsync Dry Run

**Skenario:**
Kamu ingin backup folder penting. Sebelum benar-benar sync, kamu harus simulasi dulu.

**Tugas:**

1. Buat folder `source` dan `backup`.
2. Isi `source` dengan beberapa file.
3. Jalankan `rsync --dry-run`.
4. Jika hasil sesuai, jalankan rsync asli.
5. Verifikasi isi backup.
6. Buat `backup-report.md`.

**Hint:**

```text
rsync -av --dry-run source/ backup/
rsync -av source/ backup/
```

**Kriteria Lulus:**

```text
[ ] Melakukan dry run sebelum sync.
[ ] Backup berisi file yang benar.
[ ] Bisa menjelaskan beda source/ dan source.
```

---

# Module 13: Daily Linux Troubleshooting Capstone

## Tujuan

Menggabungkan skill beginner-intermediate menjadi simulasi masalah Linux harian.

## Capstone: Audit Sistem Harian

**Skenario:**
Kamu diminta membuat laporan kondisi laptop Linux harian sebelum dipakai coding/belajar security.

**Tugas:**

Buat script `daily-audit.sh` yang menghasilkan folder report berisi:

1. info user dan sistem;
2. disk usage;
3. memory usage;
4. process paling boros CPU;
5. process paling boros memory;
6. port listening;
7. service failed;
8. error log boot sekarang;
9. network info;
10. DNS test.

**Batasan:**

- Script tidak boleh mengubah sistem.
- Script hanya membaca informasi.
- Output disimpan ke folder `reports/YYYY-MM-DD/`.

**Command yang Mungkin Dipakai:**

```text
whoami, id, uname, df, free, ps, ss, systemctl, journalctl, ip, dig, mkdir, date, tee
```

**Deliverable:**

```text
daily-audit.sh
reports/<tanggal>/system.md
reports/<tanggal>/disk.txt
reports/<tanggal>/memory.txt
reports/<tanggal>/process.txt
reports/<tanggal>/network.txt
reports/<tanggal>/logs.txt
```

**Kriteria Lulus:**

```text
[ ] Script berjalan tanpa sudo.
[ ] Script membuat folder report otomatis.
[ ] Report bisa dibaca manusia.
[ ] Kamu bisa menjelaskan tiap command di script.
```

---

# 7. Cybersecurity Foundation Lab Level

---

# Module 14: Setup Lab Cybersecurity yang Legal

## Tujuan

Kamu punya lingkungan belajar security yang jelas, aman, dan legal.

## Lab yang Direkomendasikan

| Lab | Fungsi |
|---|---|
| Localhost | Eksperimen command aman |
| VM Linux | Audit sistem sendiri |
| DVWA | Web vulnerability basic |
| OWASP Juice Shop | Web security modern |
| PortSwigger Academy | Web security structured lab |
| OverTheWire Bandit | Linux/security CLI practice |

## Latihan Berbasis Misi

### Misi 14.1 - Buat Kontrak Lab Pribadi

**Skenario:**
Sebelum belajar security, kamu harus menulis batasan agar tidak salah target.

**Tugas:**

Buat file `LAB_RULES.md` berisi:

1. target yang boleh diuji;
2. target yang tidak boleh diuji;
3. tools yang boleh dipakai di lab;
4. hal yang tidak boleh dilakukan ke internet publik;
5. format catatan/report.

**Kriteria Lulus:**

```text
[ ] Ada daftar target legal.
[ ] Ada daftar larangan.
[ ] Ada format report.
[ ] Kamu bisa menjelaskan kenapa scope penting.
```

---

### Misi 14.2 - Bangun Struktur Folder Lab

**Skenario:**
Kamu butuh struktur catatan yang rapi untuk pembelajaran security.

**Tugas:**

Buat struktur:

```text
~/cyber-lab/
  notes/
  reports/
  evidence/
  screenshots/
  scripts/
  targets/
  wordlists-lab-only/
```

Buat file:

```text
README.md
LAB_RULES.md
report-template.md
```

**Kriteria Lulus:**

```text
[ ] Struktur folder ada.
[ ] Ada README.
[ ] Ada report template.
[ ] Tidak ada target publik di scope.
```

---

# Module 15: Networking Lab untuk Security

## Tujuan

Memahami IP, port, DNS, TCP/UDP, dan traffic menggunakan lab lokal.

## Latihan Berbasis Misi

### Misi 15.1 - Pemetaan Network Lokal Sendiri

**Skenario:**
Kamu ingin memahami alamat IP komputer sendiri dan jalur koneksi keluar.

**Tugas:**

1. Cek IP interface.
2. Cek route default.
3. Cek DNS resolver.
4. Test koneksi ke IP.
5. Test koneksi ke domain.
6. Buat diagram sederhana di `network-map.md`.

**Hint Command:**

```text
ip a, ip route, resolvectl status, ping, dig
```

**Kriteria Lulus:**

```text
[ ] Bisa menemukan IP sendiri.
[ ] Bisa menemukan gateway.
[ ] Bisa menjelaskan peran DNS.
```

---

### Misi 15.2 - Komunikasi Client-Server Lokal dengan Netcat

**Skenario:**
Kamu ingin memahami konsep port dan koneksi TCP menggunakan localhost.

**Lab:**
Localhost saja.

**Tugas:**

1. Jalankan listener di port 9999 pada terminal pertama.
2. Hubungkan dari terminal kedua ke port itu.
3. Kirim pesan teks.
4. Amati koneksi dengan `ss`.
5. Buat `netcat-lab.md` berisi diagram alur client-server.

**Batasan:**

- Hanya gunakan `127.0.0.1`.
- Jangan membuka listener ke internet publik.

**Hint Command:**

```text
nc -l -p 9999
nc 127.0.0.1 9999
ss -tnp
```

**Kriteria Lulus:**

```text
[ ] Pesan berhasil dikirim antar terminal.
[ ] Bisa melihat koneksi dengan ss.
[ ] Bisa menjelaskan client, server, port.
```

---

# Module 16: HTTP, Browser, Proxy, dan Web Fundamental

## Tujuan

Memahami web dari request/response, bukan hanya tampilan browser.

## Command/Tools

| Tool | Untuk Apa |
|---|---|
| `curl` | Mengirim HTTP request dari terminal |
| `jq` | Membaca JSON |
| Browser DevTools | Melihat network request |
| Burp/ZAP | Proxy lab untuk melihat request/response |
| Python HTTP server | Web server lokal sederhana |

## Latihan Berbasis Misi

### Misi 16.1 - Bedah HTTP Lokal

**Skenario:**
Kamu membuat web server lokal dan melihat request/response-nya.

**Setup:**

```bash
mkdir -p ~/cyber-lab/targets/local-http
cd ~/cyber-lab/targets/local-http
cat > index.html <<'HTML'
<!doctype html>
<html>
<head><title>Local Lab</title></head>
<body><h1>Hello HTTP</h1></body>
</html>
HTML
python -m http.server 8000
```

**Tugas:**

1. Akses dengan browser.
2. Akses dengan `curl`.
3. Ambil hanya header.
4. Ambil body.
5. Lihat status code.
6. Buat `http-local-report.md`.

**Hint:**

```text
curl -I, curl -v, curl -s, browser devtools
```

**Kriteria Lulus:**

```text
[ ] Bisa menjelaskan status code 200.
[ ] Bisa membedakan header dan body.
[ ] Bisa menjelaskan fungsi curl -I.
```

---

### Misi 16.2 - Baca JSON API Dummy

**Skenario:**
Security dan backend sering berhubungan dengan JSON. Kamu harus bisa membaca JSON dari terminal.

**Setup:**

```bash
cat > user.json <<'JSON'
{
  "id": 1,
  "name": "Doni",
  "role": "student",
  "active": true
}
JSON
```

**Tugas:**

1. Format JSON dengan `jq`.
2. Ambil field `name`.
3. Ambil field `role`.
4. Buat `json-notes.md`.

**Hint:**

```text
jq ., jq .name, jq -r .name
```

**Kriteria Lulus:**

```text
[ ] Bisa membaca JSON.
[ ] Bisa mengambil field tertentu.
[ ] Bisa menjelaskan kenapa jq berguna.
```

---

# Module 17: Reconnaissance di Lab

## Tujuan

Memahami recon sebagai proses pemetaan target **di lab legal**, bukan menyerang target nyata.

## Tools

| Tool | Untuk Apa | Batasan |
|---|---|---|
| `nmap` | Scan host/port di lab | Jangan scan IP publik tanpa izin |
| `ss` | Lihat port lokal | Aman |
| `curl` | Cek HTTP service | Hanya target lab |
| `nc` | Cek koneksi port | Hanya target lab |

## Latihan Berbasis Misi

### Misi 17.1 - Recon Localhost

**Skenario:**
Kamu menjalankan web server lokal dan ingin memetakan port yang terbuka.

**Setup:**

Jalankan Python HTTP server di port 8000 seperti module sebelumnya.

**Tugas:**

1. Cek port lokal dengan `ss`.
2. Scan localhost dengan `nmap`.
3. Cek service HTTP dengan `curl`.
4. Buat `recon-localhost.md` berisi:
   - target;
   - scope;
   - port ditemukan;
   - service;
   - bukti command output;
   - rekomendasi keamanan.

**Batasan:**

- Target hanya `127.0.0.1`.
- Jangan scan jaringan kampus/kos/publik.

**Hint:**

```text
ss -tulpn
nmap 127.0.0.1
curl -I http://127.0.0.1:8000
```

**Kriteria Lulus:**

```text
[ ] Scope jelas.
[ ] Port 8000 teridentifikasi.
[ ] Ada report recon.
[ ] Bisa menjelaskan kenapa nmap ke target publik tanpa izin berbahaya.
```

---

# Module 18: Web Security Basic di Lab

## Tujuan

Mengenal vulnerability web secara legal di lab.

## Lab Wajib

Pilih minimal satu:

```text
DVWA lokal
OWASP Juice Shop lokal
PortSwigger Web Security Academy
```

## Materi

```text
Authentication vs authorization
Input validation
IDOR concept
XSS concept
SQL injection concept
File upload risk
Path traversal concept
Security misconfiguration
```

## Latihan Berbasis Misi

### Misi 18.1 - Request/Response Journal

**Skenario:**
Sebelum mencari vulnerability, kamu harus bisa membaca request/response.

**Lab:**
DVWA/Juice Shop/PortSwigger lab.

**Tugas:**

1. Buka lab legal.
2. Login dengan akun lab yang disediakan.
3. Buka DevTools atau proxy.
4. Catat satu request GET.
5. Catat satu request POST.
6. Catat header penting:
   - Host
   - Cookie
   - User-Agent
   - Content-Type
7. Buat `request-response-journal.md`.

**Batasan:**

- Jangan memakai akun nyata.
- Jangan kirim request ke target di luar lab.
- Sensor token/cookie jika screenshot dibagikan.

**Kriteria Lulus:**

```text
[ ] Bisa membedakan GET dan POST.
[ ] Bisa menemukan cookie.
[ ] Bisa menjelaskan fungsi header.
[ ] Bisa membuat catatan request/response.
```

---

### Misi 18.2 - Authorization Check di Lab

**Skenario:**
Banyak bug terjadi saat user biasa bisa mengakses data user lain. Kamu akan memahami konsepnya di lab resmi.

**Lab:**
PortSwigger Academy lab authorization atau Juice Shop challenge yang relevan.

**Tugas:**

1. Baca scope lab.
2. Login sebagai user lab.
3. Identifikasi fitur yang menampilkan data user.
4. Amati parameter/request yang berhubungan dengan user id/order id/profile id.
5. Catat perilaku aplikasi.
6. Buat report konseptual:
   - apa itu authorization;
   - apa risikonya jika authorization gagal;
   - bagaimana mitigasinya.

**Batasan:**

- Ikuti instruksi lab.
- Jangan mencoba ke aplikasi nyata.
- Tidak perlu mencantumkan cookie/token asli.

**Kriteria Lulus:**

```text
[ ] Bisa menjelaskan authn vs authz.
[ ] Bisa membuat report risiko IDOR/authorization flaw secara konsep.
[ ] Bisa menyebut mitigasi: server-side authorization check.
```

---

# Module 19: Linux Security Audit di Lab

## Tujuan

Mengaudit konfigurasi Linux dari sudut pandang security.

## Latihan Berbasis Misi

### Misi 19.1 - Audit Permission Buruk

**Skenario:**
Sebuah folder lab memiliki file dengan permission terlalu longgar. Kamu harus menemukan dan memperbaikinya.

**Setup:**

```bash
mkdir -p ~/cyber-lab/targets/linux-permission
cd ~/cyber-lab/targets/linux-permission

touch normal.txt secret.env public.log script.sh
chmod 644 normal.txt
chmod 666 secret.env
chmod 777 script.sh
chmod 644 public.log
```

**Tugas:**

1. Cari file world-writable.
2. Cari file executable yang permission-nya terlalu longgar.
3. Perbaiki permission:
   - secret menjadi private;
   - script executable tanpa 777.
4. Buat `permission-audit-report.md`.

**Hint:**

```text
find . -perm -o+w, ls -l, chmod 600, chmod 755
```

**Kriteria Lulus:**

```text
[ ] File world-writable ditemukan.
[ ] Permission diperbaiki.
[ ] Bisa menjelaskan risiko chmod 777.
```

---

### Misi 19.2 - Audit Service Exposure Lokal

**Skenario:**
Kamu harus tahu service apa saja yang membuka port di mesin lab.

**Tugas:**

1. Tampilkan semua listening port.
2. Hubungkan port dengan process.
3. Tentukan apakah service perlu terbuka.
4. Buat `service-exposure.md`.

**Hint:**

```text
ss -tulpn, lsof -i, systemctl status
```

**Kriteria Lulus:**

```text
[ ] Bisa menemukan port listening.
[ ] Bisa menemukan process/service terkait.
[ ] Bisa membuat rekomendasi hardening.
```

---

# Module 20: Crypto, Hash, Encoding, dan Password Concept

## Tujuan

Memahami perbedaan encoding, hashing, encryption, dan password storage.

## Command

| Command | Untuk Apa |
|---|---|
| `base64` | Encoding/decoding base64 |
| `sha256sum` | Hash/checksum file |
| `md5sum` | Checksum lama, bukan untuk password |
| `openssl rand` | Generate random bytes/token |
| `gpg` | Encryption/signing file dasar |

## Latihan Berbasis Misi

### Misi 20.1 - Verifikasi Integritas File

**Skenario:**
Kamu ingin memastikan file tidak berubah.

**Tugas:**

1. Buat file `message.txt`.
2. Hitung SHA256.
3. Ubah isi file.
4. Hitung ulang SHA256.
5. Bandingkan hasil.
6. Buat `hash-integrity.md`.

**Hint:**

```text
sha256sum, diff
```

**Kriteria Lulus:**

```text
[ ] Bisa melihat hash berubah setelah file diubah.
[ ] Bisa menjelaskan hash bukan encryption.
```

---

### Misi 20.2 - Encoding Bukan Encryption

**Skenario:**
Banyak pemula mengira base64 itu encryption. Kamu harus membuktikan bahwa base64 mudah dibalik.

**Tugas:**

1. Encode teks dummy dengan base64.
2. Decode kembali.
3. Buat catatan perbedaan encoding dan encryption.

**Kriteria Lulus:**

```text
[ ] Bisa encode/decode base64.
[ ] Bisa menjelaskan kenapa base64 tidak aman untuk secret.
```

---

# Module 21: Blue Team Basic - Log, Detection, dan Incident Notes

## Tujuan

Mengenal cara membaca log untuk mendeteksi masalah atau aktivitas mencurigakan di lab.

## Latihan Berbasis Misi

### Misi 21.1 - Analisis Login Gagal Simulasi

**Skenario:**
Kamu diberi log simulasi login. Kamu harus menentukan apakah ada percobaan login mencurigakan.

**Setup:**

```bash
mkdir -p ~/cyber-lab/blue-team
cd ~/cyber-lab/blue-team

cat > auth.log <<'LOG'
08:00 login user=doni status=success ip=10.0.0.10
08:01 login user=admin status=failed ip=10.0.0.20
08:02 login user=admin status=failed ip=10.0.0.20
08:03 login user=admin status=failed ip=10.0.0.20
08:04 login user=guest status=failed ip=10.0.0.30
08:05 login user=doni status=success ip=10.0.0.10
LOG
```

**Tugas:**

1. Hitung total login gagal.
2. Temukan IP dengan gagal login terbanyak.
3. Temukan username yang paling sering gagal.
4. Buat `incident-note.md` berisi timeline dan rekomendasi.

**Hint:**

```text
grep, awk, sort, uniq -c, sort -nr
```

**Kriteria Lulus:**

```text
[ ] Bisa menemukan pola gagal login.
[ ] Bisa membuat timeline.
[ ] Bisa menulis rekomendasi defensif.
```

---

# Module 22: Risk Map Teknik Offensive di Lab

## Tujuan

Memahami teknik yang bisa ilegal jika dilakukan ke target nyata, lalu memetakannya ke lab legal dan mitigasi.

## Tabel Risk Map

| Teknik | Kenapa Berisiko di Dunia Nyata | Tempat Belajar Legal | Fokus Pembelajaran |
|---|---|---|---|
| Port scanning | Bisa dianggap probing tanpa izin | localhost, VM sendiri, CTF | Memahami exposure service |
| Content discovery | Bisa membebani/mengintip struktur aplikasi | DVWA/Juice Shop/CTF | Memahami hidden route dan misconfig |
| Brute force | Menyerang akun orang | lab login dummy | Memahami rate limit dan lockout |
| Password cracking | Bisa menyalahgunakan hash curian | hash dummy/lab | Memahami password policy |
| SQL injection | Mengakses/mengubah database tanpa izin | PortSwigger/DVWA | Memahami input validation |
| XSS | Bisa mencuri session/menipu user | PortSwigger/Juice Shop | Memahami output encoding |
| IDOR | Bisa akses data orang lain | lab authorization | Memahami access control |
| File upload abuse | Bisa menjalankan file berbahaya | lab upload vulnerability | Memahami validasi upload |
| Path traversal | Bisa baca file sensitif | lab traversal | Memahami path validation |
| SSRF | Bisa akses internal service | lab SSRF | Memahami network boundary |
| Privilege escalation | Mengambil hak lebih tinggi | VM sendiri/CTF | Memahami hardening |
| Persistence | Menetap di sistem tanpa izin | hanya konsep/defense lab | Memahami detection |
| Malware | Merusak/mencuri data | analisis statis sampel aman | Memahami indikator bahaya |

## Latihan Berbasis Misi

### Misi 22.1 - Buat Peta Risiko Pribadi

**Skenario:**
Kamu ingin belajar offensive security tanpa kehilangan arah legal.

**Tugas:**

Buat `offensive-risk-map.md` yang berisi minimal 10 teknik:

```text
Teknik:
Risiko jika di dunia nyata:
Lab legal untuk belajar:
Command/tool yang mungkin muncul:
Tujuan defensif:
Mitigasi:
```

**Batasan:**

- Tidak boleh berisi target nyata.
- Tidak boleh berisi instruksi menyerang pihak ketiga.
- Harus menyertakan mitigasi.

**Kriteria Lulus:**

```text
[ ] Setiap teknik punya lab legal.
[ ] Setiap teknik punya mitigasi.
[ ] Kamu bisa menjelaskan bahwa mengetahui teknik bukan berarti boleh memakai sembarangan.
```

---

# 8. Advanced Level

---

# Advanced Module 1: Bash Advanced dan CLI Tooling

## Tujuan

Membuat tool CLI Bash yang lebih rapi dan tahan error.

## Materi

```text
[[ ]] vs [ ]
(( )) arithmetic
parameter expansion
getopts
here document
process substitution
trap EXIT/ERR/INT
mktemp
file descriptor
set -Eeuo pipefail
```

## Latihan Berbasis Misi

### Misi A1.1 - Buat CLI Tool `labctl`

**Skenario:**
Kamu ingin punya tool untuk mengelola folder lab.

**Tugas:**

Buat script `labctl` dengan subcommand:

```text
labctl init <nama-lab>
labctl note <nama-lab> <judul>
labctl report <nama-lab>
labctl tree <nama-lab>
```

Fitur:

1. `init` membuat struktur lab.
2. `note` membuat file markdown catatan.
3. `report` membuat template report.
4. `tree` menampilkan struktur.
5. Wajib ada `usage`.
6. Wajib validasi input.
7. Wajib aman untuk nama lab sederhana.

**Hint:**

```text
case, function, parameter expansion, date, mkdir, cat <<EOF, regex validation
```

**Kriteria Lulus:**

```text
[ ] Semua subcommand berjalan.
[ ] Input kosong ditolak.
[ ] Nama lab divalidasi.
[ ] Struktur folder konsisten.
[ ] ShellCheck tidak memberi error besar.
```

---

# Advanced Module 2: Terminal Productivity dan Dotfiles

## Tujuan

Membuat terminal nyaman untuk kerja jangka panjang.

## Materi

```text
readline shortcut
history search
alias vs function
tmux
fzf
rg/fd/bat/eza
~/.bashrc
~/bin
dotfiles backup
```

## Latihan Berbasis Misi

### Misi A2.1 - Bangun Terminal Workspace

**Skenario:**
Kamu ingin setup terminal yang cepat untuk daily use dan lab.

**Tugas:**

1. Buat `~/bin` dan masukkan ke PATH.
2. Buat alias aman:
   - `ll`
   - `gs`
   - `ports`
   - `jerr`
3. Buat function `mkcd`.
4. Setup tmux workflow minimal 3 pane:
   - command;
   - log;
   - notes.
5. Buat `terminal-workflow.md` berisi screenshot/penjelasan.

**Kriteria Lulus:**

```text
[ ] Alias berjalan setelah source ~/.bashrc.
[ ] Function mkcd berjalan.
[ ] Bisa detach/attach tmux.
[ ] Workflow terdokumentasi.
```

---

# Advanced Module 3: Advanced Troubleshooting Linux

## Tujuan

Investigasi masalah sistem secara metodis.

## Latihan Berbasis Misi

### Misi A3.1 - Troubleshooting Playbook

**Skenario:**
Kamu ingin membuat playbook untuk masalah Linux umum.

**Tugas:**

Buat `troubleshooting-playbook.md` untuk kasus:

1. Disk penuh.
2. RAM penuh.
3. CPU tinggi.
4. Service gagal.
5. DNS gagal.
6. Permission denied.
7. Port sudah dipakai.

Untuk tiap kasus tulis:

```text
Gejala:
Command diagnosis:
Cara membaca output:
Aksi aman:
Aksi berbahaya yang harus dihindari:
```

**Command yang Dipakai:**

```text
df, du, free, ps, top, systemctl, journalctl, ip, dig, ss, lsof, ls -l, chmod
```

**Kriteria Lulus:**

```text
[ ] Tiap kasus punya command diagnosis.
[ ] Ada cara membaca output.
[ ] Ada aksi aman dan aksi yang dihindari.
```

---

# Advanced Module 4: Traffic Analysis dan Packet Capture

## Tujuan

Memahami traffic jaringan di lab lokal.

## Latihan Berbasis Misi

### Misi A4.1 - Capture HTTP Localhost

**Skenario:**
Kamu ingin melihat request HTTP secara nyata lewat packet capture.

**Lab:**
Localhost Python HTTP server.

**Tugas:**

1. Jalankan HTTP server lokal.
2. Capture traffic port 8000 dengan tcpdump.
3. Request halaman dengan curl.
4. Simpan capture ke file `.pcap`.
5. Buka di Wireshark.
6. Buat `packet-analysis.md`.

**Batasan:**

- Capture hanya interface localhost atau lab.
- Jangan capture jaringan orang lain.

**Hint:**

```text
tcpdump -i lo port 8000
curl http://127.0.0.1:8000
tcpdump -w file.pcap
```

**Kriteria Lulus:**

```text
[ ] Bisa melihat request HTTP.
[ ] Bisa menyimpan pcap.
[ ] Bisa menjelaskan kenapa HTTPS berbeda dari HTTP biasa.
```

---

# Advanced Module 5: Web Security Intermediate di Lab

## Tujuan

Belajar vulnerability web lebih serius dengan report dan mitigasi.

## Latihan Berbasis Misi

### Misi A5.1 - Satu Finding, Satu Report

**Skenario:**
Kamu menyelesaikan satu lab web security resmi. Kamu harus menulis report profesional.

**Lab:**
PortSwigger Academy / DVWA / Juice Shop.

**Tugas:**

1. Pilih satu lab legal.
2. Tulis scope.
3. Catat request/response penting.
4. Jelaskan vulnerability secara konsep.
5. Jelaskan impact.
6. Jelaskan mitigasi.
7. Buat report dengan struktur:

```text
Summary
Scope
Affected Feature
Steps to Reproduce
Evidence
Impact
Root Cause
Recommendation
References
```

**Batasan:**

- Tidak memakai target nyata.
- Jangan menyimpan cookie/token asli di report publik.
- Fokus pada pembelajaran dan mitigasi.

**Kriteria Lulus:**

```text
[ ] Report bisa dipahami orang non-teknis.
[ ] Ada detail teknis secukupnya.
[ ] Ada rekomendasi perbaikan.
```

---

# Advanced Module 6: Hardening Linux dan Service Exposure

## Tujuan

Menerapkan prinsip mengurangi risiko pada sistem Linux.

## Latihan Berbasis Misi

### Misi A6.1 - Hardening Checklist VM Lab

**Skenario:**
Kamu punya VM Linux lab. Kamu ingin membuat checklist hardening dasar.

**Tugas:**

Buat `linux-hardening-checklist.md` yang mengecek:

1. user dan group;
2. sudo privilege;
3. SSH config;
4. service listening;
5. package update status;
6. firewall status;
7. file permission sensitif;
8. log error;
9. backup penting;
10. rekomendasi tindakan.

**Command yang Dipakai:**

```text
id, groups, sudo -l, ss, systemctl, journalctl, find, ls -l
```

**Kriteria Lulus:**

```text
[ ] Checklist tidak asal mengubah sistem.
[ ] Semua temuan punya rekomendasi.
[ ] Bisa menjelaskan prinsip least privilege.
```

---

# Advanced Module 7: Automation for Daily Security Audit

## Tujuan

Membuat automation audit yang aman dan read-only.

## Latihan Berbasis Misi

### Misi A7.1 - Buat `security-audit.sh`

**Skenario:**
Kamu ingin script yang membaca kondisi security dasar sistem tanpa mengubah apa pun.

**Tugas:**

Script menghasilkan report:

1. user info;
2. sudo privilege info;
3. listening ports;
4. failed services;
5. boot errors;
6. world-writable files di folder lab;
7. file permission secret di folder lab;
8. hash report untuk file penting dummy.

**Batasan:**

- Read-only kecuali membuat file report.
- Tidak scan network publik.
- Tidak mengubah permission otomatis.

**Kriteria Lulus:**

```text
[ ] Script aman dijalankan.
[ ] Output tersimpan rapi.
[ ] Ada rekomendasi manual, bukan auto-fix berbahaya.
```

---

# Advanced Module 8: Final Capstone Project

## Tujuan

Membuktikan kamu bisa memakai terminal Linux untuk daily use dan cybersecurity learning secara utuh.

## Final Project: Linux Cyber Lab Toolkit

Buat toolkit berisi:

```text
linux-cyber-toolkit/
  bin/
    daily-audit.sh
    security-audit.sh
    log-counter.sh
    inspect-path.sh
    labctl
  reports/
  notes/
  evidence/
  targets/
  README.md
  LAB_RULES.md
```

## Tugas Final

1. Buat semua script minimal.
2. Buat README cara pakai.
3. Buat LAB_RULES.
4. Jalankan audit harian.
5. Jalankan audit security di folder lab.
6. Buat satu report web lab legal.
7. Buat satu report packet capture localhost.
8. Buat refleksi akhir.

## Kriteria Lulus Final

```text
[ ] Toolkit punya struktur rapi.
[ ] Semua script punya usage.
[ ] Semua script validasi input.
[ ] Tidak ada aktivitas ke target ilegal.
[ ] Ada minimal 3 report.
[ ] Bisa menjelaskan fungsi setiap script dan command utama.
```

---

# Appendix A - Command Reference Berdasarkan Fungsi

## Navigasi

```text
pwd, ls, cd, tree, realpath, basename, dirname
```

## File

```text
touch, mkdir, cp, mv, rm, file, stat, ln, readlink
```

## Baca File

```text
cat, less, head, tail, nl, wc
```

## Permission

```text
whoami, id, groups, ls -l, chmod, chown, chgrp, umask, sudo
```

## Stream

```text
>, >>, 2>, 2>&1, |, tee, /dev/null
```

## Text Processing

```text
grep, cut, awk, sed, sort, uniq, tr, column, diff
```

## Search

```text
find, xargs, locate, rg, fd
```

## Process

```text
ps, pgrep, top, htop, btop, kill, pkill, jobs, fg, bg, nohup
```

## System

```text
systemctl, journalctl, dmesg, hostnamectl, timedatectl
```

## Network

```text
ip, ping, curl, wget, ss, lsof, dig, host, resolvectl, nmcli, rfkill, nc
```

## Cyber Lab

```text
nmap, tcpdump, wireshark, burp, zap, jq
```

---

# Appendix B - Package Manager Antar Distro

| Fungsi | Debian/Ubuntu/Mint | Fedora | Arch |
|---|---|---|---|
| Update | `sudo apt update && sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` |
| Install | `sudo apt install pkg` | `sudo dnf install pkg` | `sudo pacman -S pkg` |
| Remove | `sudo apt remove pkg` | `sudo dnf remove pkg` | `sudo pacman -Rns pkg` |
| Search | `apt search pkg` | `dnf search pkg` | `pacman -Ss pkg` |
| Info | `apt show pkg` | `dnf info pkg` | `pacman -Si pkg` |

---

# Appendix C - Arch/AUR Opsional

AUR bukan materi utama Linux umum. AUR hanya untuk pengguna Arch/Arch-based.

Pelajari AUR setelah kamu paham:

```text
package manager resmi
risiko package tidak resmi
PKGBUILD
build dari source
trust model
```

Prinsip:

```text
[ ] Jangan install AUR tanpa membaca PKGBUILD.
[ ] Jangan menganggap AUR sama dengan repository resmi.
[ ] Jangan menjadikan AUR sebagai pondasi roadmap Linux umum.
```

---

# Appendix D - Rubrik Penilaian Diri

## Level 1 - Beginner Aman

```text
[ ] Bisa navigasi folder.
[ ] Bisa baca file/log kecil.
[ ] Bisa copy/move/delete aman.
[ ] Bisa permission dasar.
[ ] Bisa pipe sederhana.
```

## Level 2 - Intermediate Daily Linux

```text
[ ] Bisa grep/sed/awk/find.
[ ] Bisa script Bash sederhana.
[ ] Bisa debug process/service/log.
[ ] Bisa cek network/DNS/port.
[ ] Bisa package management sesuai distro.
```

## Level 3 - Cybersecurity Foundation

```text
[ ] Punya lab legal.
[ ] Bisa recon localhost/lab.
[ ] Bisa membaca HTTP request/response.
[ ] Bisa audit permission dan service.
[ ] Bisa membuat report security sederhana.
```

## Level 4 - Advanced Practical

```text
[ ] Bisa membuat CLI tool Bash.
[ ] Bisa troubleshooting sistem metodis.
[ ] Bisa capture dan baca traffic lab.
[ ] Bisa hardening checklist.
[ ] Bisa automation audit read-only.
[ ] Bisa membuat final toolkit.
```

---

# Penutup

Latihan yang bagus bukan sekadar mengetik command.

Latihan yang bagus harus membuat kamu:

```text
menganalisis situasi -> memilih command -> membaca output -> membuat keputusan -> mendokumentasikan hasil
```

Itulah skill terminal Linux yang benar-benar berguna untuk daily use dan cybersecurity learning.

Pegangan akhir:

```text
Terminal fluency = command + konteks + output + keputusan aman.
Cybersecurity learning = teknik + lab legal + report + mitigasi.
```
