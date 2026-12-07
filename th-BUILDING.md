**Languages:** [English](BUILDING) | [العربية](ar-BUILDING) | [Čeština](cs-BUILDING) | [Deutsch](de-BUILDING) | [Español](es-BUILDING) | [فارسی](fa-BUILDING) | [Français](fr-BUILDING) | [हिन्दी](hi-BUILDING) | [Bahasa Indonesia](id-BUILDING) | [Italiano](it-BUILDING) | [日本語](ja-BUILDING) | [한국어](ko-BUILDING) | [Nederlands](nl-BUILDING) | [Polski](pl-BUILDING) | [Português](pt-BUILDING) | [Русский](ru-BUILDING) | [Svenska](sv-BUILDING) | ไทย | [Türkçe](tr-BUILDING) | [Українська](uk-BUILDING) | [Tiếng Việt](vi-BUILDING) | [中文](zh-BUILDING)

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

> **Languages:** [English](th-BUILDING) · [العربية](th-BUILDING) · [Čeština](th-BUILDING) · [Deutsch](th-BUILDING) · [Español](th-BUILDING) · [فارسی](th-BUILDING) · [Français](th-BUILDING) · [हिन्दी](th-BUILDING) · [Bahasa Indonesia](th-BUILDING) · [Italiano](th-BUILDING) · [日本語](th-BUILDING) · [한국어](th-BUILDING) · [Nederlands](th-BUILDING) · [Polski](th-BUILDING) · [Português](th-BUILDING) · [Русский](th-BUILDING) · [Svenska](th-BUILDING) · ไทย · [Türkçe](th-BUILDING) · [Українська](th-BUILDING) · [Tiếng Việt](th-BUILDING) · [中文](th-BUILDING)

---

# การสร้าง VD Infos

VD Infos เป็นโปรเจกต์ Android Gradle มาตรฐาน: Kotlin และ Jetpack Compose พร้อมเลนส์เนทีฟขนาดเล็กใน C++
ที่สร้างผ่าน NDK CI สามารถสร้างมันได้ และคุณสามารถทำซ้ำมันในเครื่องได้

## ข้อกำหนด

- JDK (17 ถึง 21) และ Android SDK
- Android NDK และ CMake สำหรับเลนส์เนทีฟ (ปลั๊กอิน Gradle Android ดึง CMake ที่ตรงกันหากคุณมีคอมโพเนนต์ `cmake` ของ SDK)
- `minSdk` 26 ดังนั้นบิลด์จึงทำงานบน Android 8.0 และใหม่กว่า

## เริ่มต้นอย่างรวดเร็ว

```sh
# build both flavors, release
./gradlew assembleRelease
```

สิ่งนี้ผลิต **APK สองตัว** หนึ่งตัวต่อ flavor:

- **modern** (`SDK_35`), แซนด์บ็อกซ์สมัยใหม่ที่เข้มงวด บิลด์ที่ควรใช้
- **compat** (`SDK_27`), เป้าหมาย API ที่เก่ากว่า สำหรับการเปรียบเทียบเคียงข้างกันเท่านั้น

ผลลัพธ์ลงที่:

```
app/build/outputs/apk/modern/release/VDInfos-v<ver>-SDK_35-release.apk
app/build/outputs/apk/compat/release/VDInfos-v<ver>-SDK_27-release.apk
```

หากต้องการสร้างเพียง flavor เดียวขณะทำซ้ำ:

```sh
./gradlew assembleModernRelease   # SDK_35 only
./gradlew assembleCompatRelease   # SDK_27 only
```

## การลงนาม

บิลด์ release ลงนามด้วยคีย์ที่ **อยู่ในเครื่องและไม่ถูกคอมมิต** (keystore และคุณสมบัติของมันถูก git ละเว้น)
หากไม่มีมัน งาน release ยังคงสร้างได้แต่ APK จะออกมาโดยไม่มีการลงนาม จัดหา keystore ของคุณเองเพื่อลงนามบิลด์ของคุณเอง

## สอง flavor

แอปจัดส่งสอง flavor โดยเจตนา พวกมันมุ่งเป้าไปที่ API ระดับที่ต่างกันและสร้างจากซอร์สเดียวกัน
มีเพียงเป้าหมายและโค้ดพาธที่มีการป้องกันไม่กี่ตัวที่ต่างกัน
การเปลี่ยนแปลงที่แตะโค้ดเนทีฟหรือพาธเฉพาะ flavor ควรถูกสร้างและตรวจสอบใน **ทั้งสอง** flavor ไม่ใช่เฉพาะตัวที่คุณกำลังทำซ้ำอยู่

## เลนส์เนทีฟ

เลนส์เนทีฟเป็นหน่วยการแปล C++ เดียวที่ปราศจากการพึ่งพา สร้างโดย NDK เป็น `.so` ขนาดเล็กหนึ่งตัว ผูกด้วยชื่อผ่าน `RegisterNatives`
มันถูกคอมไพล์เป็นส่วนหนึ่งของบิลด์ Gradle ปกติ ไม่มีขั้นตอนแยกต่างหาก มันถูกเก็บให้เล็กจิ๋วและเรียบง่ายโดยเจตนา

## สิ่งต่าง ๆ อยู่ที่ไหน

```
app/src/main/java/ru/vd171/vdinfos/   Kotlin: model, probes, engine, data, ui
app/src/main/cpp/                     the native lens
app/src/main/assets/data/             the plain-text detection lists (see Contributing)
```

ดู[สถาปัตยกรรม](th-ARCHITECTURE) สำหรับวิธีที่ชิ้นส่วนต่าง ๆ ประกอบเข้าด้วยกัน และ[การมีส่วนร่วม](th-CONTRIBUTING)
สำหรับวิธีการเพิ่มเป้าหมายการตรวจจับโดยไม่ต้องแตะโค้ด

<!-- doc-footer -->

---

> _เอกสารนี้สร้างขึ้นด้วย Claude (Anthropic) และดูแลโดย VD171 ยินดีรับการแก้ไขและการปรับปรุง ดู [CONTRIBUTING.md](th-CONTRIBUTING)_
