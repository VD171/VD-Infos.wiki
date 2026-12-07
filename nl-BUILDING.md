**Languages:** [English](BUILDING) | [العربية](ar-BUILDING) | [Čeština](cs-BUILDING) | [Deutsch](de-BUILDING) | [Español](es-BUILDING) | [فارسی](fa-BUILDING) | [Français](fr-BUILDING) | [हिन्दी](hi-BUILDING) | [Bahasa Indonesia](id-BUILDING) | [Italiano](it-BUILDING) | [日本語](ja-BUILDING) | [한국어](ko-BUILDING) | Nederlands | [Polski](pl-BUILDING) | [Português](pt-BUILDING) | [Русский](ru-BUILDING) | [Svenska](sv-BUILDING) | [ไทย](th-BUILDING) | [Türkçe](tr-BUILDING) | [Українська](uk-BUILDING) | [Tiếng Việt](vi-BUILDING) | [中文](zh-BUILDING)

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

> **Languages:** [English](nl-BUILDING) · [العربية](nl-BUILDING) · [Čeština](nl-BUILDING) · [Deutsch](nl-BUILDING) · [Español](nl-BUILDING) · [فارسی](nl-BUILDING) · [Français](nl-BUILDING) · [हिन्दी](nl-BUILDING) · [Bahasa Indonesia](nl-BUILDING) · [Italiano](nl-BUILDING) · [日本語](nl-BUILDING) · [한국어](nl-BUILDING) · Nederlands · [Polski](nl-BUILDING) · [Português](nl-BUILDING) · [Русский](nl-BUILDING) · [Svenska](nl-BUILDING) · [ไทย](nl-BUILDING) · [Türkçe](nl-BUILDING) · [Українська](nl-BUILDING) · [Tiếng Việt](nl-BUILDING) · [中文](nl-BUILDING)

---

# VD Infos bouwen

VD Infos is een standaard Android Gradle-project: Kotlin en Jetpack Compose, met een
kleine native lens in C++ gebouwd via de NDK. CI kan het bouwen, en je kunt het lokaal
reproduceren.

## Vereisten

- Een JDK (17 tot 21) en de Android SDK.
- De Android NDK en CMake, voor de native lens (de Gradle Android-plugin haalt een
  passende CMake op als je de `cmake`-component van de SDK hebt).
- `minSdk` 26, dus builds draaien op Android 8.0 en nieuwer.

## Snelle start

```sh
# build both flavors, release
./gradlew assembleRelease
```

Dit produceert **twee APK's**, een per flavor:

- **modern** (`SDK_35`), de strikte moderne sandbox, de build om te gebruiken.
- **compat** (`SDK_27`), een ouder API-doel, alleen voor vergelijking naast elkaar.

De uitvoer belandt in:

```
app/build/outputs/apk/modern/release/VDInfos-v<ver>-SDK_35-release.apk
app/build/outputs/apk/compat/release/VDInfos-v<ver>-SDK_27-release.apk
```

Om tijdens het itereren slechts een flavor te bouwen:

```sh
./gradlew assembleModernRelease   # SDK_35 only
./gradlew assembleCompatRelease   # SDK_27 only
```

## Ondertekenen

Release-builds worden ondertekend met een sleutel die **lokaal is en niet gecommit** (de
keystore en zijn eigenschappen worden door git genegeerd). Zonder deze bouwt de
release-taak nog steeds, maar komt de APK ongetekend uit. Lever je eigen keystore om je
eigen builds te ondertekenen.

## De twee flavors

De app levert bewust twee flavors uit. Ze richten zich op verschillende API-niveaus en
bouwen vanuit dezelfde broncode, alleen het doel en een paar bewaakte
codepaden verschillen. Een wijziging die native code of een flavorspecifiek pad raakt,
zou in **beide** flavors gebouwd en gecontroleerd moeten worden, niet alleen die waarop je
itereert.

## De native lens

De native lens is een enkele, afhankelijkheidsvrije C++-vertaaleenheid die door de NDK als
een kleine `.so` wordt gebouwd, per naam gebonden via `RegisterNatives`. Hij wordt
gecompileerd als deel van de normale Gradle-build, er is geen aparte stap. Hij wordt
bewust piepklein en eenvoudig gehouden.

## Waar de dingen leven

```
app/src/main/java/ru/vd171/vdinfos/   Kotlin: model, probes, engine, data, ui
app/src/main/cpp/                     the native lens
app/src/main/assets/data/             the plain-text detection lists (see Contributing)
```

Zie [Architectuur](nl-ARCHITECTURE) voor hoe de stukken in elkaar passen, en
[Bijdragen](nl-CONTRIBUTING) voor hoe je een detectiedoel toevoegt zonder code aan te
raken.

<!-- doc-footer -->

---

> _Deze documentatie is gegenereerd met Claude (Anthropic) en wordt onderhouden door VD171. Correcties en verbeteringen zijn welkom, zie [CONTRIBUTING.md](nl-CONTRIBUTING)._
