**Languages:** [English](BUILDING) | [العربية](ar-BUILDING) | [Čeština](cs-BUILDING) | [Deutsch](de-BUILDING) | [Español](es-BUILDING) | [فارسی](fa-BUILDING) | [Français](fr-BUILDING) | [हिन्दी](hi-BUILDING) | [Bahasa Indonesia](id-BUILDING) | [Italiano](it-BUILDING) | [日本語](ja-BUILDING) | [한국어](ko-BUILDING) | [Nederlands](nl-BUILDING) | [Polski](pl-BUILDING) | [Português](pt-BUILDING) | [Русский](ru-BUILDING) | [Svenska](sv-BUILDING) | [ไทย](th-BUILDING) | [Türkçe](tr-BUILDING) | Українська | [Tiếng Việt](vi-BUILDING) | [中文](zh-BUILDING)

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

> **Languages:** [English](uk-BUILDING) · [العربية](uk-BUILDING) · [Čeština](uk-BUILDING) · [Deutsch](uk-BUILDING) · [Español](uk-BUILDING) · [فارسی](uk-BUILDING) · [Français](uk-BUILDING) · [हिन्दी](uk-BUILDING) · [Bahasa Indonesia](uk-BUILDING) · [Italiano](uk-BUILDING) · [日本語](uk-BUILDING) · [한국어](uk-BUILDING) · [Nederlands](uk-BUILDING) · [Polski](uk-BUILDING) · [Português](uk-BUILDING) · [Русский](uk-BUILDING) · [Svenska](uk-BUILDING) · [ไทย](uk-BUILDING) · [Türkçe](uk-BUILDING) · Українська · [Tiếng Việt](uk-BUILDING) · [中文](uk-BUILDING)

---

# Збірка VD Infos

VD Infos, це стандартний проєкт Android Gradle: Kotlin і Jetpack Compose, з невеликою нативною
лінзою на C++, зібраною через NDK. CI може зібрати його, і ви можете відтворити його локально.

## Вимоги

- JDK (17 до 21) та Android SDK.
- Android NDK і CMake, для нативної лінзи (плагін Gradle Android дістає відповідний CMake, якщо у
  вас є компонент `cmake` із SDK).
- `minSdk` 26, тож збірки працюють на Android 8.0 і новіших.

## Швидкий старт

```sh
# build both flavors, release
./gradlew assembleRelease
```

Це створює **два APK**, по одному на флейвор:

- **modern** (`SDK_35`), строга сучасна пісочниця, збірка для використання.
- **compat** (`SDK_27`), старіша ціль API, лише для порівняння
  пліч-о-пліч.

Вихідні файли опиняються в:

```
app/build/outputs/apk/modern/release/VDInfos-v<ver>-SDK_35-release.apk
app/build/outputs/apk/compat/release/VDInfos-v<ver>-SDK_27-release.apk
```

Щоб зібрати лише один флейвор під час ітерування:

```sh
./gradlew assembleModernRelease   # SDK_35 only
./gradlew assembleCompatRelease   # SDK_27 only
```

## Підписування

Release-збірки підписуються ключем, який є **локальним і не закомічений** (keystore та його
властивості ігноруються git). Без нього завдання release усе одно збирається, але APK виходить
непідписаним. Надайте власний keystore, щоб підписати власні збірки.

## Два флейвори

Застосунок постачається у двох флейворах навмисно. Вони націлені на різні рівні API й
збираються з того самого джерельного коду, відрізняються лише ціль і кілька захищених шляхів коду.
Зміна, що торкається нативного коду чи специфічного для флейвора шляху, має бути зібрана й
перевірена в **обох** флейворах, а не лише в тому, у якому ви ітеруєте.

## Нативна лінза

Нативна лінза, це єдина, вільна від залежностей одиниця трансляції C++, зібрана NDK як один маленький `.so`,
прив'язаний за іменем через `RegisterNatives`. Вона компілюється як частина звичайної збірки
Gradle, окремого кроку немає. Її навмисно тримають крихітною і простою.

## Де що живе

```
app/src/main/java/ru/vd171/vdinfos/   Kotlin: model, probes, engine, data, ui
app/src/main/cpp/                     the native lens
app/src/main/assets/data/             the plain-text detection lists (see Contributing)
```

Див. [Архітектуру](uk-ARCHITECTURE) про те, як частини поєднуються докупи, та
[Внесок](uk-CONTRIBUTING) про те, як додати ціль виявлення, не торкаючись коду.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
