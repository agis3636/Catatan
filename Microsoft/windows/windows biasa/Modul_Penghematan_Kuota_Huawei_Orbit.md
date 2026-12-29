# MODUL – PENGHEMATAN KUOTA INTERNET MODEM HUAWEI ORBIT

## 1. Tujuan
Membatasi penggunaan kuota internet pada perangkat yang terhubung ke modem Orbit agar tidak cepat habis akibat Windows Update, update aplikasi, dan aktivitas otomatis lainnya.

## 2. Windows 11

### A. Aktifkan Metered Connection
1. Buka **Settings**.
2. Pilih **Network & Internet → Wi-Fi**.
3. Klik Wi-Fi Orbit yang sedang terhubung.
4. Aktifkan **Metered connection: ON**.

**Fungsi:** Membatasi aktivitas penggunaan data otomatis oleh Windows.

### B. Jeda Windows Update
1. Buka **Settings → Windows Update**.
2. Klik **Pause updates → Pick a date**.
3. Pilih tanggal akhir jeda, misalnya **2 Januari 2027**.

**Fungsi:** Menunda Windows Update sampai tanggal yang dipilih. Setelah masa jeda selesai, update dapat berjalan kembali.

### C. Delivery Optimization
1. Buka **Settings → Windows Update**.
2. Pilih **Advanced options**.
3. Buka **Delivery Optimization**.
4. Atur **Allow downloads from other PCs** menjadi **OFF**.

**Fungsi:** Menghentikan pertukaran file update antar-PC.

**Catatan:** Pengaturan ini bukan untuk menghentikan download Windows Update dari server Microsoft. Pada jaringan dengan banyak PC, berbagi update melalui jaringan lokal justru dapat menghemat kuota internet.

### D. Active Hours
1. Buka **Settings → Windows Update → Advanced options**.
2. Pilih **Active hours**.
3. Biarkan **Automatically** atau atur jam penggunaan komputer.

**Fungsi:** Mencegah restart otomatis untuk proses update selama jam aktif. Bukan pengaturan penghemat kuota.

## 3. HP Android

### A. Matikan Update Otomatis Play Store
1. Buka **Google Play Store**.
2. Tekan foto profil kanan atas.
3. Pilih **Settings**.
4. Buka **Network preferences**.
5. Pilih **Auto-update apps**.
6. Pilih **Don't auto-update apps**.

**Fungsi:** Mencegah aplikasi Android diperbarui secara otomatis melalui Play Store.

**Catatan:** Jika HP memiliki toko aplikasi bawaan seperti Galaxy Store atau GetApps, matikan update otomatis di sana juga.

### B. Data Saver
1. Buka **Settings** HP.
2. Cari menu **Data Saver** atau **Penghemat Data**.
3. Aktifkan jika tersedia.

**Catatan:** Data Saver umumnya membatasi penggunaan data seluler, bukan Wi-Fi Orbit. Jadi pengaturan ini bukan prioritas untuk menghemat kuota Wi-Fi.

## 4. iPhone

### Aktifkan Low Data Mode
1. Buka **Settings**.
2. Pilih **Wi-Fi**.
3. Tekan ikon **(i)** pada jaringan Orbit.
4. Aktifkan **Low Data Mode**.

**Fungsi:** Mengurangi aktivitas data latar belakang dan penggunaan data otomatis.

## 5. Checklist Konfigurasi

| Perangkat | Pengaturan | Status |
|---|---|---|
| Windows 11 | Metered Connection | ON |
| Windows 11 | Pause Updates | ON |
| Windows 11 | Delivery Optimization | OFF (opsional) |
| Android | Play Store Auto-update | OFF |
| Android | Data Saver | ON (opsional) |
| iPhone | Low Data Mode | ON |

## 6. Catatan Penting
- Pengaturan ini mengurangi penggunaan kuota, tetapi tidak menjamin seluruh aktivitas internet berhenti.
- Sinkronisasi OneDrive, Google Drive, backup foto, dan download lainnya juga perlu diperhatikan.
- Lakukan update Windows dan aplikasi ketika tersedia jaringan internet dengan kuota yang cukup.
- Setelah masa penghematan selesai, periksa kembali pengaturan update agar perangkat tetap mendapatkan pembaruan keamanan.
