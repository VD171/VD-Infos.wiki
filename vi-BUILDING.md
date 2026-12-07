**Languages:** [English](BUILDING) | [العربية](ar-BUILDING) | [Čeština](cs-BUILDING) | [Deutsch](de-BUILDING) | [Español](es-BUILDING) | [فارسی](fa-BUILDING) | [Français](fr-BUILDING) | [हिन्दी](hi-BUILDING) | [Bahasa Indonesia](id-BUILDING) | [Italiano](it-BUILDING) | [日本語](ja-BUILDING) | [한국어](ko-BUILDING) | [Nederlands](nl-BUILDING) | [Polski](pl-BUILDING) | [Português](pt-BUILDING) | [Русский](ru-BUILDING) | [Svenska](sv-BUILDING) | [ไทย](th-BUILDING) | [Türkçe](tr-BUILDING) | [Українська](uk-BUILDING) | Tiếng Việt | [中文](zh-BUILDING)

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

> **Languages:** [English](vi-BUILDING) · [العربية](vi-BUILDING) · [Čeština](vi-BUILDING) · [Deutsch](vi-BUILDING) · [Español](vi-BUILDING) · [فارسی](vi-BUILDING) · [Français](vi-BUILDING) · [हिन्दी](vi-BUILDING) · [Bahasa Indonesia](vi-BUILDING) · [Italiano](vi-BUILDING) · [日本語](vi-BUILDING) · [한국어](vi-BUILDING) · [Nederlands](vi-BUILDING) · [Polski](vi-BUILDING) · [Português](vi-BUILDING) · [Русский](vi-BUILDING) · [Svenska](vi-BUILDING) · [ไทย](vi-BUILDING) · [Türkçe](vi-BUILDING) · [Українська](vi-BUILDING) · Tiếng Việt · [中文](vi-BUILDING)

---

# Dựng VD Infos

VD Infos là một dự án Android Gradle tiêu chuẩn: Kotlin và Jetpack Compose, với một thấu kính native
nhỏ bằng C++ được dựng qua NDK. CI có thể dựng nó, và bạn có thể tái hiện nó cục bộ.

## Yêu cầu

- Một JDK (17 tới 21) và Android SDK.
- Android NDK và CMake, cho thấu kính native (plugin Gradle Android lấy một CMake tương ứng nếu bạn
  có thành phần `cmake` của SDK).
- `minSdk` 26, nên các bản dựng chạy trên Android 8.0 và mới hơn.

## Khởi động nhanh

```sh
# build both flavors, release
./gradlew assembleRelease
```

Điều này tạo ra **hai APK**, mỗi flavor một cái:

- **modern** (`SDK_35`), sandbox hiện đại nghiêm ngặt, bản dựng nên dùng.
- **compat** (`SDK_27`), một mục tiêu API cũ hơn, chỉ để so sánh song song.

Các đầu ra nằm ở:

```
app/build/outputs/apk/modern/release/VDInfos-v<ver>-SDK_35-release.apk
app/build/outputs/apk/compat/release/VDInfos-v<ver>-SDK_27-release.apk
```

Để chỉ dựng một flavor trong khi lặp:

```sh
./gradlew assembleModernRelease   # SDK_35 only
./gradlew assembleCompatRelease   # SDK_27 only
```

## Ký

Các bản dựng release được ký bằng một khóa **cục bộ và không được commit** (keystore và các thuộc
tính của nó bị git bỏ qua). Không có nó, tác vụ release vẫn dựng nhưng APK ra đời không được ký. Hãy
cung cấp keystore của riêng bạn để ký các bản dựng của riêng bạn.

## Hai flavor

Ứng dụng xuất xưởng với hai flavor một cách có chủ đích. Chúng nhắm tới các mức API khác nhau và
dựng từ cùng một mã nguồn, chỉ mục tiêu và vài đường mã được bảo vệ là khác. Một thay đổi chạm tới mã
native hoặc một đường đặc thù theo flavor nên được dựng và kiểm tra trên **cả hai** flavor, không chỉ
cái bạn đang lặp.

## Thấu kính native

Thấu kính native là một đơn vị dịch C++ duy nhất, không có phụ thuộc, được NDK dựng thành một `.so`
nhỏ, được buộc theo tên qua `RegisterNatives`. Nó được biên dịch như một phần của bản dựng Gradle
thông thường, không có bước riêng. Nó được giữ cố ý bé nhỏ và đơn giản.

## Các thứ nằm ở đâu

```
app/src/main/java/ru/vd171/vdinfos/   Kotlin: model, probes, engine, data, ui
app/src/main/cpp/                     the native lens
app/src/main/assets/data/             the plain-text detection lists (see Contributing)
```

Xem [Kiến trúc](vi-ARCHITECTURE) để biết các mảnh ghép khớp với nhau ra sao, và
[Đóng góp](vi-CONTRIBUTING) để biết cách thêm một mục tiêu phát hiện mà không chạm tới mã.

<!-- doc-footer -->

---

> _Tài liệu này được tạo bằng Claude (Anthropic) và được duy trì bởi VD171. Chúng tôi hoan nghênh các chỉnh sửa và cải tiến, xem [CONTRIBUTING.md](vi-CONTRIBUTING)._
