# **Integrasi Proxmox VE dengan Proxmox Backup Server Menggunakan API Token**

## 1. Tujuan

Menghubungkan Proxmox VE (PVE) ke Proxmox Backup Server (PBS) menggunakan API Token.

API Token digunakan agar PVE dapat terhubung ke PBS tanpa memasukkan kode TOTP/2FA setiap kali melakukan autentikasi.

**Kenapa menggunakan API Token?**

PVE melakukan koneksi otomatis ke PBS untuk menjalankan backup. Koneksi otomatis seperti ini tidak menggunakan proses login interaktif untuk memasukkan kode TOTP. Karena itu, API Token digunakan sebagai identitas autentikasi.

## 2. Membuat API Token di PBS

Login ke web interface PBS:

`https://192.168.200.105:8007`

Buka menu:

**Configuration → Access Control → API Token → Add**

Isi seperti berikut:

| Field      | Nilai       |
| ---------- | ----------- |
| User       | `root@pam`  |
| Token Name | `token-pve` |
| Expire     | Never       |
| Enabled    | Centang     |
| Comment    | PVE Backup  |

Klik **Add**.

Setelah berhasil, PBS menampilkan dua informasi:

**Token ID**

```
root@pam!token-pve
```

**Secret**

```
Secret yang dibuat otomatis oleh PBS
```

Salin dan simpan Secret tersebut. Secret hanya ditampilkan satu kali saat token dibuat.

## 3. Memberikan Permission pada API Token

API Token yang baru dibuat belum memiliki izin untuk mengakses datastore. Permission harus diberikan secara manual.

Buka datastore PBS:

**Datastore → synology → Permissions → Add → API Token Permission**

Isi seperti berikut:

| Field     | Nilai                 |
| --------- | --------------------- |
| Path      | `/datastore/synology` |
| API Token | `root@pam!token-pve`  |
| Role      | `DatastoreBackup`     |
| Propagate | Centang               |

Klik **Add**.

**Penjelasan permission:**

- `Path`: menentukan datastore yang boleh diakses token.
- `API Token`: memilih token yang akan diberi izin.
- `DatastoreBackup`: mengizinkan pembuatan dan pemulihan backup milik token tersebut.
- `Propagate`: menerapkan izin ke subpath di bawahnya.

Untuk kebutuhan backup biasa, gunakan `DatastoreBackup`. Role `DatastoreAdmin` lebih luas karena memberikan hak pengelolaan datastore.

## 4. Menghubungkan PBS ke PVE

Login ke web interface PVE.

Buka:

**Datacenter → Storage → Add → Proxmox Backup Server**

Apabila storage `kePBS` sudah dibuat, pilih storage tersebut lalu klik **Edit**. Tidak perlu membuat storage duplikat.

Isi konfigurasi:

| Field       | Nilai                |
| ----------- | -------------------- |
| ID          | `kePBS`              |
| Server      | `192.168.200.105`    |
| Username    | `root@pam!token-pve` |
| Password    | Tempel Token Secret  |
| Datastore   | `synology`           |
| Fingerprint | Fingerprint PBS      |

**Perhatikan bagian Username dan Password:**

- Username menggunakan **Token ID lengkap**, bukan hanya `root@pam`.
- Password menggunakan **Token Secret**, bukan password login root PBS.

Klik **Add** atau **OK** untuk menyimpan perubahan.

## 5. Verifikasi Koneksi

Buka Shell pada PVE, kemudian jalankan:

```
pvesm status --storage kePBS
```

Jika status menunjukkan `active`, koneksi PVE ke PBS sudah berhasil.

Lakukan pengujian dengan menjalankan backup salah satu VM atau CT ke storage `kePBS`.

## 6. Ringkasan Perbedaan Kredensial

| Jenis        | Contoh               | Digunakan untuk           |
| ------------ | -------------------- | ------------------------- |
| User PBS     | `root@pam`           | Akun pengguna PBS         |
| Token ID     | `root@pam!token-pve` | Username di PVE           |
| Token Secret | Kode acak dari PBS   | Password di PVE           |
| Datastore    | `synology`           | Lokasi penyimpanan backup |

**Catatan keamanan:** Simpan Token Secret dengan aman dan jangan membagikannya. Jika token bocor, token tersebut dapat dihapus dan diganti tanpa harus mengganti password root PBS.

## **Referensi gambar antarmuka**

**Gambar 1 — Menu API Token di PBS**

![Halaman Access Control dan tab API Token PBS](https://images.openai.com/static-rsc-4/E-hG0lbs9POcTGw9s6LWIGCiK_32Atp7tUBRVQXLTK5d8Sv7FdTQFvV6q5A2WVzlnvGzZcwzh9go4uzNG4-3XcYWbVQImlnh4f8JIBu_7QSqQCoD7RIhRAkHDVTo7r2P5ACuby2sV9c4tz39E1QlEYnzLgEIB4Q1Pgm1J9ltEz4?purpose=inline)

**Gambar 2 — Memilih API Token Permission**

![Menu Add pada halaman Permissions PBS](https://images.openai.com/static-rsc-4/t0ERUUx3H_K8LEwy3oVsRltOYPNG4bZyGyGbgooRKd_cZKicK1qZrldauyo9znfLlByN0VyondtvA096ei77F6IEk47ujmB5vI4AOPPsc1WOescYXp8YP62NojXPS5dNFpY0iWAtcYpUdsFwpqFfOur6zN8RdNb1_pq2GKT-iaA?purpose=inline)

**Gambar 3 — Contoh pengisian API Token Permission**

![Dialog pengaturan API Token Permission PBS](https://images.openai.com/static-rsc-4/3W8ErK9FnCdQRUB30sj1S2vXi9t2TyPbk3S-TxA_Vx6hu3uhCqAliKdechJ7h5Sohdw-L80zQOIElPD5lmr_gWBVRLVUPyRa-TGxzo0clshw8nTBixJBJfkSIJATS6206ArFVDCwajNdptTKIVZEkZ68RWUDtzXsIiv_rJuUFlg?purpose=inline)

**Gambar 4 — Form koneksi PBS pada PVE**

![Form Add Proxmox Backup Server pada PVE](https://images.openai.com/static-rsc-4/gQP4mQ63gFFSBDC505DeuqzJWncGrw0C-my0gnkUNg-7MbXKPPeCOaIVdpmHA6HwmrmRLHHffBaEa3UHuhxfqwuKsUiwSfFGwFH3lpa-jmuqsSjy8j_u0Slz19oSOvwMCQRQSVB0OKKTGwQ53jxn2R-lrGEFyKacrq1KIXuGcos?purpose=inline)

Catatan: untuk lab ini, gunakan `DatastoreBackup` agar token hanya memiliki hak backup dan restore backup miliknya. Jangan gunakan `DatastoreAdmin` tanpa kebutuhan khusus.
