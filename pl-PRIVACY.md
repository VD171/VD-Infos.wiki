**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | [Čeština](cs-PRIVACY) | [Deutsch](de-PRIVACY) | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | Polski | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | [Svenska](sv-PRIVACY) | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](pl-PRIVACY) · [العربية](pl-PRIVACY) · [Čeština](pl-PRIVACY) · [Deutsch](pl-PRIVACY) · [Español](pl-PRIVACY) · [فارسی](pl-PRIVACY) · [Français](pl-PRIVACY) · [हिन्दी](pl-PRIVACY) · [Bahasa Indonesia](pl-PRIVACY) · [Italiano](pl-PRIVACY) · [日本語](pl-PRIVACY) · [한국어](pl-PRIVACY) · [Nederlands](pl-PRIVACY) · Polski · [Português](pl-PRIVACY) · [Русский](pl-PRIVACY) · [Svenska](pl-PRIVACY) · [ไทย](pl-PRIVACY) · [Türkçe](pl-PRIVACY) · [Українська](pl-PRIVACY) · [Tiếng Việt](pl-PRIVACY) · [中文](pl-PRIVACY)

---

# Prywatność

Prywatność nie jest funkcją VD Infos. Jest całym sensem. Ta strona stwierdza dokładnie,
co aplikacja robi, a czego nie robi z twoimi danymi, w prostych słowach, które możesz zweryfikować.

## Obietnica

- **Wszystko działa na urządzeniu.** Żaden odczyt nie jest wysyłany, przesyłany ani przekazywany na żaden
  serwer. Aplikacja działa w pełni przy zablokowanym internecie.
- **Bez konta, bez logowania, bez pracy w tle.** Aplikacja odczytuje tylko wtedy, gdy jest otwarta,
  nie utrzymuje niczego działającego w tle i zamyka się sama, gdy pozostawiona bezczynnie.
- **Nic nie zmienia się w twoim systemie.** VD Infos tylko odczytuje i porównuje, nigdy nie zapisuje
  do stanu twojego urządzenia.

## Raport zostaje przy tobie

Raport opuszcza urządzenie **tylko wtedy, gdy wyraźnie go udostępnisz lub zapiszesz**. Do tego czasu
istnieje w dwóch miejscach, oba na urządzeniu:

- **Na ekranie**, gdy aplikacja jest otwarta.
- W **prywatnej pamięci** aplikacji (`files/last_snapshot.json`), którą tylko sama aplikacja
  lub root może odczytać. Następne skanowanie go nadpisuje i nigdy nie opuszcza on urządzenia.
  Istnieje po to, aby narzędzia i agenci AI mogli odczytać pełny wynik, zobacz
  [przewodnik dla agentów AI](pl-AI-AGENTS).

## Eksporty są maskowane

Gdy udostępniasz lub zapisujesz raport, wartości noszące tożsamość, numery seryjne, IMEI, adresy
MAC, identyfikatory reklamowe i tym podobne, są **maskowane** przed zapisaniem raportu,
tak aby raport, który wkleisz do publicznego wątku, nie ujawnił twoich własnych identyfikatorów.
Werdykty i struktura są zachowane, redagowane są tylko wrażliwe wartości.
Prywatna kopia na urządzeniu zachowuje prawdziwe wartości do twojego własnego użytku.

## Uprawnienia

Aplikacja startuje bez żadnego wymaganego uprawnienia. Niektóre odczyty stają się dostępne tylko wtedy, gdy
przyznasz odpowiednie uprawnienie (na przykład dostęp do użycia), a przyznanie go jest całkowicie
twoim wyborem, tam, gdzie odczyt jest niedostępny, aplikacja po prostu to mówi.

## Zweryfikuj to sam

Nie musisz brać niczego z tego na wiarę:

- Źródło jest publiczne: <https://github.com/VD171/VD-Infos>.
- Manifest jest w źródle, potwierdź, które uprawnienia deklaruje.
- Zablokuj dostęp aplikacji do sieci zaporą sieciową lub wyłącz internet, a będzie działać
  tak samo.

Zobacz [przewodnik użytkownika](pl-USER-GUIDE), aby dowiedzieć się, jak odczytać raport i co zawiera
eksport.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane, zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
