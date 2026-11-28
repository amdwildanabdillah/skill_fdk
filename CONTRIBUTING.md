# Panduan Kontribusi (`CONTRIBUTING.md`)

Terima kasih atas minat Anda untuk berkontribusi pada **`fdk-uinsa-skripsi-skills`**! Repositori terbuka ini dibangun secara kolaboratif untuk membantu mahasiswa dan sivitas akademika **Fakultas Dakwah dan Komunikasi (FDK) UIN Sunan Ampel Surabaya** menjaga kualitas metodologis, substansi integrasi keilmuan (*Twin Towers*), dan ketertiban tata tulis skripsi lintas 5 Program Studi (**BKI, PMI, MD, KPI, dan Ilmu Komunikasi**).

---

## Apa Saja yang Bisa Dikontribusikan?

1. **Pembaruan Kebijakan Resmi Fakultas/Prodi:** Menyesuaikan aturan apabila terbit SK Dekan baru, suplemen pedoman Prodi, atau pembaruan template artikel jurnal di lingkungan FDK UINSA.
2. **Pengayaan Contoh Lintas 5 Prodi & 6 Jalur:** Menambahkan contoh studi kasus, pemetaan teori, atau contoh jembatan terminologi keilmuan pada folder `references/` untuk Prodi BKI, PMI, MD, KPI, dan Ilmu Komunikasi.
3. **Penyempurnaan Ketajaman *Prompt* pada `SKILL.md`:** Memperbaiki instruksi agar AI (baik agen di VS Code/Claude Code/Antigravity maupun AI web seperti Claude, Gemini, dan ChatGPT) bekerja lebih akurat dan bebas halusinasi.
4. **Koreksi Salah Ketik & Transliterasi:** Memperbaiki kesalahan penulisan ejaan EYD V, diakritik transliterasi Arab-Latin, atau format Turabian 8th Edition.

---

## Standar Penulisan Modul Skill

Agar seluruh skill kompatibel dengan standar *Agent Skills* sekaligus nyaman diunggah ke AI berbasis web, patuhi kaidah berikut:

### 1. Struktur Folder & Frontmatter YAML
- Setiap modul berada di `skills/fdk-<nama-modul>/SKILL.md` dengan berkas rujukan pendukung di `skills/fdk-<nama-modul>/references/*.md`.
- Bagian paling atas `SKILL.md` **wajib** memuat blok YAML frontmatter yang hanya terdiri dari `name` (huruf kecil dengan tanda hubung, sama persis dengan nama folder) dan `description` yang menjelaskan **apa yang dilakukan skill** serta **kapan skill dipanggil** (`"Gunakan saat diminta ..."`):
  ```yaml
  ---
  name: "fdk-nama-skill"
  description: "Deskripsi padat tugas skill sesuai Panduan Skripsi FDK UINSA 2024. Gunakan saat diminta ..."
  ---
  ```

### 2. Akurasi Rujukan Buku Panduan
- Setiap aturan normatif (ukuran kertas, margin, kuota kata, sistematika bab, komponen nilai, maupun sitasi) **wajib menyertakan rujukan bab/tabel/halaman** ke *Panduan Penulisan Skripsi FDK UINSA 2024* (misal: `Tabel 4.4 Hal. 20–22`, `Bab VI Hal. 34–40`).
- Jangan mencampur aturan gaya selingkung kampus lain (seperti penggunaan *ibid.* atau sitasi *bodynote* APA untuk badan naskah skripsi FDK) ke dalam modul tata tulis/sitasi skripsi FDK.

### 3. Perlindungan Privasi, Etika, & Kebersihan Repositori
- **Kerahasiaan Data Pribadi:** Dilarang menyertakan data rahasia konseli (khususnya studi kasus BKI), nomor telepon/alamat pribadi informan lapangan, atau draf penuh skripsi mahasiswa yang belum dipublikasikan tanpa izin penulisnya.
- **Jangan Commit Berkas Mentahan (`_sources/`):** Folder `_sources/` sudah didaftarkan di `.gitignore`. Jangan mengunggah PDF mentah berhak cipta, arsip biner `.docx` sementara, atau draf pribadi ke dalam *commit*.

---

## Alur Mengajukan *Pull Request* (PR)

1. **Fork** repositori ini dan buat *branch* baru yang deskriptif (contoh: `feat/contoh-kasus-prodi-bki` atau `fix/contoh-turabian-hadis`).
2. Lakukan perubahan pada berkas di `skills/` atau `docs/`.
3. Periksa daftar periksa mandiri berikut sebelum mengirim PR:
   - [ ] Frontmatter YAML pada `SKILL.md` valid dan tidak rusak.
   - [ ] Semua tautan relatif ke `./references/...` atau `./docs/...` berfungsi dengan benar.
   - [ ] Transliterasi Arab-Latin dan ejaan Bahasa Indonesia sudah mematuhi standar FDK UINSA 2024 & EYD V.
   - [ ] Tidak ada berkas dari `_sources/` atau berkas sementara yang ikut masuk ke *staging area*.
4. Kirim **Pull Request** dengan penjelasan singkat mengenai bagian apa yang diperbarui beserta dasar rujukannya di buku panduan FDK.
