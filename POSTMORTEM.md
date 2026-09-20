# Blameless Postmortem - Insiden Kegagalan Deployment Manual

## Ringkasan Insiden
Serah-terima aplikasi dari peran Development ke peran Operations dilakukan manual lewat dokumen HANDOVER.md. Peran Operations tidak berhasil menjalankan aplikasi, dan percobaan dinyatakan gagal setelah 4 menit.

## Kronologi (timeline)
| Waktu | Kejadian |
|---|---|
| 2:54 | Operations menerima folder serah-terima dan mengekstraknya |
| Setelahnya | Operations memeriksa isi folder dan membaca HANDOVER.md, informasi dependensi tidak ditemukan |
| Setelahnya | Operations mencoba langsung menjalankan aplikasi, gagal: ModuleNotFoundError: No module named 'flask' (direproduksi ulang dari paket yang sama) |
| 2:58 | Percobaan dinyatakan gagal |

## Dampak (waktu terbuang, jumlah kegagalan)
- Lead Time manual: 4 menit, berakhir gagal
- Jumlah kegagalan: 1
- Pertanyaan yang seharusnya diajukan ke Development tetapi tidak diizinkan: 1, yaitu dependensi apa yang harus dipasang untuk menjalankan aplikasi

## Akar Masalah pada SISTEM (bukan pada orang)
1. Tidak ada format serah-terima baku yang mewajibkan prasyarat dan versi dependensi.
2. Berkas dependensi tidak ikut terkirim dan tidak ada pemeriksaan kelengkapan paket.
3. Tidak ada verifikasi otomatis di lingkungan penerima.
4. Komunikasi hanya satu arah lewat dokumen, tanpa jalur klarifikasi cepat.

## Tindakan Perbaikan (action items) + penanggung jawab peran
| No | Tindakan | Penanggung jawab (peran) |
|---|---|---|
| 1 | Menyediakan setup.sh yang menyiapkan lingkungan dan health check | Development |
| 2 | Menetapkan template serah-terima wajib | Development dan Operations |
| 3 | Menjalankan smoke test otomatis sebelum serah-terima selesai | Operations |
| 4 | Mengunci versi dependensi dan memeriksa kelengkapan paket | Development |

## Pelajaran yang Diambil
- Kegagalan berasal dari desain proses kerja, bukan kelalaian individu.
- Setelah otomasi, Lead Time turun dari 4 menit (berakhir gagal) menjadi 39 detik (berhasil), kegagalan dari 1 menjadi 0, dan kebutuhan bertanya ke Development dari 1 pertanyaan menjadi 0.
- Skrip dengan set -euo pipefail berhenti di langkah [3/5] dengan exit code 1 saat requirements.txt hilang, sehingga kegagalan terdeteksi cepat dan jelas.
- Skrip bersifat idempotent: tiga kali run berturut-turut semuanya berhasil.
