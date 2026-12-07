**Languages:** [English](BUILDING) | [العربية](ar-BUILDING) | [Čeština](cs-BUILDING) | [Deutsch](de-BUILDING) | [Español](es-BUILDING) | [فارسی](fa-BUILDING) | [Français](fr-BUILDING) | [हिन्दी](hi-BUILDING) | [Bahasa Indonesia](id-BUILDING) | [Italiano](it-BUILDING) | [日本語](ja-BUILDING) | [한국어](ko-BUILDING) | [Nederlands](nl-BUILDING) | [Polski](pl-BUILDING) | [Português](pt-BUILDING) | [Русский](ru-BUILDING) | [Svenska](sv-BUILDING) | [ไทย](th-BUILDING) | Türkçe | [Українська](uk-BUILDING) | [Tiếng Việt](vi-BUILDING) | [中文](zh-BUILDING)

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

> **Languages:** [English](tr-BUILDING) · [العربية](tr-BUILDING) · [Čeština](tr-BUILDING) · [Deutsch](tr-BUILDING) · [Español](tr-BUILDING) · [فارسی](tr-BUILDING) · [Français](tr-BUILDING) · [हिन्दी](tr-BUILDING) · [Bahasa Indonesia](tr-BUILDING) · [Italiano](tr-BUILDING) · [日本語](tr-BUILDING) · [한국어](tr-BUILDING) · [Nederlands](tr-BUILDING) · [Polski](tr-BUILDING) · [Português](tr-BUILDING) · [Русский](tr-BUILDING) · [Svenska](tr-BUILDING) · [ไทย](tr-BUILDING) · Türkçe · [Українська](tr-BUILDING) · [Tiếng Việt](tr-BUILDING) · [中文](tr-BUILDING)

---

# VD Infos'u derleme

VD Infos standart bir Android Gradle projesidir: NDK aracılığıyla derlenen küçük bir yerel mercekle
birlikte Kotlin ve Jetpack Compose. CI onu derleyebilir ve siz onu yerel olarak yeniden üretebilirsiniz.

## Gereksinimler

- Bir JDK (17 ile 21 arası) ve Android SDK.
- Yerel mercek için Android NDK ve CMake (SDK'nin `cmake` bileşenine sahipseniz Gradle Android eklentisi
  eşleşen bir CMake getirir).
- `minSdk` 26, böylece derlemeler Android 8.0 ve daha yenisinde çalışır.

## Hızlı başlangıç

```sh
# build both flavors, release
./gradlew assembleRelease
```

Bu, flavor başına bir tane olmak üzere **iki APK** üretir:

- **modern** (`SDK_35`), katı modern sanal alan, kullanılacak derleme.
- **compat** (`SDK_27`), daha eski bir API hedefi, yalnızca yan yana
  karşılaştırma için.

Çıktılar şuraya iner:

```
app/build/outputs/apk/modern/release/VDInfos-v<ver>-SDK_35-release.apk
app/build/outputs/apk/compat/release/VDInfos-v<ver>-SDK_27-release.apk
```

Yineleme yaparken yalnızca bir flavor derlemek için:

```sh
./gradlew assembleModernRelease   # SDK_35 only
./gradlew assembleCompatRelease   # SDK_27 only
```

## İmzalama

Release derlemeleri **yerel ve işlenmemiş** bir anahtarla imzalanır (keystore ve özellikleri git
tarafından yoksayılır). Onsuz, release görevi yine de derler ama APK imzasız çıkar. Kendi
derlemelerinizi imzalamak için kendi keystore'unuzu sağlayın.

## İki flavor

Uygulama kasıtlı olarak iki flavor gönderir. Farklı API düzeylerini hedeflerler ve aynı kaynaktan
derlenir, yalnızca hedef ve birkaç korumalı kod yolu farklıdır. Yerel koda
veya flavor'a özgü bir yola dokunan bir değişiklik, yalnızca üzerinde yineleme yaptığınız flavor'da
değil, **her iki** flavor'da derlenip kontrol edilmelidir.

## Yerel mercek

Yerel mercek, NDK tarafından küçük bir `.so` olarak derlenen, adıyla `RegisterNatives` aracılığıyla
bağlanan, bağımlılıktan arınmış tek bir C++ çeviri birimidir. Normal Gradle derlemesinin bir parçası
olarak derlenir, ayrı bir adım yoktur. Bilinçli olarak minik ve basit tutulur.

## Şeylerin nerede olduğu

```
app/src/main/java/ru/vd171/vdinfos/   Kotlin: model, probes, engine, data, ui
app/src/main/cpp/                     the native lens
app/src/main/assets/data/             the plain-text detection lists (see Contributing)
```

Parçaların nasıl bir araya geldiği için [Mimari](tr-ARCHITECTURE) sayfasına ve koda dokunmadan bir
algılama hedefinin nasıl ekleneceği için [Katkıda bulunma](tr-CONTRIBUTING) sayfasına bakın.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
