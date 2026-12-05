# Prompt: Game Ping Dol (X dan O) 3x3

## Prompt awal

> hi claude bikinkan saya game ping dol yaitu X dan O dengan 3x3 dengan warna X merah dan 0 hijau

## Prompt yang sudah diperbaiki

```
Buatkan saya game Ping Dol (Tic-Tac-Toe / X dan O) berbasis web dalam satu file HTML
(HTML + CSS + JavaScript, tanpa instalasi apa pun), dengan ketentuan berikut:

1. Aturan main
   - Papan 3x3, dua pemain bergantian mengisi kotak kosong dengan X atau O.
   - Pemenang adalah yang pertama membuat 3 tanda sejajar (mendatar, menurun, atau diagonal).
   - Jika semua kotak terisi tanpa pemenang, hasilnya seri.

2. Tampilan
   - X berwarna MERAH, O berwarna HIJAU.
   - Tema: coretan spidol di atas kertas buku tulis bergaris (gaya tulisan tangan).
   - Animasi singkat saat X/O digambar, dan garis coret pada 3 kotak yang menang.
   - Tampilkan status di atas papan: giliran siapa, siapa yang menang, atau seri.
   - Responsif: nyaman dimainkan di HP maupun laptop. Mendukung mode terang dan gelap.

3. Mode permainan
   - 2 pemain di satu layar.
   - Lawan komputer (pemain = X, komputer = O) dengan 3 level:
     Gampang (sering asal jalan), Sedang (kadang salah), Susah (tidak bisa dikalahkan).

4. Fitur tambahan
   - Papan skor: jumlah menang X, menang O, dan seri. Skor tetap tersimpan saat halaman dibuka lagi.
   - Tombol "Main lagi", "Batal langkah" (undo), dan "Nol-kan skor".
   - Yang jalan pertama bergantian setiap ronde.
   - Kontrol keyboard: angka 1–9 untuk mengisi kotak, R untuk ronde baru.

5. Suara
   - Buat suara langsung dengan Web Audio API (tanpa file audio).
   - X diklik: bunyi "sret-sret" dua kali seperti coretan silang.
   - O diklik: bunyi "pop" yang naik seperti menggambar lingkaran.
   - Langkah komputer juga berbunyi sesuai tandanya.
   - Hasil ronde: nada naik yang ceria saat pemain menang, nada turun saat
     komputer menang, dan dua bunyi "ding" pendek saat seri.
   - Tombol "Suara: nyala/mati", dan pilihannya tetap tersimpan saat game dibuka lagi.

6. Bahasa
   - Semua teks di dalam game memakai Bahasa Indonesia.

7. Publikasi ke GitHub
   - Simpan game dengan nama ping-dol.html di folder pingdol, bersama file prompt ini.
   - Buat README.md (Bahasa Indonesia) berisi:
     - Link main langsung lewat GitHub Pages.
     - Bagian "Unduh" dengan link Release v1.0
       (https://github.com/<username>/pingdol-v1.0/releases/tag/v1.0) dan cara membuka file-nya.
       Link ini sudah bisa ditulis sebelum release dibuat, karena alamatnya mengikuti nama tag.
     - Cara main, daftar fitur, dan daftar file.
   - Buat index.html yang langsung membuka ping-dol.html, sebagai halaman utama GitHub Pages.
   - Jadikan folder pingdol sebuah repo git dan commit semua file.
   - Buat repo GitHub PUBLIC bernama pingdol-v1.0, lalu push branch main.
   - Nyalakan GitHub Pages dari branch main (folder root), pasang link-nya
     sebagai alamat website repo, dan pastikan halamannya bisa dibuka.
   - Setelah semua file final, beri tag v1.0 pada commit terakhir dan push tag-nya.
   - Buat GitHub Release "Ping Dol v1.0" dari tag v1.0, tandai sebagai Latest:
     - Catatan rilis dalam Bahasa Indonesia: link main langsung, daftar fitur, dan isi repo.
     - Lampirkan file ping-dol.html supaya bisa langsung diunduh.

Setelah selesai, berikan link repo GitHub, link GitHub Pages, dan link Release v1.0,
lalu jelaskan singkat cara memainkannya.
```

## Kenapa prompt ini lebih baik

| Bagian | Prompt awal | Prompt baru |
|---|---|---|
| Format | Tidak disebut | Satu file HTML, langsung bisa dibuka di browser |
| Aturan | Hanya "X dan O 3x3" | Cara menang dan kondisi seri dijelaskan |
| Warna | X merah, "0" hijau (huruf O tertulis angka nol) | X merah, O hijau, ditambah tema visual |
| Mode | Tidak disebut | 2 pemain dan lawan komputer dengan 3 level |
| Fitur | Tidak ada | Skor, undo, main lagi, keyboard |
| Suara | Tidak ada | Bunyi untuk X, O, menang, kalah, seri, dan tombol nyala/mati |
| Perangkat | Tidak disebut | Responsif di HP dan laptop, mode gelap |
| Bahasa | Tidak disebut | Bahasa Indonesia |
| Hasil | Tidak disebut | Nama file, folder, dan penjelasan cara main |
| Publikasi | Tidak disebut | Repo GitHub public, bisa dimainkan online lewat GitHub Pages |
| Rilis | Tidak disebut | Tag v1.0 di commit terakhir dan GitHub Release dengan catatan rilis dan file game |

## Tips menulis prompt game berikutnya

1. **Sebut jenis dan aturan game:** apa tujuannya, kapan menang, kalah, atau seri.
2. **Sebut format hasilnya:** web (HTML), Python, aplikasi HP, dan sebagainya.
3. **Jelaskan tampilan:** warna, tema, animasi, dan ukuran layar.
4. **Daftar fiturnya dengan nomor** supaya tidak ada yang terlewat.
5. **Sebut siapa pemainnya:** sendiri lawan komputer, atau berdua.
6. **Sebut mau dibagikan ke mana:** misalnya repo GitHub public dan GitHub Pages, supaya orang lain bisa langsung main lewat link.
7. **Sebut bahasa yang dipakai di dalam game.**
8. **Sebut nama file dan lokasi penyimpanannya.**
