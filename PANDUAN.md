# MirenzaLabs Web v1 — Panduan Pakai

MirenzaLabs Web adalah renderer **HTML → video transparan** yang berjalan sepenuhnya di browser. Tidak ada Node.js, launcher, server render, install, atau unggahan ke server. Frame digambar di browser, lalu di-encode dengan ffmpeg.wasm yang dibundel lokal di paket ini.

## Cara membuka

### Pilihan terbaik: GitHub Pages / hosting statis

1. Unggah seluruh isi folder ini ke repository GitHub.
2. Aktifkan **Settings → Pages** pada repository tersebut.
3. Buka alamat GitHub Pages-nya, misalnya `https://username.github.io/nama-repo/`.
4. Tunggu indikator ffmpeg berubah menjadi **Siap**.
5. Pilih file HTML sendiri atau pilih salah satu file contoh bawaan.
6. Atur codec, FPS, durasi, dan resolusi.
7. Klik **RENDER**.
8. Unduh MOV transparan dan MP4 preview dari panel hasil.

Semua referensi aset di halaman ini memakai path relatif, jadi aman dibuka dari subpath project site seperti `/nama-repo/`. Jangan mengubah referensi menjadi path absolut berawalan `/`, karena itu akan menunjuk ke root domain dan bisa gagal di GitHub Pages project site.

Paket ini memakai core ffmpeg **single-thread**, sehingga tidak membutuhkan header COOP/COEP yang tidak disediakan GitHub Pages.

### Pilihan lokal: server statis sederhana

Dari folder ini, jalankan salah satu perintah berikut lalu buka alamat yang ditampilkan:

```bash
npx serve .
```

atau:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000/`.

### Tentang membuka langsung dengan file://

Membuka `index.html` langsung sebagai `file://` tidak disarankan. Sebagian browser memblokir pemuatan WebAssembly, blob iframe, atau fetch file contoh dari file lokal. Jika ffmpeg gagal dimuat lewat `file://`, gunakan GitHub Pages, hosting statis lain, atau server lokal di atas.

## File animasi yang didukung

v1 mendukung satu file HTML mandiri yang deterministik dan menyediakan kontrak berikut:

```js
window.__SPEC = {
  width: 3840,
  height: 2160,
  fps: 30,
  duration: 2,
  totalFrames: 60, // "frames" juga diterima
  alpha: true
};

window.__drawFrame = function (frameIndex) {
  // Gambar tepat satu frame ke canvas.
};
```

Syarat penting:

- Canvas sebaiknya memakai `id="cv"`. Jika tidak ada, MirenzaLabs memakai canvas pertama di halaman.
- Canvas harus dibuat dengan alpha, misalnya `canvas.getContext('2d', { alpha: true })`.
- Jangan mengecat background full-frame jika ingin transparansi asli.
- `__drawFrame(frameIndex)` harus menghasilkan gambar yang sama setiap kali dipanggil dengan nomor frame yang sama.
- Animasi yang hanya mengandalkan waktu nyata, `requestAnimationFrame`, atau angka acak tanpa seed tetap tidak dijamin cocok untuk renderer ini.
- File HTML mandiri paling aman. Aset eksternal dari file atau internet belum dijamin.

Empat contoh yang mengikuti kontrak ini tersedia di folder `contoh/` dan dari menu contoh di halaman utama.

## Pilihan output

### Codec

- **QuickTime Animation (RLE / qtrle)** — lossless, pixel format `argb`, biasanya lebih kecil untuk animasi flat dan sparse.
- **ProRes 4444** — memakai `prores_ks`, profile 4444, pixel format `yuva444p12le`, umum untuk workflow editor dan stock.

### FPS dan durasi

FPS output dapat dipilih 24, 25, 30, atau 60. MirenzaLabs mengambil ulang frame sumber mengikuti FPS output. Durasi boleh diperpendek dari durasi asli file, tetapi v1 tidak memperpanjang durasi sumber.

### Resolusi

Resolusi dibuat bertangga dan **4K adalah batas maksimal**, bukan satu-satunya pilihan:

- **FHD 1080p** — 1920×1080 untuk sumber 16:9
- **2K 1440p** — 2560×1440 untuk sumber 16:9
- **4K (Asli)** — resolusi asli file, misalnya 3840×2160 untuk sumber 4K

Tidak ada upscale. Jika file sumber lebih kecil dari 4K, pilihan teratas adalah resolusi asli file tersebut dan menjadi batas maksimalnya.

### MP4 preview

Jika dicentang, MirenzaLabs membuat MP4 H.264 tambahan. Animasi ditempel di atas latar hitam dan diperkecil ke lebar 1280 piksel. File ini untuk menonton hasil di HP dan komputer.

## Batasan jujur

- **Encode 4K di browser berat dan bisa lambat.** Kecepatan tergantung CPU, RAM, browser, ukuran canvas, jumlah frame, dan codec. ProRes 4444 sangat berat.
- Semua frame PNG dan hasil encode sementara disimpan di memori WebAssembly/browser. Animasi panjang atau 4K dapat memakai RAM besar dan berisiko gagal di perangkat lemah.
- Jangan menutup atau me-refresh tab selama render.
- **MOV transparan adalah file produksi**, bukan format tontonan universal. QuickTime Animation/RLE tidak dapat diputar di banyak pemutar bawaan Mac/iPhone modern, dan ProRes ditujukan untuk editor. Gunakan MP4 preview untuk menonton.
- Ukuran MOV sangat tergantung isi animasi. Elemen sparse/flat bisa jauh lebih kecil daripada animasi padat full-frame.
- Penerimaan codec oleh Adobe Stock, Shutterstock, atau agensi lain mengikuti spesifikasi resmi masing-masing agensi. Periksa kembali sebelum upload.
- Core ffmpeg.wasm single-thread lebih lambat daripada ffmpeg native, tetapi dipilih agar dapat berjalan di GitHub Pages tanpa header COOP/COEP.

## Isi paket

```text
index.html
PANDUAN.md
.nojekyll
vendor/
  ffmpeg-0.11/
    ffmpeg.min.js
  ffmpeg-core-st-0.11/
    ffmpeg-core.js
    ffmpeg-core.wasm
    ffmpeg-core.worker.js
contoh/
  brush-swoosh-transparent-4k.html
  smoke-transition-transparent-4k.html
  speed-streaks-transparent-4k.html
  starburst-flash-transparent-4k.html
```

File `ffmpeg-core.worker.js` pada paket single-thread adalah placeholder kecil yang dicari loader ffmpeg.wasm 0.11; proses encode tetap berjalan single-thread di thread utama/worker internal core sesuai implementasi library, tanpa kebutuhan SharedArrayBuffer/COOP/COEP.
