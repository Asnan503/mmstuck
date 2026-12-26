# Monitoring Backlog Facility (database Google Sheets)

## A. Apps Script (di spreadsheet database)
1. Buka spreadsheet > Extensions > Apps Script. Ganti isi Code.gs dengan file Code.gs ini, lalu simpan.
2. Project Settings > Script Properties > tambah `API_TOKEN`, isi kata sandi yang panjang.
3. Deploy > New deployment > Web app. Execute as: Me. Who has access: Anyone.
4. Salin URL yang berakhiran /exec.

## B. GitHub Pages
1. Tempel URL itu di config.js.
2. Unggah index.html, config.js, api.js, material.css (hapus backend.js lama bila ada).
3. Settings > Pages > Deploy from a branch > main / (root).

## Catatan
- Jangan menulis kata sandi di file mana pun di GitHub.
- Daftar Inner DC tetap di sheet "List Station" kolom A.
- Setelah mengubah Code.gs: Deploy > Manage deployments > Edit > Version: New version.
