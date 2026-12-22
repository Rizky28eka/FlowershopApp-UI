<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Kembangku: katalog toko bunga

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Kembangku adalah beranda toko bunga. Kategori seperti gaya hidup dan sehari-hari menyaring kisi bertingkat berisi buket seperti mawar dan tulip.

**Bentuk produk:** aplikasi Flutter satu layar. Ini studi UI dengan bunga contoh.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |
|---|
| <img src="https://i.postimg.cc/LXJxb9Vp/Screenshot-2023-07-07-at-00-41-00.png" alt="Kembangku 1" width="200" /> |

Video demo: [Instagram](https://www.instagram.com/p/CuXWVmDB-CH/)

## Latar belakang

Katalog yang mengandalkan foto tampak terbaik bila tiap item mempertahankan tingginya sendiri. Proyek ini melatih kisi bertingkat di Flutter agar setiap kartu buket tetap pada bentuk aslinya.

## Fitur

**Katalog**
- Chip kategori seperti Lifestyle, Daily Life, dan Training.
- Kisi bertingkat berisi bunga seperti Rose dan Tulip.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | flutter_staggered_grid_view |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/kembangku.git
cd kembangku
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
