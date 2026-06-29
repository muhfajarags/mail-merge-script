# Mail Merge Script

Google Apps Script untuk kirim email massal (mail merge) via Gmail tanpa perlu add-on pihak ketiga.

Fitur:
- Generate template sheet dengan kolom yang dibutuhkan
- Kirim email personalized dari draft Gmail

## Cara Penggunaan

1. Buka spreadsheet di Google Sheets
2. **Extensions → Apps Script**, salin `Code.gs` ke project
3. Refresh spreadsheet, akan muncul menu **Mail Merge**
4. Klik **Mail Merge → Generate Template** untuk membuat sheet template
5. Isi data di kolom `First name`, `Last name`, `Recipient`, dan kolom lain sesuai kebutuhan
6. Buat draft email di Gmail dengan placeholder `{{NamaKolom}}` (contoh: `Hi good morning, {{First name}}`)
7. Klik **Mail Merge → Send Emails**, masukkan subject draft, dan kirim

## Lisensi

- Script asli: Martin Hawksey (Apache 2.0)
- Modifikasi: Muhammad Fajar Agus Saputra
