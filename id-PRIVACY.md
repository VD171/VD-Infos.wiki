**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | [Čeština](cs-PRIVACY) | [Deutsch](de-PRIVACY) | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | Bahasa Indonesia | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | [Svenska](sv-PRIVACY) | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

---

<!--
  ======================================================================
   VD INFOS  ::  method debugger
   Read every device info by every method, then compare.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: AGPL-3.0-or-later

   Free software under the GNU AGPL v3 or later. NETWORK COPYLEFT: run a
   modified version, even as a service, and you MUST offer its source.

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/VD-Infos
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/VD-Infos.4097379/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

> **Languages:** [English](id-PRIVACY) · [العربية](id-PRIVACY) · [Čeština](id-PRIVACY) · [Deutsch](id-PRIVACY) · [Español](id-PRIVACY) · [فارسی](id-PRIVACY) · [Français](id-PRIVACY) · [हिन्दी](id-PRIVACY) · Bahasa Indonesia · [Italiano](id-PRIVACY) · [日本語](id-PRIVACY) · [한국어](id-PRIVACY) · [Nederlands](id-PRIVACY) · [Polski](id-PRIVACY) · [Português](id-PRIVACY) · [Русский](id-PRIVACY) · [Svenska](id-PRIVACY) · [ไทย](id-PRIVACY) · [Türkçe](id-PRIVACY) · [Українська](id-PRIVACY) · [Tiếng Việt](id-PRIVACY) · [中文](id-PRIVACY)

---

# Privasi

Privasi bukanlah sebuah fitur VD Infos. Ia adalah seluruh intinya. Halaman ini menyatakan persis
apa yang dilakukan dan tidak dilakukan aplikasi dengan data Anda, dalam istilah jelas yang dapat Anda verifikasi.

## Janji

- **Semuanya berjalan di perangkat.** Tidak ada pembacaan yang dikirim, diunggah, atau ditransmisikan ke
  server mana pun. Aplikasi bekerja sepenuhnya dengan internet diblokir.
- **Tanpa akun, tanpa masuk, tanpa pekerjaan latar belakang.** Aplikasi membaca hanya selagi ia terbuka,
  tidak menjaga apa pun berjalan di latar belakang, dan menutup dirinya sendiri ketika dibiarkan menganggur.
- **Tidak ada yang berubah pada sistem Anda.** VD Infos hanya membaca dan membandingkan, ia tidak pernah menulis
  ke keadaan perangkat Anda.

## Laporan tetap bersama Anda

Sebuah laporan meninggalkan perangkat **hanya ketika Anda secara eksplisit membagikan atau menyimpannya**. Hingga saat itu ia
ada di dua tempat, keduanya di perangkat:

- **Di layar**, selagi aplikasi terbuka.
- Di **penyimpanan privat** aplikasi (`files/last_snapshot.json`), yang hanya aplikasi
  itu sendiri atau root yang dapat membaca. Pemindaian berikutnya menimpanya, dan ia tidak pernah meninggalkan perangkat.
  Ia ada agar alat dan agen AI dapat membaca hasil lengkap, lihat
  [panduan agen AI](id-AI-AGENTS).

## Ekspor disamarkan

Ketika Anda membagikan atau menyimpan laporan, nilai yang membawa identitas, nomor seri, IMEI, alamat
MAC, ID iklan, dan sejenisnya, **disamarkan** sebelum laporan ditulis,
sehingga laporan yang Anda tempel ke dalam utas publik tidak membocorkan pengidentifikasi Anda sendiri.
Vonis dan strukturnya dipertahankan, hanya nilai sensitif yang diredaksi. Salinan
privat di perangkat menyimpan nilai asli untuk penggunaan Anda sendiri.

## Izin

Aplikasi dimulai tanpa izin yang diperlukan. Beberapa pembacaan menjadi tersedia hanya jika Anda
memberikan izin yang sesuai (misalnya akses penggunaan), dan memberikannya sepenuhnya
pilihan Anda, ketika sebuah pembacaan tidak tersedia, aplikasi cukup mengatakannya.

## Verifikasi sendiri

Anda tidak harus menerima semua ini dengan percaya begitu saja:

- Sumbernya publik: <https://github.com/VD171/VD-Infos>.
- Manifest ada di dalam sumber, konfirmasi izin mana yang ia deklarasikan.
- Blokir akses jaringan aplikasi dengan firewall, atau matikan internet, dan ia terus
  bekerja sama saja.

Lihat [panduan pengguna](id-USER-GUIDE) untuk cara membaca laporan dan apa yang dikandung ekspor.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VD171. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
