**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | Nederlands | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](nl-SECURITY) · [العربية](nl-SECURITY) · [Čeština](nl-SECURITY) · [Deutsch](nl-SECURITY) · [Español](nl-SECURITY) · [فارسی](nl-SECURITY) · [Français](nl-SECURITY) · [हिन्दी](nl-SECURITY) · [Bahasa Indonesia](nl-SECURITY) · [Italiano](nl-SECURITY) · [日本語](nl-SECURITY) · [한국어](nl-SECURITY) · Nederlands · [Polski](nl-SECURITY) · [Português](nl-SECURITY) · [Русский](nl-SECURITY) · [Svenska](nl-SECURITY) · [ไทย](nl-SECURITY) · [Türkçe](nl-SECURITY) · [Українська](nl-SECURITY) · [Tiếng Việt](nl-SECURITY) · [中文](nl-SECURITY)

---

# Beveiligingsbeleid

VD Infos is een privacytool die gevoelige apparaatstaat leest, dus
beveiligingsmeldingen worden serieus genomen.

## Een kwetsbaarheid melden

Meld beveiligingsproblemen alsjeblieft **prive**, niet in een openbare issue:

- E-mail **vd.priv8@pm.me**.
- Beschrijf het probleem, de getroffen versie, en hoe het te reproduceren.
- Als het gaat over gegevensblootstelling, beschrijf de klasse van het probleem, je hoeft
  geen werkende exploit mee te sturen.

Je krijgt zo snel mogelijk een reactie. Geef alsjeblieft een redelijke termijn om het
probleem op te lossen voordat er openbaar wordt gemaakt.

## Wat telt als een beveiligingsprobleem

Vanwege wat VD Infos belooft, zijn deze bijzonder belangrijk:

- Alles waardoor de app het netwerk zou bereiken, of een meting van het apparaat af zou
  sturen.
- Alles waardoor een identiteitsdragende waarde in een gedeelde of opgeslagen **export**
  zou lekken (een serienummer, IMEI, MAC-adres, advertentie-ID en dergelijke) ondanks de
  maskering.
- Alles waardoor een andere app het priverapportbestand kan lezen dat alleen door de app
  zelf of root leesbaar hoort te zijn.

## Wat geen beveiligingsprobleem is

- Een meting die er "fout" uitziet maar de eerlijke waarde is die een methode teruggaf.
  VD Infos rapporteert wat elke methode zei, het lezen van de vergelijking is aan jou. Zie
  de [gebruikershandleiding](nl-USER-GUIDE).
- Een meting die als niet beschikbaar is gemarkeerd. Dat betekent dat een methode die
  waarde niet kon lezen op jouw apparaat, wat zelf deel is van de vergelijking.

## Ondersteunde versies

Alleen de laatst uitgebrachte versie wordt ondersteund. Reproduceer alsjeblieft op de
laatste build voordat je meldt.

<!-- doc-footer -->

---

> _Deze documentatie is gegenereerd met Claude (Anthropic) en wordt onderhouden door VD171. Correcties en verbeteringen zijn welkom, zie [CONTRIBUTING.md](nl-CONTRIBUTING)._
