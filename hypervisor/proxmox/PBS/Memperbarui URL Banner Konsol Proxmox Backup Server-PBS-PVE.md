
**Kondisi:** IP jaringan PBS sudah berubah menjadi `192.168.200.4`, tetapi URL pada layar login konsol masih menampilkan IP lama. Ini hanya masalah informasi banner, bukan berarti konfigurasi jaringan gagal.

## 1. Cara Utama: Perbarui Hostname Mapping

**Langkah 1 — Periksa file hosts**

```
cat /etc/hosts
```

`cat` digunakan untuk menampilkan isi file.

**Langkah 2 — Edit file hosts**

```
nano /etc/hosts
```

Cari mapping yang masih menggunakan IP lama, lalu ubah menjadi:

```
192.168.200.4 pbs
```

Pertahankan nama hostname yang digunakan, misalnya `pbs` atau `pbs.local`.

**Langkah 3 — Perbarui banner**

```
systemctl restart proxmox-backup-banner.service
```

Perintah ini menjalankan ulang layanan pembuat banner agar `/etc/issue` diperbarui berdasarkan hostname mapping.

**Langkah 4 — Verifikasi**

```
cat /etc/issue
```

Pastikan URL sudah menampilkan:

```
https://192.168.200.4:8007/
```

## 2. Cheat Sheet: Cara Lebih Cepat

Apabila hanya ingin mengganti IP yang tertulis pada banner, gunakan satu perintah:

```
sed -i 's/192\.168\.200\.62/192.168.200.4/g' /etc/issue
```

**Penjelasan syntax:**

| Syntax                    | Fungsi                                 |
| ------------------------- | -------------------------------------- |
| `sed`                     | Mengolah atau mengganti teks           |
| `-i`                      | Mengubah file secara langsung          |
| `s/teks_lama/teks_baru/g` | Mengganti semua teks yang cocok        |
| `\.`                      | Membaca titik sebagai karakter literal |

Verifikasi hasil:

```
cat /etc/issue
```

## 3. Perbandingan Metode

| Metode                              | Cara kerja                                             | Keterangan                                                 |
| ----------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------- |
| Edit `/etc/hosts` + restart service | Memperbaiki sumber hostname, lalu membuat ulang banner | **Direkomendasikan**                                       |
| `sed -i` pada `/etc/issue`          | Mengganti teks URL secara langsung                     | Lebih cepat, tetapi bisa tertimpa saat banner dibuat ulang |

**Catatan:** Kedua metode hanya memperbarui informasi banner. Tidak ada perubahan pada konfigurasi IP jaringan PBS.

Mekanisme banner PBS memang mengambil alamat dari hasil resolusi hostname dan menuliskannya ke `/etc/issue`.
