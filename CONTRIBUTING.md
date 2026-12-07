**Languages:** English | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** English · [العربية](CONTRIBUTING) · [Čeština](CONTRIBUTING) · [Deutsch](CONTRIBUTING) · [Español](CONTRIBUTING) · [فارسی](CONTRIBUTING) · [Français](CONTRIBUTING) · [हिन्दी](CONTRIBUTING) · [Bahasa Indonesia](CONTRIBUTING) · [Italiano](CONTRIBUTING) · [日本語](CONTRIBUTING) · [한국어](CONTRIBUTING) · [Nederlands](CONTRIBUTING) · [Polski](CONTRIBUTING) · [Português](CONTRIBUTING) · [Русский](CONTRIBUTING) · [Svenska](CONTRIBUTING) · [ไทย](CONTRIBUTING) · [Türkçe](CONTRIBUTING) · [Українська](CONTRIBUTING) · [Tiếng Việt](CONTRIBUTING) · [中文](CONTRIBUTING)

---

# Contributing

Thanks for your interest in VD Infos. Contributions are welcome: detection lists,
translations, bug reports, documentation and code. Most contributions need no Kotlin.

## The easiest contribution: the lists

Most of what the app looks for lives as **plain-text lists** under
`VDInfos/app/src/main/assets/data/`, not as code. Adding or removing a target is editing
one line and opening a pull request:

- `*_apps.txt`, one package name per line.
- `props.txt`, the system-property catalog, `CATEGORY<tab>key`.
- `spoof_keys.txt`, the settings matrix, `key:TYPE`.
- `known_certs.txt`, the signing-certificate catalog, `SHA-256<tab>owner` (the full
  hash, taken from a real APK with `apksigner verify --print-certs`).
- other `.txt` files, one entry per line (kernel-module name fragments, file names,
  and so on).

A `#` starts a comment and blank lines are ignored. Some files pack a few space- or
tab-separated fields per line, or optional markers, keep the shape of the lines already
in the file.

## Ground rules

- **VD Infos reads the truth and never fakes anything.** It reports what each method
  returned, exactly. Do not soften a reading to make it look nicer, and do not add
  anything that would change a value rather than read it.
- **Privacy is absolute.** Everything runs on-device. Never add a network call, or
  anything that sends a reading off the device.
- **Exports stay masked.** Identity-bearing values are masked in a shared report. Keep
  it that way.

## Translations

Translations are a valuable contribution. The readme is translated per language
(`README.<lang>.md`), the app strings per language, and this documentation under
`docs/<lang>/`. Keep terminology consistent within a language, match the existing tone,
and never machine-translate a technical term you are unsure of.

## Reporting a bug

Open an issue with your device model, Android version, and, if it is about a reading, a
shared **export** (its identity-bearing values are masked). The export is built for
exactly this.

## Code

- Build release, never debug. Test on a real device. See [Building](BUILDING).
- Keep comments out of the code, names explain intent. The only header is the license
  banner at the top of each source file.
- Match the existing style and keep changes focused.

## License

By contributing you agree that your contribution is licensed under the project's
**GNU AGPL-3.0-or-later**.

<!-- doc-footer -->

---

> _This documentation was generated with Claude (Anthropic) and is maintained by VD171. Corrections and improvements are welcome, see [CONTRIBUTING.md](CONTRIBUTING)._
