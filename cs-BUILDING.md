**Languages:** [English](BUILDING) | [العربية](ar-BUILDING) | Čeština | [Deutsch](de-BUILDING) | [Español](es-BUILDING) | [فارسی](fa-BUILDING) | [Français](fr-BUILDING) | [हिन्दी](hi-BUILDING) | [Bahasa Indonesia](id-BUILDING) | [Italiano](it-BUILDING) | [日本語](ja-BUILDING) | [한국어](ko-BUILDING) | [Nederlands](nl-BUILDING) | [Polski](pl-BUILDING) | [Português](pt-BUILDING) | [Русский](ru-BUILDING) | [Svenska](sv-BUILDING) | [ไทย](th-BUILDING) | [Türkçe](tr-BUILDING) | [Українська](uk-BUILDING) | [Tiếng Việt](vi-BUILDING) | [中文](zh-BUILDING)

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

> **Languages:** [English](cs-BUILDING) · [العربية](cs-BUILDING) · Čeština · [Deutsch](cs-BUILDING) · [Español](cs-BUILDING) · [فارسی](cs-BUILDING) · [Français](cs-BUILDING) · [हिन्दी](cs-BUILDING) · [Bahasa Indonesia](cs-BUILDING) · [Italiano](cs-BUILDING) · [日本語](cs-BUILDING) · [한국어](cs-BUILDING) · [Nederlands](cs-BUILDING) · [Polski](cs-BUILDING) · [Português](cs-BUILDING) · [Русский](cs-BUILDING) · [Svenska](cs-BUILDING) · [ไทย](cs-BUILDING) · [Türkçe](cs-BUILDING) · [Українська](cs-BUILDING) · [Tiếng Việt](cs-BUILDING) · [中文](cs-BUILDING)

---

# Sestavení VD Infos

VD Infos je standardní Android Gradle projekt: Kotlin a Jetpack Compose, s malou nativní
čočkou v C++ sestavenou přes NDK. CI ho umí sestavit a vy ho můžete reprodukovat lokálně.

## Požadavky

- JDK (17 až 21) a Android SDK.
- Android NDK a CMake pro nativní čočku (Gradle Android plugin stáhne odpovídající CMake,
  pokud máte komponentu `cmake` ze SDK).
- `minSdk` 26, takže buildy běží na Androidu 8.0 a novějším.

## Rychlý start

```sh
# build both flavors, release
./gradlew assembleRelease
```

Toto produkuje **dvě APK**, jedno na flavor:

- **modern** (`SDK_35`), striktní moderní sandbox, build, který se má použít.
- **compat** (`SDK_27`), starší cíl API, pouze pro srovnání bok po boku.

Výstupy přistanou v:

```
app/build/outputs/apk/modern/release/VDInfos-v<ver>-SDK_35-release.apk
app/build/outputs/apk/compat/release/VDInfos-v<ver>-SDK_27-release.apk
```

Chcete-li při iterování sestavit jen jeden flavor:

```sh
./gradlew assembleModernRelease   # SDK_35 only
./gradlew assembleCompatRelease   # SDK_27 only
```

## Podepisování

Release buildy jsou podepsány klíčem, který je **lokální a není zapsán** (keystore a jeho
vlastnosti jsou git ignorovány). Bez něj se release úloha přesto sestaví, ale APK vyjde
nepodepsané. Poskytněte svůj vlastní keystore k podepsání svých vlastních buildů.

## Dva flavory

Aplikace dodává dva flavory záměrně. Cílí na různé úrovně API a sestavují se ze
stejného zdroje, liší se jen cíl a pár ošetřených cest kódu. Změna, která se dotýká
nativního kódu nebo cesty specifické pro flavor, by měla být sestavena a zkontrolována v
**obou** flavorech, ne jen v tom, ve kterém iterujete.

## Nativní čočka

Nativní čočka je jedna, na závislostech nezávislá překladová jednotka C++ sestavená NDK
jako jedna malá `.so`, vázaná podle názvu přes `RegisterNatives`. Kompiluje se jako
součást normálního Gradle buildu, není zde žádný samostatný krok. Je držena záměrně
drobná a jednoduchá.

## Kde věci žijí

```
app/src/main/java/ru/vd171/vdinfos/   Kotlin: model, probes, engine, data, ui
app/src/main/cpp/                     the native lens
app/src/main/assets/data/             the plain-text detection lists (see Contributing)
```

Viz [Architektura](cs-ARCHITECTURE) pro to, jak do sebe díly zapadají, a
[Přispívání](cs-CONTRIBUTING) pro to, jak přidat cíl detekce bez dotýkání se kódu.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
