# Portal Digital Kelas Bahasa Melayu MRSMKu

Portal web statik (sedia untuk **GitHub Pages**) yang mengekalkan reka bentuk asal tema hitam & kuning emas bersama modul tambahan **LAPORAN** dan **PENJANA PRH**.

## Senarai Fail
- `index.html` — Fail utama portal (antaramuka, modul AI, Penjana Laporan, Penjana PRH, cetakan & eksport `.doc`).
- `.nojekyll` — Memastikan GitHub Pages memaparkan laman terus tanpa pemprosesan Jekyll.
- `README.md` — Panduan konfigurasi dan penerbitan ke GitHub Pages.

## 1. Kemas Kini Pautan Google Drive
Buka `index.html` dan gantikan 5 pemegang tempat (*placeholder*) berikut dengan pautan folder/fail Google Drive sebenar anda:
1. `PAUTAN_GOOGLE_DRIVE_BAHAN_LATIHAN_DI_SINI`
2. `PAUTAN_GOOGLE_DRIVE_TIP_TIP_TEKNIK_DI_SINI`
3. `PAUTAN_GOOGLE_DRIVE_PRESTASIKU_DI_SINI`
4. `PAUTAN_GOOGLE_DRIVE_ANALISIS_DI_SINI`
5. `PAUTAN_GOOGLE_DRIVE_INTERVENSI_DI_SINI`

## 2. Terbitkan ke GitHub Pages
1. Cipta repositori baharu di GitHub (contoh: `portal-bm-mrsmku`).
2. Muat naik `index.html`, `.nojekyll`, dan `README.md` ke cabang `main`.
3. Pergi ke **Settings** > **Pages** di repositori GitHub anda.
4. Di bawah **Build and deployment**, pilih **Deploy from a branch** → **Branch: `main`** / **`/(root)`** → klik **Save**.
5. Tunggu 1–2 minit untuk pautan portal anda aktif (`https://<nama-pengguna>.github.io/portal-bm-mrsmku/`).

## 3. Penggunaan Fungsi AI di GitHub Pages
- Semasa dijalankan di **Gemini Canvas**, `apiKey` diuruskan secara automatik oleh persekitaran Canvas.
- Apabila dihoskan di **GitHub Pages**, anda boleh klik butang **⚙️ API** di dalam mana-mana modal AI (`CHATBOT BAHASAKu`, `BETUL KE SALAH?`, `LAPORAN`, `PENJANA PRH`) dan masukkan Kunci API Gemini anda. Kunci tersebut disimpan dalam pelayar (`localStorage`) dan **tidak** didedahkan dalam kod repositori awam GitHub.
- Modul **LAPORAN** dan **PENJANA PRH** juga menyokong butang **Templat Pantas**, simpanan rekod setempat, salinan teks, muat turun Word (`.doc`), dan cetakan/PDF walaupun tanpa kunci API.
