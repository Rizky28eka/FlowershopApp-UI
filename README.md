<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Kembangku: flower shop catalogue

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Kembangku is a flower shop home screen. Categories such as lifestyle and daily life filter a staggered grid of bouquets like roses and tulips.

**Product form:** a single-screen Flutter app. It is a UI study with sample flowers.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |
|---|
| <img src="https://i.postimg.cc/LXJxb9Vp/Screenshot-2023-07-07-at-00-41-00.png" alt="Kembangku 1" width="200" /> |

Demo video: [Instagram](https://www.instagram.com/p/CuXWVmDB-CH/)

## Background

Photo-led catalogues look best when items keep their own heights. This project practises a staggered grid in Flutter so each bouquet card keeps its natural shape.

## Features

**Catalogue**
- Category chips such as Lifestyle, Daily Life and Training.
- Staggered grid of flowers with names such as Rose and Tulip.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Interface | flutter_staggered_grid_view |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/kembangku.git
cd kembangku
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
