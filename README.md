# GeoKit.id — JPEG to KML, KMZ & Google My Maps Converter

Aplikasi web berbasis browser (*100% client-side*) untuk mengekstrak metadata EXIF GPS dari foto JPEG/JPG atau arsip ZIP, meninjau & mengoreksi posisi titik di peta satelit, menghitung koordinat UTM (WGS 84) secara otomatis, lalu mengekspornya ke:

- **Google My Maps** (`.kml` bersih / `.csv` lengkap + UTM)
- **Google Earth Pro** (`.kmz` dengan thumbnail foto terkompresi)
- **QGIS / ArcGIS / Leaflet** (`.geojson`)

Seluruh proses berjalan lokal di memori browser tanpa mengunggah foto ke server.

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub (mis. `geokit-id`).
2. Unggah seluruh isi folder ini ke branch `main`.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch** → branch `main`, folder `/ (root)`, lalu klik **Save**.

## Checklist Sebelum Rilis Publik

- [ ] Ganti URL pada `<link rel="canonical">` di `index.html`.
- [ ] Perbarui teks informasi kontak di `#contactModal` pada `index.html`.
- [ ] Ganti URL di `robots.txt` dan `sitemap.xml` sesuai domain asli atau URL GitHub Pages Anda.
- [ ] (Opsional) Sambungkan custom domain (mis. `geokit.id`) atau deploy melalui Cloudflare Pages jika ingin menjaga repository tetap **Private**.
