1. **Konfigurasi Awal**
   - Mengatur identitas pengguna:
     ```bash
     git config --global user.name "Nama Anda"
     git config --global user.email "emailanda@example.com"
     ```

2. **Membuat Repository**
   - Inisialisasi repository baru:
     ```bash
     git init
     ```
   - Kloning repository yang sudah ada:
     ```bash
     git clone url_repository
     ```

3. **Pekerjaan Sehari-hari**
   - Menambahkan file ke staging area:
     ```bash
     git add nama_file
     ```
   - Commit perubahan:
     ```bash
     git commit -m "pesan commit"
     ```
   - Melihat status perubahan:
     ```bash
     git status
     ```
   - Melihat log commit:
     ```bash
     git log
     ```

4. **Branching dan Merging**
   - Membuat branch baru:
     ```bash
     git branch nama_branch
     ```
   - Berpindah ke branch lain:
     ```bash
     git checkout nama_branch
     ```
   - Menggabungkan branch ke branch aktif:
     ```bash
     git merge nama_branch
     ```

5. **Bekerja dengan Remote**
   - Menambahkan remote repository:
     ```bash
     git remote add origin url_remote_repository
     ```
   - Melihat semua remote:
     ```bash
     git remote -v
     ```
   - Push ke remote repository:
     ```bash
     git push origin nama_branch
     ```
   - Pull dari remote repository:
     ```bash
     git pull origin nama_branch
     ```

**GitHub Cheatsheet**

1. **Membuat Repository di GitHub**
   - Pergi ke GitHub.com dan buat repository baru melalui antarmuka web.

2. **Mengelola Isu (Issues)**
   - Buka tab 'Issues' di repository GitHub Anda untuk membuat, mengomentari, dan menutup isu.

3. **Pull Requests**
   - Digunakan untuk menggabungkan perubahan dari branch lain atau fork.
   - Dapat dibuat melalui tab 'Pull requests' di repository GitHub Anda.

4. **GitHub Actions**
   - Otomatisasi workflow dengan menggunakan GitHub Actions melalui file YAML di direktori `.github/workflows`.

5. **GitHub Pages**
   - Publikasikan konten statis dari repository Anda sebagai situs web melalui pengaturan di repository GitHub Anda.

6. **Bekerja dengan Forks**
   - Fork repository untuk membuat salinan independen.
   - Buat perubahan di fork Anda dan ajukan pull request ke repository asli.

7. **Menggunakan Markdown**
   - Gunakan Markdown untuk menulis README, isu, dan komentar. Contoh:
     ```markdown
     # Judul Besar
     ## Subjudul
     - Daftar
     ```

