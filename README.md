# RunMate

Website informasi dan pendaftaran komunitas lari **RunMate**. Website ini memperkenalkan komunitas, menampilkan program latihan dan agenda fun run, serta menyediakan formulir pendaftaran member maupun peserta event.

Proyek Ujian Akhir Semester Praktikum Desain Web, Program Studi Teknik Informatika, Universitas Pancasila.

## Fitur

- **Halaman single page** dengan navigasi ke bagian Beranda, Tentang, Program, Event & Fun Run, Galeri, Testimoni, Pendaftaran Member, Pendaftaran Event, dan Kontak.
- **Informasi komunitas** yang berisi profil RunMate, keunggulan bergabung, cara bergabung, dan statistik komunitas.
- **Enam program latihan**, yaitu Morning Run Together, Speed & Interval Training, Weekend Long Run, Trail Adventure, RunMate Kids Dash, dan Sunset Run Club.
- **Detail program** yang ditampilkan melalui modal Bootstrap.
- **Tiga agenda event 2027**, yaitu RunMate Fun Run 2027, RunMate Night Glow Run, dan RunMate Trail Fest Sentul.
- **Formulir pendaftaran event** dengan isian yang disesuaikan untuk masing-masing event.
- **Formulir pendaftaran member** baru dengan pilihan kategori dan ukuran jersey.
- **Validasi formulir** menggunakan fitur validasi HTML5 serta notifikasi ketika formulir berhasil dikirim.
- **Galeri kegiatan dan testimoni member** untuk menampilkan dokumentasi serta pengalaman anggota komunitas.
- **Tampilan responsif** dengan navbar yang dapat dibuka dan ditutup pada layar kecil.

## Teknologi

- **HTML5** — menyusun struktur dan konten halaman.
- **CSS3** — mengatur tampilan melalui `css/style.css`.
- **Bootstrap 5.3.3** — membantu tata letak responsif, komponen navigasi, kartu, dan modal. File Bootstrap disimpan secara lokal.
- **JavaScript** — mengatur interaksi modal, navigasi pada layar kecil, validasi dan notifikasi formulir.
- **Google Fonts** — menggunakan Poppins dan Inter melalui CDN.

## Struktur Folder

```text
RunMate/
├── index.html
├── README.md
├── css/
│   ├── bootstrap.min.css
│   └── style.css
├── js/
│   └── bootstrap.bundle.min.js
├── images/
│   ├── favicon.png
│   ├── logo-runmate.png
│   ├── hero.jpg
│   ├── about.jpg
│   └── ... (gambar program dan galeri)
├── WireFrame/
│   └── ... (rancangan wireframe halaman)
└── Mockup/
    ├── Mockup.png
    ├── Detail — ... (mockup detail program dan event)
    └── Galeri — ... (mockup galeri)
```

## Cara Menjalankan

1. Unduh atau ekstrak file ZIP proyek RunMate.
2. Buka folder utama proyek.
3. Jalankan file `index.html` menggunakan browser.
4. Alternatifnya, buka folder proyek melalui Visual Studio Code dan jalankan `index.html` menggunakan ekstensi **Live Server**.

Tidak diperlukan instalasi framework atau database. Bootstrap sudah tersedia di dalam folder proyek. Koneksi internet diperlukan untuk memuat Google Fonts dari CDN.

## Desain

### Wireframe

Wireframe digunakan sebagai rancangan awal untuk menentukan susunan konten dan tata letak setiap bagian website sebelum diberi warna dan komponen visual.

**Wireframe Beranda**

![Wireframe Beranda](WireFrame/01%20%E2%80%94%20Wireframe%20%C2%B7%20Beranda.png)

Wireframe halaman lainnya:
- ![Tentang](WireFrame/02%20%E2%80%94%20Wireframe%20%C2%B7%20Tentang.png)
- ![Program](WireFrame/03%20%E2%80%94%20Wireframe%20%C2%B7%20Program.png)
- ![Event](WireFrame/04%20%E2%80%94%20Wireframe%20%C2%B7%20Event.png)
- ![Pendaftaran Event](WireFrame/05%20%E2%80%94%20Wireframe%20%C2%B7%20Pendaftaran%20event.png)
- ![Galeri](WireFrame/06%20%E2%80%94%20Wireframe%20%C2%B7%20Galeri.png)
- ![Testimoni](WireFrame/07%20%E2%80%94%20Wireframe%20%C2%B7%20Testimoni.png)
- ![Pendaftaran Member](WireFrame/08%20%E2%80%94%20Wireframe%20%C2%B7%20Pendaftaran%20member.png)
- ![Kontak](WireFrame/09%20%E2%80%94%20Wireframe%20%C2%B7%20Kontak.png)

### Tampilan Responsif

Website menggunakan sistem grid Bootstrap agar susunan konten dapat menyesuaikan ukuran layar. Navigasi utama berubah menjadi menu toggle pada layar kecil, sedangkan kartu program, event, dan bagian informasi menyesuaikan lebar perangkat.

### Palet Warna

| Nama | Kode Warna | Fungsi |
|---|---|---|
| Navy | `#1B2E5A` | Warna utama, navbar, dan elemen identitas |
| Navy Dark | `#12203F` | Latar gelap dan aksen navy |
| Orange | `#F59B1E` | Tombol, aksen, dan elemen penekanan |
| Orange Dark | `#D9860F` | Aksen dan teks berwarna oranye |
| Cream | `#FFF6E9` | Latar lembut untuk label dan aksen |
| Ink | `#24304E` | Warna teks utama |
| Muted | `#5E6B87` | Teks pendukung |
| Surface | `#F5F7FB` | Latar bagian dengan warna lembut |

## Mockup

Mockup berikut menunjukkan rancangan tampilan utama RunMate setelah diberi warna, tipografi, gambar, dan komponen visual.

![Mockup utama RunMate](Mockup/Mockup.png)

Mockup detail program, event, dan galeri tersedia di folder `Mockup/`:
- ![Morning Run Together](Mockup/Detail%20%E2%80%94%20Morning%20Run%20Together.png)
- ![Night Glow Run](Mockup/Detail%20%E2%80%94%20Night%20Glow%20Run.png)
- ![RunMate Fun Run 2027](Mockup/Detail%20%E2%80%94%20RunMate%20Fun%20Run%202027.png)
- ![RunMate Kids Dash](Mockup/Detail%20%E2%80%94%20RunMate%20Kids%20Dash.png)
- ![Speed & Interval Training](Mockup/Detail%20%E2%80%94%20Speed%20%26%20Interval%20Training.png)
- ![Sunset Run Club](Mockup/Detail%20%E2%80%94%20Sunset%20Run%20Club.png)
- ![Trail Adventure](Mockup/Detail%20%E2%80%94%20Trail%20Adventure.png)
- ![Trail Fest Sentul](Mockup/Detail%20%E2%80%94%20Trail%20Fest%20Sentul.png)
- ![Weekend Long Run](Mockup/Detail%20%E2%80%94%20Weekend%20Long%20Run.png)
- ![Galeri Momen RunMate 1](Mockup/Galeri%20%E2%80%94%20Momen%20RunMate%201.png)
- ![Galeri Momen RunMate 2](Mockup/Galeri%20%E2%80%94%20Momen%20RunMate%202.png)
- ![Galeri Momen RunMate 3](Mockup/Galeri%20%E2%80%94%20Momen%20RunMate%203.png)
- ![Galeri Momen RunMate 4](Mockup/Galeri%20%E2%80%94%20Momen%20RunMate%204.png)
- ![Galeri Momen RunMate 5](Mockup/Galeri%20%E2%80%94%20Momen%20RunMate%205.png)
- ![Galeri Momen RunMate 6](Mockup/Galeri%20%E2%80%94%20Momen%20RunMate%206.png)

## Tim Pengembang


| No. | Nama Lengkap | NIM | Peran |
|---:|---|---|---|
| 1 | Mahendro Hamonangan Putra Manihuruk | [4525210093] | [Ketua Koordinator & Mencari Media] |
| 1 | Muhammad Nadzril Ilham Kusuma | [452510084] | [Membuat HTML] |
| 1 | Wahyu Maulana Fadilah | [4525210091] | [Membuat CSS] |
| 1 | Haikal Putra Pratama | [4525210106] | [Membuat PPT] |
| 1 | Qowiyul Amin | [4525210135] | [Membuat Laporan] |


Mata kuliah: Praktikum Desain Web, Teknik Informatika, Universitas Pancasila.

