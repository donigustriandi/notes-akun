# Kebijakan Privasi — Notes Akun

Terakhir diperbarui: 3 Desember 2026

Notes Akun adalah aplikasi brankas catatan akun pribadi yang bekerja **sepenuhnya offline**.

## Data yang Dikumpulkan

**Tidak ada.** Aplikasi ini:

- Tidak meminta izin akses internet, sehingga secara teknis tidak dapat mengirim data ke mana pun.
- Tidak memiliki server, akun pengguna, analitik, iklan, maupun pelacak pihak ketiga.
- Tidak mengumpulkan, menyimpan di luar perangkat, menjual, atau membagikan data pribadi apa pun.

## Data di Perangkat Anda

Semua catatan yang Anda masukkan (nama layanan, nama pengguna, kata sandi, catatan, dan lampiran) disimpan **hanya di perangkat Anda**, terenkripsi dengan AES-GCM menggunakan kunci yang diturunkan dari PIN yang Anda buat. Pengembang tidak memiliki akses ke PIN maupun isi catatan Anda, dan PIN yang lupa **tidak dapat dipulihkan**.

File cadangan yang Anda buat melalui fitur Ekspor dilindungi kata sandi cadangan pilihan Anda. Keamanan file cadangan tersebut setelah keluar dari aplikasi (misalnya saat Anda menyimpannya di penyimpanan awan) adalah tanggung jawab Anda.

## Izin Aplikasi

Aplikasi hanya meminta izin sidik jari/biometrik (USE_BIOMETRIC) untuk membuka kunci dengan sidik jari. PIN tetap menjadi kunci utama enkripsi data.

## Perubahan

Jika kebijakan ini berubah, versi terbaru akan diterbitkan di halaman ini bersama tanggal pembaruannya.

## Kontak

Pertanyaan mengenai kebijakan ini dapat diajukan melalui halaman Issues pada repositori ini.
