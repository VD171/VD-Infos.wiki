**Languages:** [English](BUILDING) | [العربية](ar-BUILDING) | [Čeština](cs-BUILDING) | [Deutsch](de-BUILDING) | Español | [فارسی](fa-BUILDING) | [Français](fr-BUILDING) | [हिन्दी](hi-BUILDING) | [Bahasa Indonesia](id-BUILDING) | [Italiano](it-BUILDING) | [日本語](ja-BUILDING) | [한국어](ko-BUILDING) | [Nederlands](nl-BUILDING) | [Polski](pl-BUILDING) | [Português](pt-BUILDING) | [Русский](ru-BUILDING) | [Svenska](sv-BUILDING) | [ไทย](th-BUILDING) | [Türkçe](tr-BUILDING) | [Українська](uk-BUILDING) | [Tiếng Việt](vi-BUILDING) | [中文](zh-BUILDING)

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

> **Languages:** [English](es-BUILDING) · [العربية](es-BUILDING) · [Čeština](es-BUILDING) · [Deutsch](es-BUILDING) · Español · [فارسی](es-BUILDING) · [Français](es-BUILDING) · [हिन्दी](es-BUILDING) · [Bahasa Indonesia](es-BUILDING) · [Italiano](es-BUILDING) · [日本語](es-BUILDING) · [한국어](es-BUILDING) · [Nederlands](es-BUILDING) · [Polski](es-BUILDING) · [Português](es-BUILDING) · [Русский](es-BUILDING) · [Svenska](es-BUILDING) · [ไทย](es-BUILDING) · [Türkçe](es-BUILDING) · [Українська](es-BUILDING) · [Tiếng Việt](es-BUILDING) · [中文](es-BUILDING)

---

# Compilar VD Infos

VD Infos es un proyecto Android Gradle estándar: Kotlin y Jetpack Compose, con una pequeña
lente nativa en C++ compilada a través del NDK. CI puede compilarlo, y puedes reproducirlo
localmente.

## Requisitos

- Un JDK (17 a 21) y el Android SDK.
- El Android NDK y CMake, para la lente nativa (el plugin Android de Gradle obtiene un
  CMake compatible si tienes el componente `cmake` del SDK).
- `minSdk` 26, así que las compilaciones corren en Android 8.0 y más reciente.

## Inicio rápido

```sh
# build both flavors, release
./gradlew assembleRelease
```

Esto produce **dos APK**, uno por flavor:

- **modern** (`SDK_35`), la sandbox moderna y estricta, la compilación a usar.
- **compat** (`SDK_27`), un objetivo de API más antiguo, solo para comparación lado a lado.

Las salidas aterrizan en:

```
app/build/outputs/apk/modern/release/VDInfos-v<ver>-SDK_35-release.apk
app/build/outputs/apk/compat/release/VDInfos-v<ver>-SDK_27-release.apk
```

Para compilar solo un flavor mientras iteras:

```sh
./gradlew assembleModernRelease   # SDK_35 only
./gradlew assembleCompatRelease   # SDK_27 only
```

## Firma

Las compilaciones release se firman con una clave que es **local y no versionada** (el keystore
y sus propiedades están ignorados por git). Sin ella, la tarea release de todos modos compila pero
el APK sale sin firmar. Provee tu propio keystore para firmar tus propias compilaciones.

## Los dos flavors

La aplicación distribuye dos flavors a propósito. Apuntan a distintos niveles de API y
compilan desde la misma fuente, solo difieren el objetivo y unas pocas rutas de código protegidas. Un
cambio que toca código nativo o una ruta específica de un flavor debe compilarse y verificarse en
**ambos** flavors, no solo en el que estás iterando.

## La lente nativa

La lente nativa es una única unidad de traducción C++ sin dependencias compilada por el NDK como
un pequeño `.so`, vinculada por nombre a través de `RegisterNatives`. Se compila como parte de la
compilación normal de Gradle, no hay un paso separado. Se mantiene deliberadamente diminuta y simple.

## Dónde viven las cosas

```
app/src/main/java/ru/vd171/vdinfos/   Kotlin: model, probes, engine, data, ui
app/src/main/cpp/                     the native lens
app/src/main/assets/data/             the plain-text detection lists (see Contributing)
```

Consulta [Arquitectura](es-ARCHITECTURE) para saber cómo encajan las piezas, y
[Contribuir](es-CONTRIBUTING) para saber cómo añadir un objetivo de detección sin tocar código.

<!-- doc-footer -->

---

> _Esta documentación se generó con Claude (Anthropic) y la mantiene VD171. Las correcciones y mejoras son bienvenidas, consulta [CONTRIBUTING.md](es-CONTRIBUTING)._
