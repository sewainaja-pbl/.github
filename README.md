<p align="center">
  <img src="logo.png" alt="SewainAja Logo" width="180">
</p>

<h1 align="center">SewainAja — Peer-to-Peer Rental Platform</h1>

<p align="center">
  <b>Sewa barang dari tetangga, bukan dari toko.</b><br>
  Platform peer-to-peer (P2P) rental barang berbasis lokasi (geospatial) untuk mengurangi pemborosan dan mengoptimalkan pemanfaatan barang rumah tangga.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.11.5-02569B?logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Firebase-Backend-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/Midtrans-Payment-00A2E2" alt="Midtrans">
</p>

---

## 📌 Project Overview

SewainAja didesain untuk menjembatani kebutuhan barang yang bersifat sementara dengan barang-barang yang menganggur di rumah tangga. Menggunakan konsep _sharing economy_, platform ini berjalan tanpa perantara fisik dengan mengedepankan keamanan transaksi melalui pembayaran escrow, pelacakan GPS live untuk barang overdue, verifikasi KYC pengguna oleh admin, dan proses mediasi sengketa formal.

---

## 🛠️ Repository Ecosystem

Ekosistem SewainAja terbagi menjadi dua repositori utama:

| Repository                                                            | Deskripsi                                                       |
| --------------------------------------------------------------------- | --------------------------------------------------------------- |
| [sewainaja-mobile](https://github.com/sewainaja-pbl/sewainaja-mobile) | Aplikasi mobile Flutter (Android & iOS) untuk Penyewa & Pemilik |
| [sewainaja-admin](https://github.com/sewainaja-pbl/sewainaja-admin)   | Admin Dashboard (Next.js) + Backend REST API (Cloud Functions)  |

---

## 📐 High-Level Architecture

```mermaid
graph TD
    Client[📱 Flutter Mobile Client] <-->|REST API / HTTPS| Backend[🔥 Firebase Cloud Functions / Express]
    Client <-->|Realtime Tracking| RTDB[(⚡ Firebase Realtime DB)]
    Backend <-->|Admin SDK| Firestore[(🗄️ Cloud Firestore)]
    Backend <-->|Media Storage| Storage[(📁 Cloud Storage)]
    Backend <-->|API Calls| Payment[💳 Midtrans Payment Gateway]
    Admin[🖥️ Next.js Admin Dashboard] <-->|Admin SDK| Firestore
    Admin <-->|KYC / Dispute Audit| Backend
```

---

## 👥 The Team

Proyek PBL Semester 4 — Teknologi Rekayasa Komputer, Politeknik Negeri Semarang

| Nama                 | NIM          | Role                | Github                                     |
| -------------------- | ------------ | ------------------- | ------------------------------------------ |
| **Bagaskara**        | 4.33.24.2.04 | Fullstack Developer | [@Bagaskara](https://github.com/Pakas0)    |
| **Ghufron Ainun N.** | 4.33.24.2.10 | Fullstack Developer | [@Ghufron](https://github.com/Ghufrnainun) |
| **Roihan Saputra**   | 4.33.24.2.20 | Fullstack Developer | [@Roihan](https://github.com/Roihan21)     |
| **Dimas Adhie N.**   | 4.33.24.2.08 | Fullstack Developer | [@Dimas](https://github.com/DimasAdhie12)  |

- **Dosen Pembimbing:** Suko Tyas Pernanda, S.ST., M.Cs & Wiktasari, S.T., M.Kom
- **Program Studi:** Teknologi Rekayasa Komputer, Politeknik Negeri Semarang
- **Periode:** Semester 4, 2025/2026
