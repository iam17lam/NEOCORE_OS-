# Cara Membangun (Build) NEOCORE.OS

Karena file konfigurasi dibuat di Windows, Anda harus memindahkan seluruh direktori ini ke **lingkungan Linux** (Debian/Ubuntu/Kali) untuk menghasilkan file ISO yang sebenarnya.

## Prasyarat
- Sistem Linux (Disarankan Debian 12 "Bookworm")
- Akses Root (sudo)
- Ruang penyimpanan kosong sekitar 20GB
- Koneksi internet yang stabil

## Langkah 1: Install Alat Build
Di mesin Linux Anda, install `live-build`:

```bash
sudo apt update
sudo apt install live-build debootstrap squashfs-tools
```

## Langkah 2: Persiapkan Direktori
Salin folder `Kernel.os` ke mesin Linux Anda.
Buka terminal di dalam folder tersebut:

```bash
cd Kernel.os
chmod +x auto/config
chmod +x config/hooks/live/*.chroot
```

## Langkah 3: Mulai Proses Build
Bersihkan build sebelumnya (jika ada) dan mulai prosesnya. Ini memakan waktu 30-60 menit tergantung kecepatan internet.

```bash
sudo lb clean
sudo lb config
sudo lb build
```

## Langkah 4: Ambil File ISO
Setelah selesai, Anda akan menemukan file bernama `live-image-amd64.hybrid.iso` di direktori ini.
- Flash file ini ke USB menggunakan Rufus/Etcher.
- Atau coba di VirtualBox/VMware.

## Pemecahan Masalah (Troubleshooting)
Jika proses build gagal:
1. Cek file `build.log`.
2. Jalankan `sudo lb clean` sebelum mencoba lagi.
3. Pastikan ruang disk cukup.

---

# Panduan Pengguna Proxmox (Rekomendasi)
Karena Anda memiliki server Proxmox, cara terbersih untuk mem-build ini adalah menggunakan **LXC Container Debian**.

1.  **Buat Container (CT)**:
    - Template: `debian-12-standard`
    - Cores: 2+ (Lebih banyak lebih cepat)
    - RAM: 2GB+
    - Disk: 20GB+ (Penting!)
    - Unprivileged: No (Hilangkan centang ini jika memungkinkan, atau aktifkan FUSE/Nesting jika Unprivileged) -> *Rekomendasi: Privileged agar mounting loopback lebih mudah.*

2.  **Aktifkan Fitur (Options -> Features)**:
    - [x] **Nesting** (WAJIB)
    - [x] **FUSE** (WAJIB)

3.  **Setup Lingkungan di dalam CT**:
    Akses Console/Shell dari container dan jalankan:
    ```bash
    apt update && apt install git live-build debootstrap squashfs-tools -y
    ```

4.  **Transfer File**:
    Gunakan `scp` atau `FileZilla` untuk mengupload folder `Kernel.os` ini ke direktori `/root/` di dalam container.

5.  **Build**:
    ```bash
    cd Kernel.os
    lb clean
    lb config
    lb build
    ```
    
6.  **Download ISO**:
    Setelah selesai, download file `.iso` dari container ke PC Anda menggunakan FileZilla/SCP.
