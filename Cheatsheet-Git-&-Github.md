### Cheatsheet Git dan GitHub

#### Konfigurasi Awal
- **Mengatur Identitas Pengguna**
  ```
  git config --global user.name "Nama Anda"
  git config --global user.email "emailanda@example.com"
  ```

#### Membuat dan Mengelola Repositori
- **Membuat Repositori Baru**
  ```
  git init
  ```
- **Kloning Repositori**
  ```
  git clone <url-repositori>
  ```

#### Perubahan dan Commit
- **Menambahkan Perubahan ke Staging Area**
  ```
  git add <nama-file>
  git add .
  ```
- **Melakukan Commit Perubahan**
  ```
  git commit -m "pesan commit"
  ```

#### Bekerja dengan Branch
- **Membuat Branch Baru**
  ```
  git branch <nama-branch>
  ```
- **Berpindah ke Branch Lain**
  ```
  git checkout <nama-branch>
  ```

#### Menggabungkan Perubahan
- **Merge Branch**
  ```
  git merge <nama-branch>
  ```

#### Memperbarui dan Menarik Perubahan
- **Menarik Perubahan dari Remote Repository**
  ```
  git pull
  ```
- **Memperbarui Remote Repository dengan Lokal**
  ```
  git push
  ```

#### Lainnya
- **Melihat Status Repositori**
  ```
  git status
  ```
- **Melihat Riwayat Commit**
  ```
  git log
  ``` 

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

#### Menangani Perubahan
- **Melihat Perubahan yang Belum Ditambahkan**
  ```
  git diff
  ```
- **Melihat Perubahan yang Sudah Ditambahkan tapi Belum Di-commit**
  ```
  git diff --staged
  ```

#### Memperbaiki Kesalahan
- **Membatalkan Perubahan yang Belum Ditambahkan**
  ```
  git checkout -- <nama-file>
  ```
- **Membatalkan Perubahan yang Sudah Ditambahkan**
  ```
  git reset <nama-file>
  ```

#### Bekerja dengan Remote Repository
- **Menambahkan Remote Repository**
  ```
  git remote add <nama-remote> <url-remote>
  ```
- **Melihat Daftar Remote**
  ```
  git remote -v
  ```

#### Branching dan Merging Lanjutan
- **Rebase Branch**
  ```
  git rebase <nama-branch>
  ```
- **Menghapus Branch**
  ```
  git branch -d <nama-branch>
  ```

#### Tagging
- **Membuat Tag**
  ```
  git tag <nama-tag>
  ```

#### Log Lanjutan
- **Melihat Log dengan Format Tertentu**
  ```
  git log --pretty=oneline
  ```
- **Melihat Log dengan Batas Waktu**
  ```
  git log --since=2.weeks
  ```

### Tips Git dan GitHub

1. **Commit Sering dan Logis**: Lakukan commit kecil dan sering daripada commit besar yang jarang. Hal ini membantu dalam pelacakan perubahan dan memudahkan dalam menangani konflik.

2. **Pesan Commit yang Jelas**: Tuliskan pesan commit yang jelas dan deskriptif sehingga orang lain (atau Anda di masa depan) dapat mengerti perubahan yang dilakukan tanpa harus melihat kode yang diubah.

3. **Gunakan Branching**: Gunakan branching untuk mengelola fitur baru, perbaikan bug, atau percobaan. Ini memastikan bahwa branch utama selalu dalam keadaan stabil.

4. **Review Code sebelum Merge**: Lakukan review terhadap code dan pastikan semua test berjalan dengan baik sebelum melakukan merge ke branch utama.

5. **Pelajari dan Gunakan `.gitignore`**: Gunakan file `.gitignore` untuk mencegah file yang tidak perlu (seperti log, file sistem, file konfigurasi pribadi) masuk ke dalam repositori.

6. **Backup Regular**: Meskipun GitHub adalah tempat penyimpanan yang aman, penting untuk memiliki backup lokal atau di layanan cloud lain untuk menghindari kehilangan data.

7. **Manfaatkan Fitur GitHub**: Gunakan fitur-fitur GitHub seperti pull requests, issues, dan actions untuk memaksimalkan kolaborasi dan otomatisasi dalam proyek Anda.

8. **Tetap Update dengan Best Practices**: Git dan GitHub terus berkembang, jadi penting untuk tetap update dengan best practices dan fitur terbaru.
