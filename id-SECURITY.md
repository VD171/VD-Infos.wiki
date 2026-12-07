**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | Bahasa Indonesia | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](id-SECURITY) · [العربية](id-SECURITY) · [Čeština](id-SECURITY) · [Deutsch](id-SECURITY) · [Español](id-SECURITY) · [فارسی](id-SECURITY) · [Français](id-SECURITY) · [हिन्दी](id-SECURITY) · Bahasa Indonesia · [Italiano](id-SECURITY) · [日本語](id-SECURITY) · [한국어](id-SECURITY) · [Nederlands](id-SECURITY) · [Polski](id-SECURITY) · [Português](id-SECURITY) · [Русский](id-SECURITY) · [Svenska](id-SECURITY) · [ไทย](id-SECURITY) · [Türkçe](id-SECURITY) · [Українська](id-SECURITY) · [Tiếng Việt](id-SECURITY) · [中文](id-SECURITY)

---

# Kebijakan keamanan

VD Infos adalah alat privasi yang membaca keadaan perangkat yang sensitif, jadi laporan
keamanan ditanggapi dengan serius.

## Melaporkan kerentanan

Mohon laporkan masalah keamanan **secara privat**, bukan di isu publik:

- Kirim e-mail ke **vd.priv8@pm.me**.
- Deskripsikan masalahnya, versi yang terpengaruh, dan cara mereproduksinya.
- Jika menyangkut paparan data, deskripsikan kelas masalahnya, Anda tidak perlu melampirkan
  exploit yang berfungsi.

Anda akan mendapat tanggapan secepat mungkin. Mohon berikan jendela yang wajar untuk memperbaiki
masalah sebelum pengungkapan publik apa pun.

## Apa yang dihitung sebagai masalah keamanan

Karena apa yang dijanjikan VD Infos, hal-hal ini sangat penting:

- Apa pun yang akan membuat aplikasi menjangkau jaringan, atau mengirim pembacaan apa pun keluar dari
  perangkat.
- Apa pun yang akan membocorkan nilai yang membawa identitas ke dalam **ekspor** yang dibagikan atau disimpan
  (nomor seri, IMEI, alamat MAC, ID iklan, dan sejenisnya) meskipun ada penyamaran.
- Apa pun yang memungkinkan aplikasi lain membaca berkas laporan privat yang dimaksudkan untuk dapat
  dibaca hanya oleh aplikasi itu sendiri atau root.

## Apa yang bukan masalah keamanan

- Sebuah pembacaan yang tampak "salah" tetapi merupakan nilai jujur yang dikembalikan sebuah metode. VD Infos
  melaporkan apa yang dikatakan setiap metode, membaca perbandingan adalah milik Anda untuk dilakukan. Lihat
  [panduan pengguna](id-USER-GUIDE).
- Sebuah pembacaan yang ditandai tidak tersedia. Itu berarti sebuah metode tidak dapat membaca nilai itu pada
  perangkat Anda, yang itu sendiri adalah bagian dari perbandingan.

## Versi yang didukung

Hanya versi terbaru yang dirilis yang didukung. Mohon reproduksi pada build terbaru
sebelum melaporkan.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VD171. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
