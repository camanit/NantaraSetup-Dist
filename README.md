# NantaraSetup — Native Windows Installer Builder

<p align="center">
  <img src="assets/nantara-logo.png" alt="NantaraSetup Logo" width="260" />
</p>

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0284c7?style=flat-square&logo=windows)](releases/NantaraSetup-v0.1.0-windows-x64.zip)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0%20(Commercial%20Friendly)-10b981?style=flat-square)](terms.html)
[![Stub Size](https://img.shields.io/badge/Stub%20Overhead-~0.94%20MB%20Native%20Win32-38bdf8?style=flat-square)](releases/NantaraSetup-v0.1.0-windows-x64.zip)

**NantaraSetup** adalah pembuat installer Windows mandiri (`.exe`) berbasis **Rust + Native Win32 API** dengan arsitektur **Compiler + Stub + PE Overlay (`NANTARA1`)**. Ringan (`~0,94 MB` stub), cepat, tanpa dependensi runtime eksternal, dan **100% bebas untuk penggunaan personal maupun komersial**.

---

## 📥 Unduh Rilis Terbaru

| Paket | Versi | Ukuran | Verifikasi | Unduh |
| :--- | :--- | :--- | :--- | :--- |
| **NantaraSetup Windows Installer** (`Setup.exe` — Auto PATH & Uninstaller) | `v0.1.0` | `2.04 MB` | [`SHA256SUMS.txt`](releases/SHA256SUMS.txt) | [⬇️ **Download Setup.exe**](releases/NantaraSetup-v0.1.0-windows-x64-Setup.exe?raw=true) |
| **NantaraSetup Portable Suite** (`nantara-setup.exe` + `nantara-stub.exe`) | `v0.1.0` | `1.17 MB` | [`SHA256SUMS.txt`](releases/SHA256SUMS.txt) | [⬇️ **Download .ZIP**](releases/NantaraSetup-v0.1.0-windows-x64.zip?raw=true) |

---

## ✨ Fitur Utama
- **Stub Ultra-Ringan (`~0,94 MB`):** Native Win32 Wizard GUI (ComCtl32 v6 Visual Styles) tanpa membawa runtime browser.
- **PE Overlay Streaming (`NANTARA1`):** Payload ZIP dibaca langsung dari disk secara streaming (`SectionReader`) dan kompatibel dengan *Authenticode Code Signing* (`signtool.exe`).
- **Konfigurasi JSON Sederhana:** Cukup tulis 1 file JSON untuk mendefinisikan nama aplikasi, versi, direktori tujuan (`{pf}`, `{localappdata}`), shortcut, Add/Remove Programs, autostart, context menu Explorer, hingga Windows Service.
- **Uninstaller Otomatis (`uninstall.exe`):** Menghasilkan uninstaller mini otomatis dengan log `install_manifest.json` dan mekanisme *self-delete* berbasis `%TEMP%`.

---

## 🚀 Cara Pakai Cepat

```powershell
# Ekstrak NantaraSetup-v0.1.0-windows-x64.zip, lalu jalankan:
.\nantara-setup.exe build .\examples\ancaman_v0.2.0.json -o SetupAplikasi.exe
```

---

## 💖 Donasi & Dukungan Komersial
NantaraSetup gratis untuk kebutuhan personal maupun komersial. Jika tim atau perusahaan Anda terbantu dan ingin mendukung pengembangan (atau membutuhkan *Custom Branding*, *Priority Support*, dan integrasi *CI/CD Code Signing*), Anda dapat berdonasi atau menghubungi kami via WhatsApp **`+62 812-6000-6666`**.

---
* [Kebijakan Privasi](privacy.html)
* [Ketentuan Penggunaan & Lisensi](terms.html)
