# Laporan Hasil Praktikum: Final Project Aplikasi Berbasis Container

## Identitas Mahasiswa

- **Nama:** Lingga Kumara
- **NIM:** 2415354054
- **Kelas/Rombel:** 4B TRPL
- **Tanggal Praktikum:** 20 Mei 2026

---

## Teknologi & Tools yang Digunakan

- **Sistem Operasi:** Windows 11
- **Containerization:** Docker & Docker Hub
- **Bahasa Pemrograman / Framework:** Node.js
- **Tools Lain:** VS Code, Git, Thunder Client

---

## Langkah-Langkah Praktikum & Dokumentasi

### Langkah 1: Pengujian Docker Compose, Volume, Network, dan Container

Pada langkah ini, seluruh layanan (services) yang terdiri dari aplikasi backend Node.js dan database MySQL dijalankan secara bersamaan menggunakan Docker Compose. Sistem menggunakan network bridge internal agar antar-container bisa saling terhubung, serta menerapkan Docker Volume untuk menjaga persistensi data MySQL agar tidak hilang. Aplikasi backend juga dilengkapi retry connection logic untuk menunggu database siap.

```bash
docker compose up --build -d
```

**Dokumentasi/Screenshot:**
![Proses Aktivasi Node.js sukses](img/backend port 3000.png)
![Proses Koneksi Database sukses](img/backend connected.png)

---

### Langkah 2: Pengujian Endpoint -> Request dan Response (Browser / Thunder client)

Setelah container dipastikan berjalan tanpa error , pengujian dilakukan untuk memverifikasi fitur REST API CRUD User yang telah dibangun sesuai instruksi modul. Pengujian ini memastikan bahwa endpoint dapat memproses request dan memberikan response JSON dengan benar.

```bash
{
  "name": "Lingga Kumara",
  "email": "2415354054@student.ac.id"
}
```

**Dokumentasi/Screenshot:**
![Proses GET Berhasil](img/Get.png)
![Proses PUT Berhasil](img/put.png)
![Proses DELETE Berhasil](img/delete.png)
![Proses POST Berhasil](img/post.png)

---

### Langkah 3: Pengujian Upload (Push) ke Docker Hub

Langkah selanjutnya adalah melakukan tagging (pemberian label/alias) pada image lokal myapps-backend menjadi format repository resmi Docker Hub, melakukan autentikasi ke Docker Hub via CLI, dan mengunggah (push) image tersebut ke internet agar dapat di-deploy di mana saja.

```bash
docker run -d -p 8080:8080 madedianpp/app-good:v1.0
```

**Dokumentasi/Screenshot:**
![Proses login dengan token Berhasil](img/login sukses.png)
![Proses docker push token Berhasil](img/docker push.png)
![Proses docker tag Berhasil](img/docker tag.png)
![images Berhasil dibuat](img/images sukses.png)

---

### Langkah 4: Pengujian Persistensi Data (Docker Volume)

Untuk membuktikan fungsi data volume bekerja dengan benar, container dimatikan menggunakan perintah down, kemudian dinyalakan kembali. Data yang telah diinput sebelumnya terbukti tetap tersimpan aman di dalam volume fisik host.

```bash
docker compose down
docker compose up -d
```

**Dokumentasi/Screenshot:**
![Proses docker down Berhasil](img/docker down.png)
![Proses docker up Berhasil](img/docker up.png)
![hasil docker up](img/hasil up.png)

## Kesimpulan
Melalui praktikum ini, seluruh target capaian Modul 06 telah berhasil dipenuhi:

1. Multi-Container & Docker Compose: Aplikasi Node.js dan MySQL berhasil berjalan terisolasi namun saling terintegrasi dalam satu deklarasi berkas compose.

2. Docker Network & Volume: Koneksi database stabil menggunakan nama service sebagai host berkat Docker DNS, dan data tetap persisten meskipun container dihancurkan.

3. Optimized Image: Dockerfile menggunakan multi-layer caching (package.json dipisahkan dari penyalinan source code utama) berukuran ringan berbasis Alpine Linux.